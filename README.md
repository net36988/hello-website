# 你好，世界 👋

一个部署在 GitHub Pages 上的单页面打招呼网站。

## 本地预览

直接用浏览器打开 `index.html` 即可。

## 部署到 GitHub Pages

1. 在 GitHub 上创建一个新仓库（例如 `hello-website`）
2. 将本项目推送到该仓库的 `main` 分支
3. 进入仓库 Settings → Pages → Source 选择 **GitHub Actions**
4. 推送代码后，`.github/workflows/pages.yml` 会自动部署
5. 部署完成后，访问 `https://<你的用户名>.github.io/hello-website/` 即可看到网站

## 快速推送命令

```bash
git init
git add .
git commit -m "feat: 添加打招呼单页面网站"
git branch -M main
git remote add origin https://github.com/<你的用户名>/hello-website.git
git push -u origin main
```
