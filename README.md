# jamlab — 把好奇心，折腾成真。

jamlab 首页的首版可交互原型。奶油白的实验室里有机械臂、示波器、探测小车，角落里有一台厚重的未来核心机。包含 LearnEverything、Data Lab、小小实验室与正在读入口、后续项目位置和实验室介绍。

## 本地预览

在此目录运行：

```sh
python3 -m http.server 8770 --bind 0.0.0.0
```

打开 <http://localhost:8770/>。请通过 HTTP 访问，浏览器不允许通过 `file://` 正常加载 ES modules。

- 点击实验室的 `+` 查看装置，或让装置做出回应。
- 「启动核心」改变核心灯光和示波器信号。
- 「关灯看看」切换夜间灯光。
- 「暂停」停止场景动画；系统设置减少动画时默认暂停。
- 装置弹窗支持键盘导航、Esc 关闭及焦点返回。

这是视觉概念稿；CORE.001 和桌面装置不代表已经发布的实体产品。首页使用 `jamlabq/jamlabq.github.io` 仓库的 GitHub Pages 发布，与已有 LearnEverything 项目站点独立。

## 提交与发布

1. 在 GitHub 的 `jamlabq` 账号下创建公开仓库 **`jamlabq.github.io`**。创建时不勾选自动生成 README、许可证或 `.gitignore`，本地已经准备了文件与历史。
2. 将本地 `main` 推送到该仓库：

   ```sh
   cd /work/hua2/projects/jamlabq.github.io
   git push -u origin main
   ```

   本机沿用 LearnEverything 的 SSH 连接别名 `github-jamlabq`。其他电脑可将远程地址换成 `git@github.com:jamlabq/jamlabq.github.io.git`。
3. 打开仓库 **Settings → Pages**，Source 选 **GitHub Actions**。工作流 **Publish jamlab** 会检查并发布首页。
4. 等待 Pages 部署完成，访问 <https://jamlabq.github.io/>。

工作流仅发布 HTML、CSS、JavaScript、素材和第三方许可证。`.nojekyll` 保留静态发布兼容性。后续修改后执行 `git add`、`git commit`、`git push`，Pages 会自动更新。

## 页面与依赖

- `index.html`：文案、导航、项目卡和装置弹窗。
- `styles.css`：桌面/手机布局、颜色及静态显示。
- `app.mjs`：控件、弹窗与场景加载降级。
- `lab-scene.mjs`：用几何体创建的 Three.js 实验室、灯光与动画。
- `assets/jamlab-logo.png`：用户提供的原版 jamlab 标识，页头、页尾共用；`assets/favicon.png` 为同图缩小的浏览器图标。
- `assets/lab-day.webp`：实际 3D 场景的静态截图，支持无 WebGL 或无 JavaScript 的浏览器。
- `vendor/three.module.min.js`：本地固定版本 Three.js **0.169.0**，MIT 许可证见 `vendor/THREE-LICENSE.txt`。

无需构建步骤、包管理器或运行时 CDN 请求。场景离开视口、页面隐藏或动画暂停时停止渲染。项目入口分别为 <https://jamlabq.github.io/LearnEverything/> 和 <https://jamlabq.github.io/data-lab/>。

## 检查

```sh
node --check app.mjs
node --check lab-scene.mjs
python3 -m pip install playwright
python3 -m playwright install chromium
python3 tests/browser_check.py
```

检查脚本会自动启动临时静态服务器。优先使用 `/opt/google/chrome/chrome`，也可以设置 `CHROME_BIN`，否则使用 Playwright Chromium。通过软件 WebGL 检查实际场景、操作反馈、键盘弹窗、加载期间操作、12 种视口、3D 加载失败及禁用 JavaScript；截图输出到忽略跟踪的 `build/`。

设计说明见 `docs/homepage-plan.md`。

## 小小实验室

儿童知识系列总览位于 `/kids/`，线上地址 <https://jamlabq.github.io/kids/>。独立的 `kids/index.html`、`kids/styles.css` 和 `kids/workbench.svg` 构成静态页面；家长说明使用原生 `details`，整个页面不依赖 JavaScript。

目前收录《编码》给孩子（25 章）与“数学为什么长这样”（7 个主题、49 页），分别链接到既有独立站点的目录和第一课。增加专题时，在 `kids/index.html` 的探索区补充真实标题、问题路线、阅读方式与已核验的入口。未来方向与已开放专题分别呈现，不给尚未制作的课程添加可点击入口。

主站通过 `.kids-card` 进入该系列。Pages 工作流同时发布 `kids/` 目录。学习原则与视觉提案见 `docs/designs/kids/proposal.md`；`tests/browser_check.py` 同时检查系列页和主站。

## 正在读

阅读栏目位于 `/reading/`，线上地址 <https://jamlabq.github.io/reading/>。首页导航和 `.reading-card` 均可进入，页面不依赖 JavaScript。

技术与非技术材料直接维护在 `reading/index.html`，每项记录推荐日期、标题、作者/来源、链接、推荐原因、阅读起点与实际状态。2026-12-07 回顾过往记录后，现有 21 项材料（技术 13 项、人文 8 项）。浏览记录中的候选经筛选后标为“推荐待读”；《资治通鉴》、Rust 第 1 章和《万历十五年》分别保留有依据的阅读状态、范围及确认时间。后续推荐在当次交互继续补入；重复材料更新原条目并保留首次推荐日期，进度只按用户反馈修改。更新时同步页首日期与条目统计，保持稳定锚点与两组分类。

2026-12-08 增加 [资源索引](https://jamlabq.github.io/reading/resources.html)，静态内容位于 `reading/resources.html`。84 项资源分为课程与教材、模型与推理实现、Agent 与上下文、系统网络与性能、软件工程与数据系统、科技史与人文、工具与教学项目、资料导航八类，每项注明来源、类型、推荐原因、阅读起点、日期与状态。另有 7 项链接回书桌已有条目，保留原推荐日期与阅读状态。原始资料、私人会话和核验底稿不进入网站仓库。

详细维护规则见 [reading/AGENTS.md](reading/AGENTS.md)。Pages 工作流仅复制阅读目录的 `index.html`、`resources.html` 与 `styles.css`，不将维护说明发布为站点资源。书桌初版实现和验证范围见 [页面实施说明](docs/superpowers/plans/2026-12-07-reading-page.md)。
