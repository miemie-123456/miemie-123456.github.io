# 陈韵诗 · 赛博名片

一个纯静态的个人作品集 / 数字名片，托管在 GitHub Pages。

- 页面：`index.html`（HTML + CSS + 原生 JS，无任何依赖，无构建步骤）
- 内容：`data.js`（**改这个文件就够了**）
- 素材：`assets/`（架构图 4 张 + 简历 PDF 2 份）

## 一、改内容

打开 `data.js`，所有文字都在里面：

| 字段 | 作用 |
| --- | --- |
| `name` / `role` / `status` / `lead` | 首屏姓名、岗位、状态标签、一段介绍 |
| `meta` | 首屏下方的小标签，数组，可增删 |
| `resumes` | 简历列表，每项 `{ label, file }`，页面上会变成按钮 |
| `projects` | 作品列表，含标题、标签、简介、数据指标 `metrics`、细节 `sections` |
| `about` | 关于，段落数组 |
| `contacts` | 联系方式，`copy: true` 会显示复制按钮 |
| `footer` | 页脚说明 |

改完保存，提交到 GitHub，1 分钟左右自动更新。

## 二、换简历

1. 把新的 PDF 放进 `assets/`，例如 `assets/resume.pdf`；
2. 在 `data.js` 的 `resumes` 里改 `label` 或 `file`：

```js
resumes: [
  { label: "FDE 版", file: "assets/resume.pdf" }
]
```

第一项就是首屏「下载简历 PDF」按钮指向的文件。要放多个版本（比如技术版 / 产品版），在数组里加一项即可，页面会自动变成多个按钮。

## 三、换图片

作品卡右侧的封面来自 `projects[].cover`，细节里的架构图来自 `projects[].sections[].figure.src`。
把图片放进 `assets/`，改 `data.js` 里的路径即可。建议宽度 1200px 以内、单张 400KB 以下。

## 四、发布到 GitHub Pages

1. 在 GitHub 新建仓库，仓库名建议 `<你的用户名>.github.io`（这样网址就是 `https://<用户名>.github.io`，不带子路径）；
2. 把本文件夹全部内容推上去：

```bash
git init
git add .
git commit -m "init: cyber card"
git branch -M main
git remote add origin https://github.com/<用户名>/<仓库名>.git
git push -u origin main
```

3. 仓库 → Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`，保存；
4. 等 1 分钟，访问 `https://<用户名>.github.io` 或 `https://<用户名>.github.io/<仓库名>/`。

## 五、本地预览

直接双击 `index.html` 即可（内容在 `data.js` 里，不依赖服务器）。
如果浏览器限制本地脚本，也可以在当前目录执行：

```bash
python -m http.server 8080
```

然后打开 http://localhost:8080 。

## 六、小功能

- 右上角 ◐ 切换明暗主题，选择会记在浏览器里；
- 作品卡的「展开细节」是原生 `<details>`，可折叠架构图与流程说明；
- 联系方式旁的「复制」按钮，HTTPS 下走 Clipboard API，本地 http 走兼容方案。
