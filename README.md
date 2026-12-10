# 文明共守 · 十一国文化遗产图志

浙江师范大学人文学院「11 国文化遗产保护研究」项目的公众阅读版网站。以可缩放世界地图为入口，串联 11 个研究国家的 853 条逐项遗产资料、国别档案与保护互鉴内容。

## 技术栈

- 纯静态站点：原生 HTML + CSS + 原生 JavaScript，无框架、无构建步骤、无 npm 依赖、无后端与数据库。
- 数据内嵌于 `data.js`（`window.ATLAS_DATA`），页面由 `app.js` 渲染；地图轮廓为内联 SVG 路径，底图来源 Natural Earth。
- 图片为 `photos-web/` 下的 WebP 压缩版本，详情页展示摄影者与授权信息。

## 目录

```
index.html          单页入口（首页 / 国别 / 目录 / 研究 / 资料来源）
app.js              交互逻辑：地图缩放拖动、国家筛选、详情弹窗、搜索
data.js             全站数据（国家、条目、图注、来源、地图路径）
styles.css          主样式
atmosphere.css      浅绿渐变、地形纹理与光晕氛围层
upgrade.css         细节增强样式
assets/             校名标识、纹理、示例图
photos-web/         网页用 WebP 图片（804 张）
favicon.svg         站点图标
vercel.json         Vercel 静态托管与缓存头配置
robots.txt          允许搜索引擎收录
```

`photos/` 为制作期原始图（259MB，网站不引用），已在 `.gitignore` 与 `.vercelignore` 中排除，保留在本地存档。

## 本地预览

任选一种方式（必须通过 HTTP 访问，直接双击 `index.html` 在部分浏览器下会因本地文件策略限制脚本加载）：

```bash
cd dist
python -m http.server 8080
# 打开 http://localhost:8080
```

## 部署

线上地址：<https://heritage-atlas-seven.vercel.app>

- 平台：Vercel（静态托管，无需构建）
- Framework Preset：Other；Build Command / Output Directory / Install Command 均留空
- 环境变量：无（站点不读取任何密钥）
- 自动发布：`.github/workflows/deploy.yml`，推送到 `main` 即调用 Vercel CLI 发布生产环境
- 所需仓库密钥：`VERCEL_TOKEN`、`VERCEL_ORG_ID`、`VERCEL_PROJECT_ID`

`vercel.json` 已配置静态托管、`cleanUrls`，以及图片长缓存、`data.js` 协商缓存和基础安全响应头。

> Token 到期或轮换后，在 GitHub 仓库 Settings → Secrets and variables → Actions 更新 `VERCEL_TOKEN` 即可，无需改动代码。

## 更新方式

1. 修改 `dist/` 内文件（新增图片放入 `photos-web/`，并在 `data.js` 对应条目的 `src` 中引用）。
2. 本地 `python -m http.server` 预览确认。
3. 提交并推送：

```bash
git add -A
git commit -m "更新说明"
git push
```

Vercel 会监听 `main` 分支自动构建并发布，通常 30 秒内生效；每次推送也会生成独立的预览链接。

## 资料与图片说明

- 原始资料为 853 条逐项记录，另有 29 条汇总记录；汇总记录不计入逐项配图覆盖率。
- 图片出处、摄影者/发布机构与已标明的授权见项目交付包中的 `图片来源清单.csv`；未标明授权的图片不自动视为自由许可。
- 世界遗产与非遗数量以 UNESCO 官方页面及各缔约国公布口径为准，检索日期见各条目来源行。
