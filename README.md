# 张浩然 · 个人主页

一个简洁的中英双语学术主页，包含 **个人简介、教学、活动、联系** 四个部分。版式参考了 [Jiyuan Zhang 的个人主页](https://jiyuanzhangmath.github.io/)：深色页眉、白色纸张式内容区、灰色外围背景、蓝色链接与 PT Sans 字体，并适配桌面和手机。

## 页面结构

- 中文首页：`index.html`
- 英文版：`en/index.html`
- 样式：`assets/css/style.css`
- 字体：`assets/fonts/`（PT Sans，SIL Open Font License 1.1，许可证见 `assets/fonts/OFL.txt`）
- 图标：`assets/favicon.svg`

## 本地预览

```powershell
cd moongreywolf.github.io
python -m http.server 8000
```

打开 <http://localhost:8000/>。英文版为 <http://localhost:8000/en/>。

## 发布与更新

仓库为 `MoonGreywolf/MoonGreywolf.github.io`，最终网址为 <https://moongreywolf.github.io/>。

```powershell
git clone git@github.com:MoonGreywolf/MoonGreywolf.github.io.git
cd MoonGreywolf.github.io

# 修改 index.html、en/index.html 或 assets/css/style.css 后
git add .
git commit -m "Update homepage"
git push
```

首次发布时，进入仓库 **Settings → Pages**，将 **Source** 设为 **Deploy from a branch**，分支选择 `main`、目录选择 `/ (root)`，保存即可。如果使用 HTTPS 方式克隆，把上面命令中的 SSH 地址换成 `https://github.com/MoonGreywolf/MoonGreywolf.github.io.git`。

## 更新内容

- 中文文案：编辑 `index.html`
- 英文文案：编辑 `en/index.html`
- 颜色、字号、间距：编辑 `assets/css/style.css`
- 页面中未放照片、手机号、GPA、排名或完整 CV PDF；邮箱、2027 年入学信息如不想公开，可直接删除对应段落。
- 如改用普通项目仓库（网址形如 `https://moongreywolf.github.io/仓库名/`），需要同步修改两个页面中的 canonical / hreflang 地址和 `sitemap.xml`。

## 文件结构

```text
.
├── index.html              # 中文首页
├── en/
│   └── index.html          # 英文版
├── assets/
│   ├── css/style.css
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
