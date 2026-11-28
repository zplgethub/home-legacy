# home · 个人主页

`https://www.xzqf.nyc.mn` 的源码。纯静态单页，无框架、无构建、无依赖。

## 结构

```
index.html   # 唯一页面：Bento 卡片网格 + 内联 CSS/JS
```

改文案、加卡片、换链接，直接改 `index.html`，保存刷新即可，不需要安装任何东西。

## 本地预览

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署

Vercel 连接本仓库，**Framework Preset 选 Other，Root Directory 保持 `/`**，无需构建命令，产物就是根目录。
推送到 `main` 即自动发布。

## 数据来源（跨域依赖）

| 卡片 | 接口 | 说明 |
|---|---|---|
| 服务状态 | `https://api.xzqf.nyc.mn/status` | 返回 `{results:[{name,ok,status,ms}]}`，需 CORS |
| 现在 | `https://api.xzqf.nyc.mn/ip` | 取 `city`、`colo` 显示访问来源 |

接口在 `trae/cf/api-demo.js`，已带 `access-control-allow-origin: *`。若状态卡片显示“状态获取失败”，先查该接口是否可访问。

## 设计约定

- 深浅色：默认跟随系统，右上角按钮可手动切换，选择存 `localStorage.theme`
- 栅格：桌面 6 列，宽度 ≤820px 自动变 2 列；卡片用 `c2 / c3 / c4 / c6` 控制跨列
- 颜色统一走 CSS 变量（`--bg / --card / --fg / --muted / --line / --accent`），换主题只改 `:root`
- 不引入外部字体和图标库，图标用 emoji，保证离线可用、首屏零额外请求

## 历史

原先是 `imsyy/home` 的 fork（Vite + React SPA），2026-11-28 重写为纯静态单页，旧仓库改名为 `home-legacy` 留档。
