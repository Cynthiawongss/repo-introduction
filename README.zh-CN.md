# repo-introduction

[English](README.md) · 简体中文 · [安装](docs/INSTALL.md) · [完整案例](examples/ringcay.md) · [更新记录](CHANGELOG.md)

**把一个真实项目，做成陌生人一看就懂的 GitHub 首页：单语或双语 README、真实截图，需要时再加一张封面，每一句都对照代码核实过。**

![本仓库封面：一张 ringcay 项目的 README 页面，页面上的图注、按钮名、数字和截图各自连线到背后的依据：概念封面、写着这个按钮名的那行代码、目录里数出来的数量、真实运行的截图。](assets/hero.png)

*概念插图，用本 skill 自带的封面模板制作。图中的页面和截图来自 [ringcay](https://github.com/Cynthiawongss/ringcay)。*

这是一个给 Claude 用的 skill，其他能读取 `SKILL.md` 的智能体也能用。它先读代码，然后按你的要求：写 README 或把旧的更新到最新、审别人写的稿子、截真实截图、做封面、写发布说明。只有你说了要发布，它才会发布。

## 它给自己定的规矩

| 规矩 | 怎么做到 |
|---|---|
| 先讲结果，再给一个具体例子 | 页面顺序和模板都从“用户得到什么”和一个“输入 → 结果”的例子开始 |
| 按钮名和数字来自代码 | `check_readme.py --source` 对源码里找不到的粗体按钮名和代码术语逐一提醒 |
| 陌生人看得懂首屏 | 让一个没看过对话的读者只看首屏，必须答出：是什么、给谁、怎么开始、哪些还不是真的 |
| 截图是真实产品的完成状态 | `shoot.mjs` 固定视口截图，页面没停下来就输出 `MOVING` |
| 封面要贴题 | 用真实素材或产品自己的代码做；一次一张编号候选；你提的意见只改你说的那一处 |
| 你说了算 | 审稿先出报告，你同意才改；用付费额度、确定封面、发布，都一定先问你 |

## 模式和深度

| 模式 | 这样说就行 |
|---|---|
| 撰写 | “给这个项目写 README。” |
| 更新 | “代码改过了，把 README 更新一下。” |
| 审稿 | “这份 README 是别的 AI 写的，写得好吗？”（先给你报告） |
| 发布说明 | “写一下 v1.2 的发布说明。” |

深度取能满足要求的最小一档：**Text**（README、About、topics）、**Standard**（再加真实截图或终端输出）、**Full**（再加封面）。它会告诉你选了哪一档。

## 例子：ringcay

[ringcay](https://github.com/Cynthiawongss/ringcay) 是一个网页原型：一枚戒指长成一座 3D 小岛，岛上装着情侣或朋友的回忆。这套方法就是从这个案例总结出来的，所以它发生在 skill 写成之前。之前 AI 生成的封面都没通过：太可爱、太灰，或者不贴题。

| 步骤 | 做了什么 |
|---|---|
| 理解需求 | 读交接文档和主人的原话：情侣和朋友、白天、温馨、成熟不幼稚；保留"戒指里有一个世界"的核心 |
| 封面 | 用网站自己的 Three.js 戒指和小岛代码渲染。引线把长椅、长桌、内圈刻字和宝石分别连到它们的故事 |
| 自审 | 给用户看候选 01 之前，先自己渲染、看图、修改了好几轮，并且把还存在的弱点一起告诉用户 |
| 反馈 | "戒圈有点素。"只改戒圈：一颗海蓝宝、五颗小彩石、藤蔓刻纹、珠边。通过 |
| README | 保留原有草稿，先对照代码核实按钮名和数字；换掉没通过的旧封面，删掉一张在动画中途截的截图 |
| 发布 | 先合并 GitHub 上新增的两个提交，再推送，并核对线上 README 和图片 |

[看完整案例 →](examples/ringcay.md)

## 安装

**Claude Code：** 把 skill 文件夹复制到 skills 目录。

```sh
git clone https://github.com/Cynthiawongss/repo-introduction.git
cp -R repo-introduction/skills/repo-introduction ~/.claude/skills/
```

**Claude 应用：** 在[最新发布页](https://github.com/Cynthiawongss/repo-introduction/releases/latest)下载 `repo-introduction-skill.zip`，然后在 设置 → Capabilities → Skills 里上传。

其他宿主和更新方法见 [docs/INSTALL.md](docs/INSTALL.md)。

## 设置你自己的偏好

默认是中性的：一份用你的语言写的 README，没有固定风格。想让它更合你的习惯，就在 skill 文件夹里写一个 `preferences/local.md`（README 语言、默认深度、语气、喜欢和不喜欢的视觉风格）。模板在 [preferences/README.md](skills/repo-introduction/preferences/README.md)。作者自己的偏好文件作为示例一起发布，只在她自己的仓库上使用。

## 里面有什么

| 路径 | 用途 |
|---|---|
| [`SKILL.md`](skills/repo-introduction/SKILL.md) | 先定模式、深度、语言和什么时候该问 → 读项目 → 写 → 做图 → 整理 → 检查 → 发布 → 汇报 |
| [`preferences/`](skills/repo-introduction/preferences/README.md) | 每个人的默认偏好，以及写自己偏好的模板 |
| [`references/method.md`](skills/repo-introduction/references/method.md) | 定位、页面结构、例子、双语写法、非网页类项目 |
| [`references/visuals.md`](skills/repo-introduction/references/visuals.md) | 截图和封面怎么做、怎么自审 |
| [`references/readme-review.md`](skills/repo-introduction/references/readme-review.md) | 用产品经理的角度审一份 README |
| [`templates/cover.html`](skills/repo-introduction/templates/cover.html) | 1920×1080 编辑排版封面模板，自动计算引线，带颗粒质感 |
| [`scripts/shoot.mjs`](skills/repo-introduction/scripts/shoot.mjs) | 调用本机 Chrome 截图、导出封面 |
| [`scripts/check_readme.py`](skills/repo-introduction/scripts/check_readme.py) | 检查链接、图片、本机路径、中英文一致性、按钮名是否在源码里；单语双语都能查 |

## 环境要求和限制

- 脚本需要 **Node 22+** 和本机的 **Chrome、Chromium、Edge 或 Brave**（`shoot.mjs`），以及 **Python 3**（`check_readme.py`）。不用装任何依赖包。
- 封面模板的字体从 Google Fonts 加载，所以渲染时需要联网。
- `check_readme.py` 只能找机械性问题，判断不了文案好不好、封面贴不贴题。
- 目前的证据：ringcay（发生在 skill 写成之前）、本仓库，以及一次完整的新会话 Write / Standard 实跑（[squish](https://github.com/Cynthiawongss/squish)，覆盖 `shoot.mjs` 截图、`check_readme.py` 校验、陌生人测试与 GitHub Pages 上线核对）。更新、审稿、发布说明三种模式以及 CLI／库类项目还有待新会话实测。`shoot.mjs` 只在 macOS 的 Chrome 上测试过。详见 [validation](validation/README.md)。
- `shoot.mjs` 只能截浏览器页面；CLI 项目用代码块里的真实输出。
- AI 生图是可选项，用之前一定先问；本 skill 不附带任何生图模型。

## 来源和许可证

这套方法总结自 2026 年 11 月为七个真实仓库写介绍的工作。MIT 许可证，见 [LICENSE](LICENSE)。
