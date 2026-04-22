# 微信公众号 AI 资讯每日推送机器人

## 推送方式

本项目使用 **PushPlus** 进行推送，用户扫码关注即可收到推送，无需公众号认证。

### PushPlus 配置

1. 打开微信，搜索并关注「**PushPlus**」公众号
2. 点击底部菜单「**我的**」→「**一键复制**」获取你的 token
3. 将 token 填入下方配置

## 功能特性

- 定时抓取多个 AI/科技媒体的 RSS 源
- 通过 PushPlus 微信推送
- 支持多用户订阅
- 自动管理 Access Token（缓存+续期）
- 支持测试模式

## 新闻来源

- TechCrunch AI
- VentureBeat AI
- MIT Tech Review
- The Verge AI
- ArXiv cs.AI

## 环境要求

- Python 3.7+
- 微信 + PushPlus 公众号

## 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 配置 PushPlus Token

编辑 `config.yaml`，填入你的 PushPlus token：

```yaml
pushplus:
  token: "你的PushPlus_token"
  topic: ""  # 可选：群发使用，不填则单发
  webhook: ""  # 可选：其他推送渠道
```

### 3. 获取 PushPlus Token

1. 微信搜索并关注「PushPlus」公众号
2. 点击「我的」→「一键复制」

### 4. 测试运行

```bash
# 测试新闻获取
python main.py --test-news

# 测试推送
python main.py --test-send
```

### 5. 启动定时推送

```bash
python main.py
```

默认每天 9:00 自动推送，可在 `config.yaml` 中修改时间。

## 命令行参数

| 参数 | 说明 |
|------|------|
| `--test-news` | 测试新闻获取 |
| `--test-send` | 测试推送消息 |

## 项目结构

```
wechat-news-agent/
├── config.yaml         # 配置文件
├── main.py            # 主程序
├── requirements.txt   # 依赖列表
├── README.md          # 本文件
└── access_token.json  # Token 缓存（自动生成）
```

## 免责声明

本项目仅供学习交流使用。
