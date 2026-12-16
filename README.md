# 任航希个人主页（GitHub Pages 部署包）

此目录是静态站点，可直接作为 GitHub 仓库根目录。只含 index.html、静态资源和 GitHub Actions 部署工作流；原始证书、成绩单和个人文件没有打包。

## 部署

1. 在 GitHub 创建空仓库，将本目录中的所有内容上传到仓库根目录，并推送到 `main` 分支。
2. 在仓库 Settings → Pages → Build and deployment 中选择 GitHub Actions。
3. 在 Actions 页面确认 `Deploy personal site to GitHub Pages` 工作流通过。完成后页面地址会显示在 workflow 部署记录和 Settings → Pages 中。

部署前请再次核对页面中的姓名、邮箱、学历和成果事实。公开版证书遮挡了证书编号、团队成员信息及二维码；不要将原始扫描件或成绩单提交至公开仓库。
