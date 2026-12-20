# 个人主页

一个简洁的英文学术主页，包含 **个人简介、论文、教学、活动、联系** 五个部分；每个部分都是独立页面。

## 页面与 URL

- About（首页）：`index.html` → `/`
- Publications：`publications/index.html` → `/publications/`（当前为占位页）
- Teaching：`teaching/index.html` → `/teaching/`
- Activities：`activities/index.html` → `/activities/`
- Contact：`contact/index.html` → `/contact/`

公共资源：

- 样式：`assets/css/style.css`
- 字体：`assets/fonts/`（PT Sans，SIL Open Font License 1.1，许可证见 `assets/fonts/OFL.txt`）
- 课件：`assets/files/`（教学页的两份 PDF，点击对应按钮下载）
- 图标：`assets/favicon.svg`

## 本地预览

```powershell
cd moongreywolf.github.io
python -m http.server 8000
```

打开 <http://localhost:8000/>，通过顶部导航访问各独立页面。

## 发布与更新

仓库为 `MoonGreywolf/MoonGreywolf.github.io`，网址为 <https://moongreywolf.github.io/>，已启用 GitHub Pages。

```powershell
git clone git@github.com:MoonGreywolf/MoonGreywolf.github.io.git
cd MoonGreywolf.github.io

# 修改页面或样式后
git add .
git commit -m "Update homepage"
git push
```

推送到 `main` 后 GitHub Pages 会自动重新发布。如果使用 HTTPS 方式克隆，把上面命令中的 SSH 地址换成 `https://github.com/MoonGreywolf/MoonGreywolf.github.io.git`。

## 更新内容

- About 文案：编辑 `index.html`
- Publications 文案：编辑 `publications/index.html`
- Teaching 文案：编辑 `teaching/index.html`
- Activities 文案：编辑 `activities/index.html`
- Contact 文案：编辑 `contact/index.html`
- 颜色、字号、间距、按钮样式：编辑 `assets/css/style.css`
- 站点为英文多页，无中文页面和语言切换。
- 首页 `<head>` 中的 `google-site-verification` 标签用于 Google Search Console 验证，不要删除。
- 页面中未放照片、手机号、GPA、排名或完整 CV PDF；邮箱、2027 年入学信息如不想公开，可直接删除对应段落。
- 如改用普通项目仓库（网址形如 `https://moongreywolf.github.io/仓库名/`），需要同步修改各页面的 canonical 地址和 `sitemap.xml`。
- 站点地图包含首页和四个模块页；更新页面后可重新向 Google Search Console 提交 `sitemap.xml`。

## 文件结构

```text
.
├── index.html              # About / 首页
├── publications/
│   └── index.html          # Publications
├── teaching/
│   └── index.html          # Teaching
├── activities/
│   └── index.html          # Activities
├── contact/
│   └── index.html          # Contact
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
