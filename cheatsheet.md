# OpenCLI 极简 Cheat Sheet

> 口袋版，只保留最常用站点与命令。
>
> 相关文件：
> - [完整手册](./supported-sites.md)
> - [中文首页](./index-zh.md)

## 一、内容 / 热门 / 社区

### Bilibili
```bash
opencli bilibili hot --limit 10
opencli bilibili search "AI"
```

### 知乎
```bash
opencli zhihu hot --limit 10
opencli zhihu search "AI agent"
```

### 小红书
```bash
opencli xiaohongshu search "美食"
opencli xiaohongshu feed --limit 10
```

### X / Twitter
```bash
opencli twitter trending --limit 10
opencli twitter search "AI"
```

### Reddit
```bash
opencli reddit hot --limit 10
opencli reddit search "AI" --sort top --time week
```

### 微博
```bash
opencli weibo hot --limit 10
```

### Hacker News
```bash
opencli hackernews top --limit 10
opencli hackernews search "rust"
```

## 二、新闻 / 财经 / 趋势

### Reuters
```bash
opencli reuters search "AI"
```

### Bloomberg
```bash
opencli bloomberg main --limit 10
opencli bloomberg tech --limit 10
```

### 新浪财经
```bash
opencli sinafinance news --limit 10 --type 6
opencli sinafinance news --limit 10 --type 1
```

### 雪球
```bash
opencli xueqiu hot-stock --limit 10
opencli xueqiu stock --symbol SH600519
```

### Google
```bash
opencli google news --limit 10
opencli google trends
```

## 三、技术 / 学习 / 研究

### GitHub
```bash
opencli gh repo list
opencli gh pr list --limit 5
```

### Stack Overflow
```bash
opencli stackoverflow search "typescript"
opencli stackoverflow hot --limit 10
```

### arXiv
```bash
opencli arxiv search "attention"
opencli arxiv paper 1706.03762
```

### Hugging Face
```bash
opencli hf top --limit 10
```

## 四、视频 / 阅读 / 播客

### YouTube
```bash
opencli youtube search "rust"
opencli youtube transcript "https://www.youtube.com/watch?v=xxx"
```

### 微信读书
```bash
opencli weread shelf --limit 10
opencli weread search "AI"
```

### Apple Podcasts
```bash
opencli apple-podcasts top --limit 10
opencli apple-podcasts search "科技"
```

## 五、AI / 桌面应用

### 豆包 Web
```bash
opencli doubao ask "帮我总结这篇文章"
opencli doubao read
```

### Grok
```bash
opencli grok ask --prompt "总结今天AI新闻"
opencli grok ask --prompt "解释量化宽松" --web
```

### Cursor
```bash
opencli cursor status
opencli cursor ask "解释这个仓库结构"
```

### ChatGPT 桌面版
```bash
opencli chatgpt ask "总结这段内容"
opencli chatgpt read
```

### Notion
```bash
opencli notion search "weekly"
opencli notion read
```

## 六、先决条件

### 浏览器类命令
- Chrome 已启动
- 已登录目标站点（如需要）
- 已安装 opencli Browser Bridge 扩展

### 诊断命令
```bash
opencli list
opencli doctor
opencli validate
```
