# OpenCLI 中文首页

OpenCLI 可以把很多网站、网页和桌面应用变成可调用的 CLI。

如果你只想快速上手，先看这几份：
- [完整手册](./supported-sites.md)
- [极简小抄](./cheatsheet.md)
- [卡片化导航](./index-cards.md)
- [风险等级矩阵](./risk-matrix.md)

---

## 这套文档怎么用

### 1. 先看完整手册
适合你想知道：
- opencli 到底支持哪些站点
- 每个站点需不需要登录
- 每个站点常用命令是什么
- 不同站点该归到哪一类

### 2. 再看极简小抄
适合你想要：
- 少废话
- 直接抄命令
- 快速试跑几个常见站点

---

## 常见场景

### 资讯速读
```bash
opencli reuters search "AI"
opencli bloomberg main --limit 10
opencli sinafinance news --limit 10 --type 6
opencli google trends
```

### 技术检索
```bash
opencli gh repo list
opencli stackoverflow search "typescript"
opencli hackernews top --limit 10
opencli arxiv search "attention"
```

### AI 工具
```bash
opencli doubao ask "帮我总结这篇文章"
opencli grok ask --prompt "总结今天AI新闻"
opencli cursor ask "解释这个仓库结构"
```

### 摸鱼娱乐
```bash
opencli bilibili hot --limit 10
opencli youtube search "rust"
opencli reddit hot --limit 10
opencli douban top250
```

---

## 使用前提

浏览器类命令通常需要：
- Chrome 已启动
- 目标站点已登录（如果该站点需要登录）
- 安装 **opencli Browser Bridge** 扩展

排查时常用：
```bash
opencli list
opencli doctor
opencli validate
```

---

## 建议阅读顺序

1. 先看 [极简小抄](./cheatsheet.md)
2. 再翻 [完整手册](./supported-sites.md)
3. 真要深挖某个平台，再去看 opencli skill 原文或对应 adapter
