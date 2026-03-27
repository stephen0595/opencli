# OpenCLI 支持站点与应用速查手册

> 基于 `~/.openclaw/skills/opencli/SKILL.md` 整理。
>
> 相关文件：
> - [极简小抄](./cheatsheet.md)
> - [中文首页 README](./index-zh.md)

---

## 目录
- [先看前提](#先看前提)
- [一、国内内容 / 社区 / 资讯](#一国内内容--社区--资讯)
- [二、海外社交 / 社区 / 内容平台](#二海外社交--社区--内容平台)
- [三、开发 / 技术 / 知识](#三开发--技术--知识)
- [四、财经 / 市场 / 商业资讯](#四财经--市场--商业资讯)
- [五、视频 / 音频 / 播客 / 阅读](#五视频--音频--播客--阅读)
- [六、招聘 / 职业 / 教育](#六招聘--职业--教育)
- [七、电商 / 消费 / 出行](#七电商--消费--出行)
- [八、AI / 生成式工具 / 模型平台](#八ai--生成式工具--模型平台)
- [九、图片 / 创作 / 设计](#九图片--创作--设计)
- [十、桌面 / Electron / 本地应用适配](#十桌面--electron--本地应用适配)
- [十一、通用能力](#十一通用能力)
- [十二、管理 / 辅助命令](#十二管理--辅助命令)
- [十三、场景索引](#十三场景索引)
- [十四、最常见的使用组合](#十四最常见的使用组合)
- [十五、一句话总结](#十五一句话总结)

---

## 先看前提

### 浏览器类命令要先满足这几个条件
- Chrome 已启动
- 目标站点已在 Chrome 里登录（如该站点需要登录）
- 已安装 **opencli Browser Bridge** 扩展

### 标记说明
- **类型**
  - `browser`：依赖 Chrome + Browser Bridge
  - `public`：通常不需要浏览器登录态
  - `desktop`：桌面/Electron/本地应用适配
  - `external CLI`：依赖外部 CLI（如 `gh`）
- **登录**
  - `是`：通常需要登录后功能才完整
  - `否`：通常可直接使用
  - `部分`：部分命令不需要，部分高级命令需要

---

# 一、国内内容 / 社区 / 资讯

## bilibili
- **站点**：哔哩哔哩
- **链接**：https://www.bilibili.com
- **类型**：browser
- **登录**：部分
- **风险等级**：中到高
- **常用命令**：`opencli bilibili hot --limit 10` / `opencli bilibili search "AI"`

## zhihu
- **站点**：知乎
- **链接**：https://www.zhihu.com
- **类型**：browser
- **登录**：部分
- **风险等级**：中到高
- **常用命令**：`opencli zhihu hot --limit 10` / `opencli zhihu search "AI agent"`

## xiaohongshu
- **站点**：小红书
- **链接**：https://www.xiaohongshu.com
- **类型**：browser
- **登录**：是
- **风险等级**：中到高
- **常用命令**：`opencli xiaohongshu search "美食"` / `opencli xiaohongshu feed --limit 10`

## weibo
- **站点**：微博
- **链接**：https://weibo.com
- **类型**：browser
- **登录**：部分
- **风险等级**：中到高
- **常用命令**：`opencli weibo hot --limit 10`

## jike
- **站点**：即刻
- **链接**：https://okjike.com
- **类型**：browser
- **登录**：是
- **风险等级**：中到高
- **常用命令**：`opencli jike feed --limit 10` / `opencli jike search "AI"`

## linux-do
- **站点**：Linux.do
- **链接**：https://linux.do
- **类型**：public + browser
- **登录**：部分
- **风险等级**：中
- **常用命令**：`opencli linux-do hot --limit 10` / `opencli linux-do search "rust"`

## weread
- **站点**：微信读书
- **链接**：https://weread.qq.com
- **类型**：browser
- **登录**：是
- **风险等级**：中
- **常用命令**：`opencli weread shelf --limit 10` / `opencli weread search "AI"`

## douban
- **站点**：豆瓣
- **链接**：https://www.douban.com
- **类型**：browser
- **登录**：部分
- **风险等级**：中
- **常用命令**：`opencli douban top250` / `opencli douban search "三体"`

## weixin
- **站点**：微信公众号文章
- **链接**：https://mp.weixin.qq.com
- **类型**：browser
- **登录**：部分
- **风险等级**：低
- **常用命令**：`opencli weixin download --url "https://mp.weixin.qq.com/s/xxx"`

# 二、海外社交 / 社区 / 内容平台

## twitter
- **站点**：X / Twitter
- **链接**：https://x.com
- **类型**：browser
- **登录**：是
- **风险等级**：中到高
- **常用命令**：`opencli twitter trending --limit 10` / `opencli twitter search "AI"`

## reddit
- **站点**：Reddit
- **链接**：https://www.reddit.com
- **类型**：browser
- **登录**：部分
- **风险等级**：中到高
- **常用命令**：`opencli reddit hot --limit 10` / `opencli reddit search "AI" --sort top --time week`

## hackernews
- **站点**：Hacker News
- **链接**：https://news.ycombinator.com
- **类型**：public
- **登录**：否
- **风险等级**：低
- **常用命令**：`opencli hackernews top --limit 10` / `opencli hackernews search "rust"`

## facebook
- **站点**：Facebook
- **链接**：https://www.facebook.com
- **类型**：browser
- **登录**：是
- **风险等级**：中到高
- **常用命令**：`opencli facebook feed --limit 10` / `opencli facebook search "AI"`

## instagram
- **站点**：Instagram
- **链接**：https://www.instagram.com
- **类型**：browser
- **登录**：是
- **风险等级**：中到高
- **常用命令**：`opencli instagram explore` / `opencli instagram search "AI"`

## tiktok
- **站点**：TikTok
- **链接**：https://www.tiktok.com
- **类型**：browser
- **登录**：是
- **风险等级**：中到高
- **常用命令**：`opencli tiktok explore` / `opencli tiktok search "AI"`

# 三、开发 / 技术 / 知识

## gh
- **站点**：GitHub（通过 gh CLI）
- **链接**：https://github.com
- **类型**：external CLI
- **登录**：部分
- **风险等级**：中到高
- **常用命令**：`opencli gh repo list` / `opencli gh pr list --limit 5`

## stackoverflow
- **站点**：Stack Overflow
- **链接**：https://stackoverflow.com
- **类型**：public
- **登录**：否
- **风险等级**：低
- **常用命令**：`opencli stackoverflow search "typescript"` / `opencli stackoverflow hot --limit 10`

## arxiv
- **站点**：arXiv
- **链接**：https://arxiv.org
- **类型**：public
- **登录**：否
- **风险等级**：低
- **常用命令**：`opencli arxiv search "attention"` / `opencli arxiv paper 1706.03762`

## hf
- **站点**：Hugging Face
- **链接**：https://huggingface.co
- **类型**：public
- **登录**：否
- **风险等级**：低
- **常用命令**：`opencli hf top --limit 10`

# 四、财经 / 市场 / 商业资讯

## xueqiu
- **站点**：雪球
- **链接**：https://xueqiu.com
- **类型**：browser
- **登录**：是
- **风险等级**：中到高
- **常用命令**：`opencli xueqiu hot-stock --limit 10` / `opencli xueqiu stock --symbol SH600519`

## yahoo-finance
- **站点**：Yahoo Finance
- **链接**：https://finance.yahoo.com
- **类型**：browser
- **登录**：否
- **风险等级**：低
- **常用命令**：`opencli yahoo-finance quote --symbol AAPL`

## bloomberg
- **站点**：Bloomberg
- **链接**：https://www.bloomberg.com
- **类型**：public RSS + browser
- **登录**：部分
- **风险等级**：低
- **常用命令**：`opencli bloomberg main --limit 10` / `opencli bloomberg tech --limit 10`

## reuters
- **站点**：Reuters
- **链接**：https://www.reuters.com
- **类型**：browser
- **登录**：否
- **风险等级**：低
- **常用命令**：`opencli reuters search "AI"`

## sinafinance
- **站点**：新浪财经
- **链接**：https://finance.sina.com.cn
- **类型**：public
- **登录**：否
- **风险等级**：低
- **常用命令**：`opencli sinafinance news --limit 10 --type 6`

# 五、视频 / 音频 / 播客 / 阅读

## youtube
- **站点**：YouTube
- **链接**：https://www.youtube.com
- **类型**：browser
- **登录**：部分
- **风险等级**：中到高
- **常用命令**：`opencli youtube search "rust"` / `opencli youtube transcript "https://www.youtube.com/watch?v=xxx"`

## apple-podcasts
- **站点**：Apple Podcasts
- **链接**：https://podcasts.apple.com
- **类型**：public
- **登录**：否
- **风险等级**：低
- **常用命令**：`opencli apple-podcasts top --limit 10` / `opencli apple-podcasts search "科技"`

# 六、招聘 / 职业 / 教育

## boss
- **站点**：BOSS直聘
- **链接**：https://www.zhipin.com
- **类型**：browser
- **登录**：是
- **风险等级**：中到高
- **常用命令**：`opencli boss search "AI agent"` / `opencli boss recommend --limit 10`

## linkedin
- **站点**：LinkedIn
- **链接**：https://www.linkedin.com
- **类型**：browser
- **登录**：是
- **风险等级**：中到高
- **常用命令**：`opencli linkedin search "AI engineer"` / `opencli linkedin timeline --limit 20`

# 七、电商 / 消费 / 出行

## smzdm
- **站点**：什么值得买
- **链接**：https://www.smzdm.com
- **类型**：browser
- **登录**：部分
- **风险等级**：中
- **常用命令**：`opencli smzdm search "耳机"`

## ctrip
- **站点**：携程
- **链接**：https://www.ctrip.com
- **类型**：browser
- **登录**：部分
- **风险等级**：高
- **常用命令**：`opencli ctrip search "三亚"`

## jd
- **站点**：京东
- **链接**：https://www.jd.com
- **类型**：browser
- **登录**：部分
- **风险等级**：高
- **常用命令**：`opencli jd item 100291143898`

# 八、AI / 生成式工具 / 模型平台

## jimeng
- **站点**：即梦 AI
- **链接**：https://jimeng.jianying.com
- **类型**：browser
- **登录**：是
- **风险等级**：中
- **常用命令**：`opencli jimeng generate --prompt "一个未来城市"`

## yollomi
- **站点**：Yollomi
- **链接**：https://yollomi.com
- **类型**：browser
- **登录**：是
- **风险等级**：中
- **常用命令**：`opencli yollomi models --type image` / `opencli yollomi generate "赛博朋克城市" --model z-image-turbo`

## grok
- **站点**：Grok
- **链接**：https://grok.com
- **类型**：browser / web path
- **登录**：部分
- **风险等级**：中
- **常用命令**：`opencli grok ask --prompt "总结今天AI新闻"`

## doubao
- **站点**：豆包 Web
- **链接**：https://www.doubao.com
- **类型**：browser
- **登录**：是
- **风险等级**：中
- **常用命令**：`opencli doubao ask "你好"` / `opencli doubao read`

# 九、图片 / 创作 / 设计

## pixiv
- **站点**：Pixiv
- **链接**：https://www.pixiv.net
- **类型**：browser
- **登录**：部分
- **风险等级**：中到高
- **常用命令**：`opencli pixiv ranking --limit 20` / `opencli pixiv search "風景"`

# 十、桌面 / Electron / 本地应用适配

## cursor
- **站点/应用**：Cursor
- **链接**：https://www.cursor.com
- **类型**：desktop
- **登录**：是
- **风险等级**：中
- **常用命令**：`opencli cursor status` / `opencli cursor ask "解释这个仓库结构"`

## chatgpt
- **站点/应用**：ChatGPT 桌面版
- **链接**：https://chatgpt.com
- **类型**：desktop
- **登录**：是
- **风险等级**：中
- **常用命令**：`opencli chatgpt ask "总结这段内容"` / `opencli chatgpt read`

## notion
- **站点/应用**：Notion
- **链接**：https://www.notion.so
- **类型**：desktop
- **登录**：是
- **风险等级**：中
- **常用命令**：`opencli notion search "weekly"` / `opencli notion read`

# 十一、通用能力

## web
- **站点/应用**：任意网页读取
- **链接**：任意 URL
- **类型**：browser
- **登录**：部分
- **风险等级**：中
- **常用命令**：`opencli web read --url "https://example.com"`

# 十二、管理 / 辅助命令

```bash
opencli list
opencli doctor
opencli validate
opencli explore <url> --site <name>
opencli generate <url> --goal "hot"
opencli record <url>
```

# 十三、场景索引

## 资讯速读
`reuters` / `bbc` / `bloomberg` / `google news` / `sinafinance`

## 技术检索
`gh` / `stackoverflow` / `hackernews` / `arxiv` / `hf`

## AI 工具
`doubao` / `grok` / `cursor` / `jimeng` / `yollomi`

## 摸鱼娱乐
`bilibili` / `youtube` / `reddit` / `twitter` / `douban`

# 十四、最常见的使用组合

```bash
opencli reuters search "AI"
opencli gh repo list
opencli doubao ask "帮我总结这篇文章"
opencli bilibili hot --limit 10
```

# 十五、一句话总结

- **完整手册**：大而全，适合查资料
- **极简小抄**：短平快，适合直接抄命令
- **首页 README**：导航页，适合快速上手
