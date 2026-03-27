# Twitter / X

- **适配名**：`twitter`
- **站点**：https://x.com
- **类型**：browser
- **是否需要登录**：是
- **风险等级**：中到高（含发帖、回复、关注、点赞、私信相关操作）

## 常用命令

```bash
opencli twitter trending --limit 10
opencli twitter search "AI"
opencli twitter timeline --limit 20
opencli twitter post "Hello world"
opencli twitter reply https://x.com/... "Nice!"
```

## 适合做什么
- 看热门趋势
- 搜推文和用户
- 读取时间线
- 发帖、回复、点赞、关注

## 使用提醒
- 必须在 Chrome 登录 X
- 写操作前最好二次确认，尤其是 `post` / `reply` / `delete`
- 这是典型的“可读也可写”的高风险平台
