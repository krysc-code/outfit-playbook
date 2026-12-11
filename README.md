# 穿搭游乐场

手机友好的穿搭资料库：按推荐日期、风格、场景和单品筛选；阅读搭配、面料与适配解读；切换三种海报风格并生成手机海报。

用户于 2026-12-11 明确要求将本仓库设为 **Public**；仓库中的图片、解读、个性化建议和源码可公开查看。未启用 GitHub Pages，原有私有网页的访问权限保持不变。每日内容由现有任务在北京时间 **11:40** 生成，先更新原有网页，核验后同步到本仓库。最新同步内容与文件清单见 `sync-status.json`。任务运行时需要电脑和已登录的浏览器可用；此仓库本身不会生成内容。

## 查看最新版

在 GitHub 的 Code 菜单选择 Download ZIP，解压后打开根目录 `index.html`。图片位于同目录的 `media-日期-文件名` 文件中，请保留相对位置。GitHub 页面中打开 HTML 文件只会显示源码。

直接打开文件可浏览内容；生成海报请通过本地 HTTP 预览（如在目录运行 `python3 -m http.server 5181` 后访问 `http://localhost:5181`），或使用下面构建出的单文件版，避免浏览器对本地图片导出的限制。

每天与每套都有独立路由，例：`#/issue/2026-12-10`、`#/look/2026-12-10-01`。日期、风格、场景和关键词筛选会随内容更新，历史期数保留。

`outfit-source.zip` 是与当前网页配套的最新源码，包含完整内容数据、界面与构建脚本。`outfit-playbook-workbuddy.zip` 是 2026-12-10 首期的单文件交付存档，不作为每日最新版；后续以仓库根目录和 `outfit-source.zip` 为准。

## 交给 WorkBuddy

把本仓库交给 WorkBuddy，并让它阅读 `WORKBUDDY.md`。仓库已按用户要求公开，可直接读取最新版。WorkBuddy 如需独立托管网站，仍需按用户的发布指令配置拉取与发布步骤；本任务负责更新原有私有页面及 GitHub，仓库公开本身不代表网站已部署。

## 修改源码

把 `outfit-source.zip` 解压到仓库下载目录，进入新生成的 `outfit-playbook/` 文件夹。Node.js 需为 22.13 或更新版本：

```sh
npm ci
npm run restore-assets
npm run build
npm run check
npm run preview
```

`restore-assets` 从上级仓库目录还原图片；`build` 生成包含图片的独立 `index.html`。分文件同步版由 `npm run sync:prepare` 生成，不把全部历史图片反复嵌入一个不断增大的文件。

- `src/`：界面、筛选、路由与海报绘制。
- `data/YYYY-MM-DD.json`：每期完整内容，保留旧日期。
- `assets/YYYY-MM-DD/`：恢复后的原图和补全示意。
- `CONTENT_GUIDE.md`：每日内容要求。

参考图附来源；AI 补全明确标注。材质分析区分图片观察与实际选材建议。未经确认的成分、品牌和上身效果不会当作已知事实。
