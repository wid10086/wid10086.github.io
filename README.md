# 宋昌泽 · 在线简历（wid10086.github.io）

零依赖静态站点：单页 `index.html` + `styles.css`，无构建过程，直接托管在
GitHub Pages。页面 **1:1 复刻本地 LaTeX 简历（`简历-原版/main-cn.tex` 编译的
`简历-原版.pdf`）**：屏幕为 A4 单栏版式、深蓝章节线、楷体日期；打印 / 导出
PDF 时自动切换为 newfuture.cc/CV 视觉风格（衬线字体、章节左栏蓝色标题、
灰底子条目、页眉三分栏）。页脚为「下载 (PDF)」与「更新 @ 日期」两项文字，
格式统一、无按钮，点击「下载 (PDF)」直接下载仓库中的 `resume.pdf`；页脚
作为页底细线随页输出。

## 文件

| 路径 | 说明 |
| --- | --- |
| `index.html` | 在线简历（原版 PDF 的 1:1 复刻，页脚为「下载 (PDF)」文字链接） |
| `styles.css` | 屏幕排版 + `@media print` 打印规则（newfuture 视觉风格） |
| `resume.pdf` | 页脚「下载 (PDF)」指向的静态简历 PDF（随内容更新替换） |
| `photo.jpg` | 证件照（源自 `简历-原版/证件照.jpg`） |
| `.nojekyll` | 关闭 Jekyll，纯静态托管 |
| `.gitignore` | `简历-原版/`、`简历-原版.pdf`、`.edge-headless/` 不进入仓库 |

## 部署

```bash
git add -A
git commit -m "initial: online resume (LaTeX replica, downloadable PDF, newfuture-style print)"
git push -u origin main
```

仓库名为 `wid10086.github.io`（`<用户名>.github.io` 约定），推送后 GitHub
Pages 自动部署；若未自动开启，到 `Settings → Pages → Deploy from a branch`
选 `main` / `(root)` 即可。部署后访问 <https://wid10086.github.io/>。

## 日常维护

- **改文案**：直接编辑 `index.html`；内容以 `简历-原版/main-cn.tex` 为准，
  两边保持同步。
- **换照片**：替换 `photo.jpg`（保持文件名不变）。
- **更新 PDF**：重新编译 `简历-原版/main-cn.tex` 后，用新的 `简历-原版.pdf`
  覆盖 `resume.pdf` 一并提交；页脚「更新 @ 日期」随每次内容更新修改。

## 内容来源

原始 LaTeX 简历保存在本地 `简历-原版/`（`main-cn.tex` + `证件照.jpg`，已被
`.gitignore` 排除，不会发布到网站）。`resume.pdf` 是 `简历-原版.pdf` 的
副本，随仓库发布，供页脚「下载 (PDF)」直接下载。
