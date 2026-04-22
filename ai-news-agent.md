# AI News Bot - 每日AI资讯推送

## 简介

这是一个定时从多个AI/科技媒体获取资讯，通过 PushPlus 推送到微信的机器人。

## 环境要求

- Python 3.7+
- 微信 + PushPlus 公众号

## 文件结构

```
wechat-news-agent/
├── config.yaml         # 配置文件
├── main.py            # 主程序
├── requirements.txt   # 依赖列表
└── README.md          # 本文件
```

## 配置步骤

### 1. 安装依赖

```bash
cd c:\cc\wechat-news-agent
pip install -r requirements.txt
```

### 2. 获取 PushPlus Token

1. 微信搜索并关注「**PushPlus**」公众号
2. 点击底部菜单「我的」→「一键复制」
3. 获取你的 token

### 3. 编辑配置文件

打开 `config.yaml`，填入你的 token：

```yaml
pushplus:
  token: "你的PushPlus_token"  # 替换这里
```

## 运行命令

### 测试新闻抓取

```bash
python main.py --test-news
```

### 测试推送

```bash
python main.py --test-send
```

### 启动定时推送

```bash
python main.py
```

每天早上 9:00 自动推送资讯，可在 config.yaml 中修改时间。

## config.yaml 完整内容

```yaml
pushplus:
  token: "YOUR_PUSHPLUS_TOKEN"

scheduler:
  hour: 9
  minute: 0

news:
  sources:
    - name: "TechCrunch AI"
      url: "https://techcrunch.com/category/artificial-intelligence/feed/"
    - name: "VentureBeat AI"
      url: "https://venturebeat.com/category/ai/feed/"
    - name: "MIT Tech Review"
      url: "https://www.technologyreview.com/feed/"
    - name: "The Verge AI"
      url: "https://www.theverge.com/rss/ai-artificial-intelligence/index.xml"
    - name: "ArXiv cs.AI"
      url: "https://arxiv.org/rss/cs.AI"
  max_items: 10

app:
  timezone: "Asia/Shanghai"
```

## main.py 完整代码

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
AI News PushPlus Bot - 每日AI资讯推送
定时从多个AI/科技媒体获取资讯，通过PushPlus推送到微信
"""

import feedparser
import requests
import yaml
import json
import time
import os
from datetime import datetime
from apscheduler.schedulers.blocking import BlockingScheduler
from apscheduler.triggers.cron import CronTrigger


class AINewsBot:
    def __init__(self, config_path="config.yaml"):
        # 获取脚本所在目录
        if not os.path.isabs(config_path):
            script_dir = os.path.dirname(os.path.abspath(__file__))
            config_path = os.path.join(script_dir, config_path)

        with open(config_path, 'r', encoding='utf-8') as f:
            self.config = yaml.safe_load(f)

        self.pushplus_token = self.config['pushplus']['token']
        self.sources = self.config['news']['sources']
        self.max_items = self.config['news'].get('max_items', 10)

    def fetch_news(self):
        """抓取新闻"""
        all_news = []
        success_count = 0

        for source in self.sources:
            try:
                print(f"📡 正在获取: {source['name']}...")
                feed = feedparser.parse(source['url'])

                for entry in feed.entries[:3]:  # 每个源取3条
                    all_news.append({
                        'title': entry.get('title', '无标题'),
                        'url': entry.get('link', ''),
                        'source': source['name'],
                        'published': entry.get('published', '')
                    })

                success_count += 1
                print(f"   ✅ 获取 {len(feed.entries)} 条")

            except Exception as e:
                print(f"   ❌ 获取失败: {e}")

        # 按发布时间排序，取前N条
        all_news.sort(key=lambda x: x['published'], reverse=True)
        return all_news[:self.max_items]

    def format_news_message(self, news_items):
        """格式化新闻消息"""
        message = "🤖 **AI Daily 每日AI资讯**\n\n"
        message += f"📅 {datetime.now().strftime('%Y年%m月%d日 %H:%M')}\n"
        message += f"📰 共 {len(news_items)} 条资讯\n\n"
        message += "─" * 30 + "\n\n"

        for i, news in enumerate(news_items, 1):
            # 清理标题中的特殊字符
            title = news['title'].replace('\n', ' ').strip()
            message += f"**【{i}】** {title}\n"
            message += f"🔗 {news['url']}\n"
            message += f"📢 来源: {news['source']}\n\n"

        message += "─" * 30 + "\n"
        message += "🌐 由 AI News Bot 自动推送"

        return message

    def send_to_pushplus(self, content):
        """通过PushPlus发送消息"""
        url = "https://www.pushplus.plus/send"

        payload = {
            "token": self.pushplus_token,
            "content": content,
            "type": "markdown"  # 支持markdown格式
        }

        try:
            response = requests.post(url, json=payload, timeout=10)
            result = response.json()

            if result.get('code') == 200:
                print(f"   ✅ 推送成功")
                return True
            else:
                print(f"   ❌ 推送失败: {result.get('msg')}")
                return False

        except requests.RequestException as e:
            print(f"   ❌ 网络错误: {e}")
            return False

    def run(self):
        """执行新闻推送"""
        print(f"\n{'='*50}")
        print(f"📰 [{datetime.now().strftime('%Y-%m-%d %H:%M:%S')}] 开始推送...")
        print(f"{'='*50}")

        try:
            news_items = self.fetch_news()
            print(f"\n✅ 共获取 {len(news_items)} 条新闻")

            if not self.pushplus_token or self.pushplus_token == "YOUR_PUSHPLUS_TOKEN":
                print("❌ 请先在 config.yaml 中配置 PushPlus Token")
                return

            message = self.format_news_message(news_items)
            self.send_to_pushplus(message)

            print(f"\n✅ 推送完成！")

        except Exception as e:
            print(f"\n❌ 推送失败: {e}")

    def test_fetch_news(self):
        """测试新闻获取"""
        print("\n" + "="*50)
        print("🧪 测试新闻获取...")
        print("="*50 + "\n")

        news = self.fetch_news()

        print("\n" + "="*50)
        print(f"📰 共获取 {len(news)} 条新闻")
        print("="*50)

        for i, item in enumerate(news, 1):
            print(f"\n【{i}】{item['title']}")
            print(f"   来源: {item['source']}")
            print(f"   链接: {item['url']}")
            print(f"   时间: {item['published']}")

        return news

    def test_send(self):
        """测试发送"""
        print("\n" + "="*50)
        print("🧪 测试发送...")
        print("="*50)

        if not self.pushplus_token or self.pushplus_token == "YOUR_PUSHPLUS_TOKEN":
            print("\n❌ 请先在 config.yaml 中配置 PushPlus Token")
            print("   微信搜索并关注'PushPlus'公众号获取Token")
            return

        news = self.test_fetch_news()
        message = self.format_news_message(news)

        print("\n" + "-"*50)
        print("📤 开始发送测试消息...")
        print("-"*50)

        self.send_to_pushplus(message)

        print("\n✅ 测试发送完成！")


def main():
    import argparse

    parser = argparse.ArgumentParser(
        description='AI News Bot - 每日AI资讯推送',
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog="""
示例:
  python main.py                     # 启动定时推送
  python main.py --test-news         # 测试新闻获取
  python main.py --test-send         # 测试发送
  python main.py --config custom.yaml # 使用自定义配置文件
        """
    )

    parser.add_argument('--test-news', action='store_true',
                        help='测试新闻获取')
    parser.add_argument('--test-send', action='store_true',
                        help='测试发送（需先配置PushPlus Token）')
    parser.add_argument('--config', default='config.yaml',
                        help='配置文件路径 (默认: config.yaml)')

    args = parser.parse_args()

    bot = AINewsBot(args.config)

    if args.test_news:
        bot.test_fetch_news()
    elif args.test_send:
        bot.test_send()
    else:
        # 启动定时任务
        scheduler = BlockingScheduler(timezone='Asia/Shanghai')

        hour = bot.config.get('scheduler', {}).get('hour', 9)
        minute = bot.config.get('scheduler', {}).get('minute', 0)

        print("\n" + "="*50)
        print("🚀 AI News Bot 已启动")
        print("="*50)
        print(f"⏰ 定时推送时间: {hour:02d}:{minute:02d}")
        print(f"📰 新闻源数量: {len(bot.sources)}")
        print(f"📄 配置文件: {args.config}")
        print("="*50)
        print("按 Ctrl+C 停止\n")

        scheduler.add_job(
            bot.run,
            CronTrigger(hour=hour, minute=minute, timezone='Asia/Shanghai')
        )

        try:
            scheduler.start()
        except (KeyboardInterrupt, SystemExit):
            print("\n👋 Bot 已停止")


if __name__ == '__main__':
    main()
```

## requirements.txt

```
feedparser>=6.0.0
requests>=2.28.0
PyYAML>=6.0
APScheduler>=3.10.0
```

## 使用流程

1. 微信搜索并关注「PushPlus」公众号
2. 点击「我的」→「一键复制」获取 token
3. 将 token 填入 config.yaml 的 `pushplus.token` 字段
4. 运行 `pip install -r requirements.txt`
5. 运行 `python main.py --test-news` 测试新闻抓取
6. 运行 `python main.py --test-send` 测试推送
7. 运行 `python main.py` 启动定时任务
