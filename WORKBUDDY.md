# 给 WorkBuddy 的接手说明

请接手“穿搭游乐场”，保留已有设计、真实图片、来源与完整解读。用户于 2026-12-11 明确授权仓库公开和 GitHub Pages 在线体验，旧版“仓库私有”及“不启用 Pages”的限制已被新要求取代。原有私有网站权限保持不变。

在线地址：https://krysc-code.github.io/outfit-playbook/

每天北京时间 11:40 开始制作十套，完成后同步到公开仓库 krysc-code/outfit-playbook。读取 sync-status.json 查看最新日期、总套数与文件清单。使用当前根目录 index.html 和全部 media-*；outfit-playbook-workbuddy.zip 仅为首期存档。

## 自动发布

GitHub Settings → Pages 的 Source 使用 **GitHub Actions**。工作流 .github/workflows/pages.yml 在 main 分支的网页、图片、同步清单或工作流更新后自动发布。保留此文件和稳定在线地址。

上传完成后等待 Publish outfit website 工作流成功，再读取线上 version.json，核对 commit、latestIssue、issueDates 和 lookCount；确认新一期图片、历史日期与详情正常。不能只看到 GitHub 提交就宣布网页已更新。

GitHub Pages 只托管静态网页，内容由现有每日任务生成。若接手独立的 WorkBuddy 托管站点，需另外配置从本仓库拉取与发布，并单独核验，不影响现有 Pages 发布。

## 本地修改

下载整个仓库 ZIP，解压最新 outfit-source.zip，进入生成的 outfit-playbook/，依次运行 `npm ci`、`npm run restore-assets`、`npm run build`、`npm run check`。测试海报使用 HTTP 服务器或生成的单文件版，避免 file 协议限制。

保持 hash 路由中的 #/issue/... 与 #/look/...。运行 `npm run sync:prepare` 生成分文件版、最新源码与同步清单；按待上传清单更新仓库根目录，保留所有旧日期和媒体文件。

接手验证：手机 360px 与 390px 无横向溢出；日期、风格、场景和单品可组合筛选；详情可刷新；三种海报版式可切换；手机海报可生成；AI 补全与真实来源清楚区分。不要用占位图替换实际图片。
