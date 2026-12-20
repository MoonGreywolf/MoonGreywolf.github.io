# 张浩然 · 个人主页

一个简洁的英文学术主页，包含 **个人简介、教学、活动、联系** 四个部分。

## 页面结构

- 首页：`index.html`
- 样式：`assets/css/style.css`
- 字体：`assets/fonts/`（PT Sans，SIL Open Font License 1.1，许可证见 `assets/fonts/OFL.txt`）
- 课件：`assets/files/`（教学部分的两份 PDF，点击对应按钮下载）
- 图标：`assets/favicon.svg`

## 本地预览

```powershell
cd moongreywolf.github.io
python -m http.server 8000
```

打开 <http://localhost:8000/>。

## 发布与更新

仓库为 `MoonGreywolf/MoonGreywolf.github.io`，网址为 <https://moongreywolf.github.io/>，已启用 GitHub Pages。

```powershell
git clone git@github.com:MoonGreywolf/MoonGreywolf.github.io.git
cd MoonGreywolf.github.io

# 修改 index.html 或 assets/css/style.css 后
git add .
git commit -m "Update homepage"
git push
```

推送到 `main` 后 GitHub Pages 会自动重新发布。如果使用 HTTPS 方式克隆，把上面命令中的 SSH 地址换成 `https://github.com/MoonGreywolf/MoonGreywolf.github.io.git`。

## 更新内容

- 页面文案：编辑 `index.html`
- 颜色、字号、间距、按钮样式：编辑 `assets/css/style.css`
- 页面为英文单页，无中文页面和语言切换。
- 页面中未放照片、手机号、GPA、排名或完整 CV PDF；邮箱、2027 年入学信息如不想公开，可直接删除对应段落。
- 如改用普通项目仓库（网址形如 `https://moongreywolf.github.io/仓库名/`），需要同步修改 `index.html` 中的 canonical 地址和 `sitemap.xml`。

## 文件结构

```text
.
├── index.html              # 英文首页
├── assets/
│   ├── css/style.css
│   ├── files/
│   │   ├── 2026-12-10-calculus-review.pdf
│   │   └── 2026-12-17-calculus-review.pdf
│   ├── fonts/
│   │   ├── OFL.txt
│   │   ├── PTSans-Bold.woff
│   │   └── PTSans-Regular.woff
│   └── favicon.svg
├── robots.txt
├── sitemap.xml
├── .nojekyll
└── README.md
```
