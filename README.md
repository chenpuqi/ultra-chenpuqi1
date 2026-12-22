# AI Offers · @chenpuqi1

一个静态导航页面，包含 Claude、OpenAI、Gemini 官方申请入口及 YBQS Token 链接。

## 本地预览

直接打开 `index.html`，或在此目录执行：

```bash
python -m http.server 8080
```

然后访问 `http://localhost:8080`。

## GitHub Pages

1. 在 GitHub 新建仓库，将本目录**里面的全部文件**上传到仓库根目录。
2. 默认分支使用 `main`。
3. 打开仓库 **Settings → Pages → Build and deployment**，Source 选择 **GitHub Actions**。
4. 推送到 `main` 后，`.github/workflows/deploy.yml` 会自动发布页面。
5. 在 Actions 或 Pages 页面查看生成的访问地址。

```bash
git init
git add .
git commit -m "Initial AI offers page"
git branch -M main
git remote add origin https://github.com/chenpuqi1/REPOSITORY.git
git push -u origin main
```

请将 `REPOSITORY` 换成实际仓库名。
