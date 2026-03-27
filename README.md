# OpenCLI 中文文档套件

这是一个给中文用户用的 OpenCLI 文档入口，适合快速了解 OpenCLI 支持哪些站点、需要什么前提、以及常用命令怎么写。

## 文档结构

- [首页导航](./index-zh.md)
- [卡片化导航](./index-cards.md)
- [完整手册](./supported-sites.md)
- [极简小抄](./cheatsheet.md)
- [风险等级矩阵](./risk-matrix.md)
- [维护说明](./CONTRIBUTING.md)
- [英文入口](./README.en.md)

## 高频平台单页
- [Bilibili](./platforms/bilibili.md)
- [Twitter / X](./platforms/twitter.md)
- [Reuters](./platforms/reuters.md)
- [豆包 / Doubao Web](./platforms/doubao.md)

## 适合谁看

- 想快速知道 opencli 支持哪些站点的人
- 想直接抄命令试跑的人
- 想把 opencli 当内容抓取 / 资讯检索 / AI 工具箱来用的人

## 快速开始

### 浏览器类命令前提
- Chrome 已启动
- 目标站点已在 Chrome 里登录（如需要）
- 已安装 **opencli Browser Bridge** 扩展

### 常见诊断命令
```bash
opencli list
opencli doctor
opencli validate
```

## 常见场景

### 资讯速读
```bash
opencli reuters search "AI"
opencli bloomberg main --limit 10
opencli sinafinance news --limit 10 --type 6
```

### 技术检索
```bash
opencli gh repo list
opencli stackoverflow search "typescript"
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
opencli twitter trending --limit 10
opencli reddit hot --limit 10
```

## 说明

这套文档基于 OpenCLI skill 中列出的适配器信息整理，偏向“实用速查”，不是官方 API 规范。
