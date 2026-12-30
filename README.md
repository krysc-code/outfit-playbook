# ✳ 穿搭游乐场

每天十套穿搭，把喜欢的风格变成可以借鉴的搭配。手机和电脑都能浏览，按日期、风格、场景和单品筛选，阅读面料与适配解读，还能生成手机海报。

## [↗ 立即在线体验](https://krysc-code.github.io/outfit-playbook/)

无需下载或登录，点击上面的入口即可打开网页。

[审美练习簿](https://krysc-code.github.io/outfit-playbook/#/study) · [28 课目录](https://krysc-code.github.io/outfit-playbook/#/study/catalog) · [学习记录](https://krysc-code.github.io/outfit-playbook/#/study/records) · [配色试衣间](https://krysc-code.github.io/outfit-playbook/#/study/palette)

配色试衣间用同一位黑色丸子头、浅暖黄肤色的亚洲女性插画模特并排展示两套搭配。可切换全身、半身、色卡和黑白视图。点衣服换款或调色，点大色块进入「放大比色」，把手机靠近衣料，拖动色盘或色相、彩度、明度滑杆。可以指定另一件单品并排比较，轻点色块隐藏或恢复工具。屏幕和环境光都会影响比色结果。点星标收藏整套款式和颜色，打开「配色收藏」可放回 A 或 B 继续改。草稿和收藏仅保存在当前浏览器，可以下载配色图留存。

首页的今日课程从未完成的第一课开始，完成后当天保留该课，次日再推荐下一课。可随时从目录跳课，按浏览器当地日期计算。学习笔记与进度只存在当前浏览器，请定期在学习记录里导出。原 /study/ 链接和二维码仍可用。

[![网站发布状态](https://github.com/krysc-code/outfit-playbook/actions/workflows/pages.yml/badge.svg)](https://github.com/krysc-code/outfit-playbook/actions/workflows/pages.yml)

[灵感库](https://krysc-code.github.io/outfit-playbook/#/?section=library) · [只看喜欢](https://krysc-code.github.io/outfit-playbook/#/?liked=1&section=library) · [金句收藏夹](https://krysc-code.github.io/outfit-playbook/#/saved) · [牛仔裤灵感](https://krysc-code.github.io/outfit-playbook/#/?item=%E7%89%9B%E4%BB%94%E8%A3%A4&section=library) · [往期海报](https://krysc-code.github.io/outfit-playbook/#/?section=archive)

<a href="https://krysc-code.github.io/outfit-playbook/#/look/2026-12-11-01"><img src="media-2026-12-11-look-01.jpg" width="230" alt="绗缝小方格，遇见软针织：点击查看完整解读"></a>
<a href="https://krysc-code.github.io/outfit-playbook/#/look/2026-12-11-02"><img src="media-2026-12-11-look-02.jpg" width="230" alt="一块亮蓝，撑起软绒与牛仔：点击查看完整解读"></a>

图片来源：[ELLE Korea / @holliemercedes](https://www.elle.co.kr/article/1914404)、[CLASSY. / 摄影川﨑一貴，模特上西星来](https://classy-online.jp/fashion/574274/)。点击图片可阅读对应搭配。

## 可以怎么玩

- 打开每日海报，在图片上左右滑动即可循环翻看同一期的 10 套。电脑上也可以点击两侧箭头，或聚焦图片后按键盘方向键。
- 灵感库默认展示 4 套，点「查看全部」展开。搜索、筛选、直接选一套都会查找全部匹配结果。
- 点爱心表示喜欢，点带斜杠的爱心表示不喜欢。再点一次撤销。点「我喜欢」或「只看喜欢」回看，也可以继续筛选日期、风格、场景和单品。
- 点「借鉴这一点」旁的「收藏」保存金句。在收藏夹点金句，就能跳回原穿搭的解读和选材建议。
- 海报工具栏可切换三种版式、展开参考来源、下载海报或复制当前穿搭的独立链接。

喜欢、不喜欢和金句收藏各自保存于当前浏览器的本地存储。清除站点数据会清除这些记录，换设备、浏览器或站点不会自动同步。公开仓库和分享链接均不包含这些个人记录。

## 每日更新与发布

现有内容任务在北京时间 **11:40** 开始生成当天十套，保留所有历史内容。完成检查并同步到本仓库后，GitHub Actions 自动发布到同一个在线地址。

生成内容仍由现有任务完成，需要其运行环境和授权可用。GitHub Pages 负责展示与发布；11:40 是任务开始时间，不保证该分钟内完成。

[查看发布进度](https://github.com/krysc-code/outfit-playbook/actions/workflows/pages.yml) · [查看线上内容版本](https://krysc-code.github.io/outfit-playbook/version.json) · [查看同步清单](sync-status.json)

发布流程会核对网页、图片与清单的文件哈希，缺少图片或校验失败时停止发布，保留上一个成功版本。线上 version.json 记录实际发布的提交、最新日期与总套数。

## 下载或交给 WorkBuddy

在 Code 菜单选择 Download ZIP，保留根目录 index.html 和所有 media-* 图片的相对位置。可在解压目录运行 `python3 -m http.server 5181`，再打开 http://localhost:5181，完整体验海报导出。

outfit-source.zip 是当前源码与完整内容数据；图片从仓库根目录还原。outfit-playbook-workbuddy.zip 为 2026-12-10 首期存档，后续以仓库根目录和最新源码包为准。

让 WorkBuddy 阅读 [WORKBUDDY.md](WORKBUDDY.md)。已配置 GitHub Pages 自动发布；另一个 WorkBuddy 托管站点若需要使用，仍须单独配置。

## 修改源码

将 outfit-source.zip 解压到仓库下载目录，进入生成的 outfit-playbook/，使用 Node.js 22.13 或更新版本：

```sh
npm ci
npm run restore-assets
npm run build
npm run check
npm run preview
```

- src/：界面、筛选、路由与海报绘制。
- data/YYYY-MM-DD.json：每期完整内容，保留旧日期。
- assets/YYYY-MM-DD/：还原后的原图和补全示意。
- .github/workflows/pages.yml：GitHub Pages 发布流程，部署根目录网页与图片。
- [CONTENT_GUIDE.md](CONTENT_GUIDE.md)：每日内容要求。

`npm run sync:prepare` 生成分文件同步版及清单；将待上传文件提交到仓库根目录即可触发发布。不要删除现有 Pages 工作流。

参考图附真实来源；AI 补全明确标注。材质解读区分图片观察与实际选材建议。用户已授权仓库和 GitHub Pages 公开；原有私有网页的访问权限保持不变。
