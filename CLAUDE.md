# AI News Agent

## 简介
这是一个新闻订阅和推送的 AI Agent，可以自动抓取新闻并推送到微信。

## 当用户启动此 Agent 时
1. 切换到 `c:\cc\wechat-news-agent` 目录
2. 读取 `commands/ai-news-agent.txt` 了解职责
3. 等待用户指令

## 可执行的操作
- `python main.py --test-news` - 测试新闻抓取
- `python main.py --test-send` - 测试微信推送
- `python main.py` - 运行定时任务

## 配置文件
- `config.yaml` - API keys 和推送设置
- `main.py` - 主程序

## 首次使用
1. 编辑 `config.yaml` 填入 PushPlus token
2. 运行 `python main.py --test-news` 测试抓取
3. 运行 `python main.py --test-send` 测试推送
