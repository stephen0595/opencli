# 豆包 / Doubao Web

- **适配名**：`doubao`
- **站点**：https://www.doubao.com
- **类型**：browser
- **是否需要登录**：是
- **风险等级**：中（会发消息到对话界面）

## 常用命令

```bash
opencli doubao status
opencli doubao ask "你好"
opencli doubao send "帮我总结这篇文章"
opencli doubao read
```

## 适合做什么
- 直接问豆包
- 读取已有对话内容
- 结合网页内容做摘要或问答

## 使用提醒
- 需要先登录豆包 Web
- `send` / `ask` 本质上都属于写入当前对话
- 如果你不想污染当前会话，先确认页面状态再发
