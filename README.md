# 发票连续扫码

在 GitHub 创建空仓库，进入 Settings → Pages → Build and deployment，将 Source 设为 GitHub Actions。将本目录中的 dist、README.md 和隐藏目录 .github 一起提交到 main 分支。首次部署也可以在 Actions → Deploy invoice scanner → Run workflow 手动触发。部署完成后从 Actions 的 deployment 链接打开 HTTPS 页面。

手机浏览器允许摄像头权限后，逐张扫码。支持震动的设备会短震，另有绿色闪框及提示音。数据仅在当前页面内存中处理，刷新或退出前请导出。请勿将真实发票或导出表格提交到仓库。

dist/index.html 为自包含网页。主表无表头，按逗号拆列，D 列为文本，E 列金额为数值。空金额留空，异常金额保留原文，不计入合计。金额支持正负及最多两位小数，按分累计。按第 3、4 列去重选项同步影响合计和导出。
