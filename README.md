<div align="center">
  <img src="icon.svg" width="120" height="120" alt="全网热榜">
  <h1>全网热榜 · 多平台热搜聚合</h1>
  <p>Bento 网格 · 玻璃拟态 · 36 个平台实时热榜</p>
</div>

<p align="center">
  <strong>
    <a href="https://hotboarduapi-y0qkg01ht.maozi.io/">在线体验 →</a>
  </strong>
</p>

## 功能特性

- **36 个平台** — 覆盖社交热榜、新闻资讯、科技社区、兴趣圈子、音乐游戏五大类
- **Bento 网格布局** — 杂志风格卡片式布局，大卡片展示头条，中卡片陈列热点，列表呈现更多内容
- **玻璃拟态设计** — 毛玻璃卡片 + 微光边框 + 悬浮上浮动效，深色沉浸式体验
- **白天/黑夜主题** — 一键切换，偏好自动保存到本地
- **CORS 自适应** — 内置代理降级机制，本地或线上均可正常加载
- **实时数据** — 基于 [UApi 热榜 API](https://uapis.cn) 获取最新榜单
- **自动刷新** — 每 5 分钟自动更新，也可手动刷新
- **音乐专属卡片** — 网易云音乐和 QQ 音乐展示专辑封面、歌手、排名变化
- **单文件部署** — 仅一个 HTML 文件，零第三方依赖
- **响应式设计** — 完美适配 PC 端与移动端

## 快速开始

### 本地运行

> **注意**：由于 CORS 限制，直接用浏览器打开 `index.html`（`file://` 协议）会失败。
> 需要使用一个简单的本地服务器：

```bash
# 使用 npx（推荐）
npx serve hotboard/

# 或使用 Python
python -m http.server 8080 -d hotboard/
```

然后浏览器打开 `http://localhost:8080` 即可。

### 部署到帽子云（Capi.Cloud）

1. 将项目文件推送到 GitHub 仓库
2. 登录 [帽子云控制台](https://capi.cloud)
3. 选择「创建应用」→「从 GitHub 导入」
4. 选择本仓库，部署类型选择「静态站点」
5. 部署目录设置为 `/hotboard`
6. 点击「部署」即可

> 部署到线上后会被 CORS 策略阻塞吗？**会** —— 因为 uapis.cn API 未设置 `Access-Control-Allow-Origin` 头。
> 页面内置了 **CORS 代理降级机制**：优先直连 API → 失败后自动切换到 `api.allorigins.win` 代理。
> 你也可在 `index.html` 顶部 `CORS_PROXY` 常量处替换为自己的代理地址。

### 使用 GitHub Pages

1. 推送代码到 GitHub 仓库
2. 进入仓库 Settings → Pages
3. Source 选择 `main`，目录选择 `/hotboard`
4. 访问 `https://<用户名>.github.io/<仓库名>/hotboard/`

## 支持的平台

| 平台 | API type | 分组 | 卡片样式 |
|------|----------|------|----------|
| 微博 | `weibo` | 社交热榜 | 常规 |
| 知乎 | `zhihu` | 社交热榜 | 常规 |
| 知乎日报 | `zhihu-daily` | 社交热榜 | 常规 |
| 抖音 | `douyin` | 社交热榜 | 常规 |
| 快手 | `kuaishou` | 社交热榜 | 常规 |
| B站 | `bilibili` | 社交热榜 | 常规 |
| 百度贴吧 | `tieba` | 社交热榜 | 常规 |
| 百度 | `baidu` | 新闻资讯 | 常规 |
| 今日头条 | `toutiao` | 新闻资讯 | 常规 |
| 澎湃新闻 | `thepaper` | 新闻资讯 | 常规 |
| 腾讯新闻 | `qq-news` | 新闻资讯 | 常规 |
| 新浪新闻 | `sina-news` | 新闻资讯 | 常规 |
| 虎嗅 | `huxiu` | 新闻资讯 | 常规 |
| 爱范儿 | `ifanr` | 新闻资讯 | 常规 |
| 36氪 | `36kr` | 新闻资讯 | 常规 |
| 地震速报 | `ceic-earthquake` | 新闻资讯 | 常规 |
| IT之家 | `ithome` | 科技社区 | 常规 |
| 少数派 | `sspai` | 科技社区 | 常规 |
| 果壳 | `guokr` | 科技社区 | 常规 |
| 简书 | `jianshu` | 科技社区 | 常规 |
| CSDN | `csdn` | 科技社区 | 常规 |
| 51CTO | `51cto` | 科技社区 | 常规 |
| V2EX | `v2ex` | 科技社区 | 常规 |
| NodeSeek | `nodeseek` | 科技社区 | 常规 |
| HelloGitHub | `hellogithub` | 科技社区 | 常规 |
| 掘金 | `juejin` | 科技社区 | 常规 |
| 酷安 | `coolapk` | 科技社区 | 常规 |
| 虎扑 | `hupu` | 兴趣圈子 | 常规 |
| NGA论坛 | `nga` | 兴趣圈子 | 常规 |
| 豆瓣电影 | `douban-movie` | 兴趣圈子 | 常规 |
| 豆瓣小组 | `douban-group` | 兴趣圈子 | 常规 |
| 什么值得买 | `smzdm` | 兴趣圈子 | 常规 |
| 网易云音乐 | `netease-music` | 音乐游戏 | 音乐卡片 |
| QQ音乐 | `qq-music` | 音乐游戏 | 音乐卡片 |
| 原神 | `genshin` | 音乐游戏 | 常规 |
| 星穹铁道 | `starrail` | 音乐游戏 | 常规 |

## 自定义 CORS 代理

编辑 `index.html` 顶部常量：

```js
const CORS_PROXY = 'https://api.allorigins.win/raw?url=';  // 替换为你的代理
```

推荐的免费 CORS 代理服务：

- `https://api.allorigins.win/raw?url=`
- `https://corsproxy.io/?`

## API 说明

本项目使用的接口为 [UApi 全网热榜聚合 API](https://uapis.cn/docs/api-reference/get-misc-hotboard)：

```
GET https://uapis.cn/api/v1/misc/hotboard?type=<平台标识>
```

免费使用，无需注册，无需 Token。

## 技术栈

- 原生 HTML5 + CSS3 + JavaScript（ES2020）
- 无任何第三方依赖
- CSS Grid Bento 布局
- CSS backdrop-filter 玻璃拟态效果
- CSS 自定义属性实现白天/黑夜主题切换
- Fetch API + AbortController + CORS 代理降级
- localStorage 主题偏好持久化
- SVG 图标

## 许可

MIT

---

<p align="center">Made with <a href="https://qoder.com" target="_blank" rel="noopener">Qoder</a></p>
