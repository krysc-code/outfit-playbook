# 给 WorkBuddy 的接手说明

请接手“穿搭游乐场”，保留已有设计、真实图片、来源与完整解读。用户目前只授权私有保存，暂不公开网页。

最新版由每日北京时间 11:40 的内容任务同步到私有仓库 `krysc-code/outfit-playbook`。读取 `sync-status.json` 查看最新推荐日期、总套数和文件清单。请使用当前仓库根目录的 `index.html` 与全部 `media-*` 图片文件；原来的 `outfit-playbook-workbuddy.zip` 是首期存档。

本地预览：下载整个仓库 ZIP 并解压，打开根目录 `index.html`。单独下载 HTML 会缺少图片。

测试海报生成时使用本地 HTTP 服务器，或构建后的单文件版；不要通过 `file://` 下的分文件版判断图片导出功能是否正常。

修改源码：解压最新 `outfit-source.zip` 到仓库目录，进入生成的 `outfit-playbook/`，依次执行 `npm ci`、`npm run restore-assets`、`npm run build`、`npm run check`。生成的独立 `index.html` 可带图片移交。保持 hash 路由中的 `#/issue/...` 与 `#/look/...`。

后续若获准独立发布，请让部署流程从该私有仓库获取最新提交，保留所有媒体文件与历史日期。当前仅配置了原私有网页和 GitHub 同步；不要把它误认为 WorkBuddy 的独立发布流程也已经配置。

接手验证：手机 360px 与 390px 无横向溢出；日期、风格、场景和单品可组合筛选；详情可刷新；三种海报主题可切换；手机海报可生成；AI 补全与真实来源清楚区分。不要用占位图替换实际图片。
