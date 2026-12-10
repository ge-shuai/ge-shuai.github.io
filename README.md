# 戈帅的个人主页

一个明亮、生活化的静态个人主页，包含：

- 关于我
- 研究项目
- 电视剧分享
- 生活碎片
- 联系方式

技术栈：原生 HTML / CSS / JavaScript，无构建步骤，无外部运行时依赖。

## 本地预览

直接双击 `index.html`，或在目录中运行：

```bash
python -m http.server 8080
```

然后访问 `http://localhost:8080`。

## 部署到 GitHub Pages

推荐将仓库命名为 `ge-shuai.github.io`，这样可以直接使用用户主页地址。

1. 在 GitHub 新建仓库 `ge-shuai.github.io`，选择 Public。
2. 将本目录中的文件上传或推送到仓库的 `main` 分支。
3. 打开仓库页面，进入 `Settings → Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. 分支选择 `main`，目录选择 `/ (root)`，点击 `Save`。
6. 等待 GitHub Pages 完成部署，访问 `https://ge-shuai.github.io`。

也可以在仓库目录中使用命令行推送：

```bash
git init
git add .
git commit -m "Initial personal homepage"
git branch -M main
git remote add origin https://github.com/ge-shuai/ge-shuai.github.io.git
git push -u origin main
```

如果使用其他仓库名，页面会部署到 `https://ge-shuai.github.io/<仓库名>/`；本站资源均使用相对路径，也可以正常工作。

## 后续更新

- 修改文字：编辑 `index.html`。
- 修改颜色和布局：编辑 `index.html` 顶部的 CSS。
- 添加照片：放入 `assets/`，然后在 HTML 中使用相对路径引用。
- 添加研究或追剧条目：复制对应的卡片结构，修改标题、描述和链接即可。
