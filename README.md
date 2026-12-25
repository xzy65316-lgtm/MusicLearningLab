# 知音研习室 · Zhiyin Studio

> 把「会弹」变成「讲得清」：一套面向会一点乐器、想系统补乐理的学习者的轻量音乐基础诊断与互动教学工具。基于 AI 辅助开发（Vibe Coding）形成可分发的产品原型；不是音乐生成模型，也不依赖在线大模型判题。

## 01 ｜需求与产品判断

音乐爱好者常常能按出 C、Am，却无法说明根音、三音、五音与转位。直接给所有学习者同一套教程，不容易区分「真正会了」「查阅后会做」「蒙对了」和「不知道」。知音研习室把学习流程拆为 **定位 → 概念讲解 → 动手练习 → 检测与回看 → 导出记录**，先通过多维度信息定位学习起点，再用一个完整的三和弦课验证讲解方式。

### 可体验的功能

| 模块 | 实际成品 |
| --- | --- |
| 音乐基础摸底 | 8 维度：读谱与记谱、节奏与节拍、音程、音阶与调性、和弦与和声、曲式与分析、中国音乐史、西方音乐史。32 道客观题 + 3 道文字应用题；记录作答与把握程度、独立/查阅/求助，支持「暂时不会」与分次填写。导出 TXT/JSON，由辅导者阅卷、确定学习起点。 |
| 认识三和弦 | 基础乐理第 01 课：七节文字互动，围绕大/小三和弦、根音/三音/五音、根音与低音、第一转位和四步分析法。用 SVG 谱例、键盘与随堂问答帮助建立可解释的知识。 |
| 检测反馈 | 从 15 道自编测试题中按 6 个概念组组出 6 题，提交后查看解析、对应课节；支持笔记与 Markdown 学习记录导出。 |
| 本地学习 | 两个页面可独立打开，不需注册；答题与笔记的保存设计依赖当前浏览器本地存储，不做跨设备云同步。 |
| DSH 接入 | 已有 `dsh-plugin-zhiyin@0.1.0`，可把离线页面与用法说明接入 DeepSeek Harness 的 agent 工具链（非实时 AI 学习分析）。 |

## 02 ｜运行与作品演示

- 下载本仓库 ZIP，解压后双击 [`index.html`](index.html)；按顺序打开 [`01-assessment.html`](01-assessment.html) 和 [`02-triads.html`](02-triads.html)。它们是已打包的 HTML 成品，内置 JavaScript、CSS、谱例渲染库和字体，无需 npm 构建。
- 或在仓库目录下运行 `python3 -m http.server 8000`，在浏览器打开 `http://localhost:8000/`。这也是同一来源保存数据的推荐本地体验方式；不同地址、浏览器或设备之间不会同步。
- 快速体验建议：用 2 分钟看摸底卷的作答/把握度设计，随后进入三和弦课观察谱例、知识解释、随堂题和检测回看。不要求填写实名或上传真实学习记录；导出后由学习者决定是否分享。
- 公开入口移除了原 WorkBuddy 统计脚本和访问参数透传。两份课程页面与原插件中的页面保持原字节一致。页面含公开参考资料链接及 VexFlow 内部备用字体 URL，主要字体已内嵌；全链路零网络请求尚待真实浏览器复测。

## 03 ｜开源复用：具体用在产品什么地方？

下列版本据已有交付 NOTICE 及内嵌组件许可记录（React 版本亦可从实际 bundle 识别），不是将本项目的原创产品设计归为现成开源项目。许可证完整文本随成品内嵌保留；更多归属、字体版权与内容来源见 [THIRD_PARTY.md](THIRD_PARTY.md)。

| GitHub 上游项目 | 交付记录中的锁定版本 | 许可 | 复用位置 |
| --- | --- | --- | --- |
| [React / React DOM](https://github.com/facebook/react) | 19.2.6 | MIT | 两个学习页面的界面渲染、交互状态与挂载 |
| [VexFlow](https://github.com/vexflow/vexflow) | 5.1.0 | MIT | 五线谱谱例的绘制与排版（vexflow/bravura 入口） |
| [react-markdown](https://github.com/remarkjs/react-markdown) | 10.1.0 | MIT | 课程文本、题目解析的 Markdown 渲染（仅 02 页面） |
| [remark-gfm](https://github.com/remarkjs/remark-gfm) | 4.0.1 | MIT | GFM 语法扩展（仅 02 页面） |
| [Lucide](https://github.com/lucide-icons/lucide)（lucide-react） | 1.31.0 | ISC | 学习界面图标 |
| [esbuild](https://github.com/evanw/esbuild) | 0.28.0 | MIT | 原交付的本地构建工具；不是运行时依赖 |
| [VexFlow Fonts](https://github.com/vexflow/vexflow-fonts) / [Bravura](https://github.com/steinbergmedia/bravura) | 实际嵌入 Bravura 与 Academico 常规/粗体字形 | SIL OFL-1.1（与 VexFlow JS 的 MIT 分开） | SVG 乐谱的音符/符号及文字字体 |

知识依据另有 [Open Music Theory（第 2 版）· Triads](https://viva.pressbooks.pub/openmusictheory/chapter/triads/)（CC BY-SA 4.0；作者 Mark Gotham、Kyle Gullings、Chelsey Hamm、Bryn Hughes、Brian Jarvis、Megan Lavengood、John Peterson）。其 [GitHub](https://github.com/openmusictheory/openmusictheory.github.io) 为旧版站点源码仓库，这里是知识参考而非代码依赖，未复制其插图。项目中文讲解、测评与题库为原交付中自编内容。不含受版权保护的歌曲、仿写旋律或音频。

### DeepSeek Harness 插件（独立于网页版）

真实的现有预构建 [`dsh-plugin-zhiyin-0.1.0.tgz`](dsh-plugin-zhiyin-0.1.0.tgz) 采用 MIT 授权，`engines.dsh: >=0.3.0-rc.1 <0.4.0`，peer dependencies 为 `@deepseek-ai/cordis ^4.2.1` 与 `@deepseek-ai/dsh-tools >=0.3.0-rc.1 <0.4.0`。原 README 记载开发时使用 `dsh 0.3.0-rc.3` 和 Node `24.24.0`，本次发布候选未在真实 DSH 环境重新安装。

如已有兼容 DSH 环境，可依据原插件使用说明尝试：

```bash
dsh plugin --profile web add ./dsh-plugin-zhiyin-0.1.0.tgz
# 重启 dsh web 后使用；卸载：
dsh plugin --profile web remove dsh-plugin-zhiyin
```

三个实际注册工具：`zhiyin_guide`（按章节返回用法、边界及优化说明）、`zhiyin_open`（打开包内本地页面，`launch=false` 仅返回路径）、`zhiyin_attribution`（返回开源归属）。插件不读取用户浏览器答卷，不把答题数据传输给模型。发行包内可审查 `package/lib/index.js`、`package/lib/content.js`、`package/package.json` 和文档。此处交付的是成品与预构建包，不声称提供完整未压缩的原始 React 工程或可一键复现的构建环境。

## 04 ｜与 AI 产品实习生岗位的能力对应

| 能力要求 | 项目中已有的体现 | 尚需验证/完善 |
| --- | --- | --- |
| 识别学习/研究中的实际问题 | 以「会演奏但讲不清原理」切入，将复杂知识拆成可定位的技能维度；用自信度与求助记录避免只看正确率 | 扩充真实学习者访谈，比较不同难度起点的需求 |
| 独立完成相对完整项目、AI Coding | 用 AI 辅助开发形成诊断卷、互动课、检测、导出、落地入口和 DSH 插件的可分发成品；复用成熟开源乐谱与 UI 组件 | 补完整工程源码与构建流程，记录完整迭代过程；不冒称全部手写代码或原创开源组件 |
| 信息架构、功能与交互体验 | 入口分成「先定位 / 再学」；以谱例、键盘示意和错题回看衔接概念；本地进度与数据导出降低学习恢复成本 | 实机验证移动端显示、跨设备迁移和学习者自主回看行为 |
| 真实任务、数据、评测与迭代 | 可导出诊断和学习记录，提供按知识点分组的检测与反馈，为后续评估提供可解释数据 | 目前无可核验的真实同学样本与成效统计，不把课程内部检测当作外部用户反馈 |
| 研发与算法协作、上线跟踪 | 将 UI、谱例、规则化测试和 DSH 工具接口作为可分别评审的模块；已有公开候选及第三方归属说明 | 尚无真实跨团队协作证据，不声称已经持续跟踪或上线正式运营 |

### 建议的下一轮小样本验证（计划，未执行）

邀请 2–3 位愿意参与的初学者或已有乐器经验的学习者。在使用前后分别给出同概念但不同数字/根音的解释题，例如更换三和弦根音、判断根音和低音；记录是否独立正确解释、首次操作耗时、返回课程的原因及次日能否迁移。只记录匿名编号、任务结果和自愿给出的反馈，不把自己的操作测试计入用户研究。优先修改阻碍完成任务的具体界面与解释，再复测等难度新题；不根据小样本推断普遍学习效果。

## 05 ｜核验状态与使用边界

- 公开候选核验：入口跳转目标存在；两份 HTML 原字节不变、内嵌许可证/字体及本地保存导出代码存在；各 JS bundle 通过 Node 语法检查；原插件归档路径安全、包内两份页面与仓库页面字节一致；用 mock `defineTool` 验证三个工具注册、说明/归属返回、两个页面路径解析（不启动浏览器）和无效参数报错。
- 云端测试环境没有可运行的 Chromium 二进制，本次不能重新验证实际浏览器交互、跨端 UI 或真实 DSH 安装。原插件自带优化报告记录了更早的端到端测试和依赖版本比较；这里没有重新运行那些测试。
- 目前只实现三和弦这一课；减三和弦、增三和弦和第二转位未充分展开。没有音频、实时听辨、课程推荐模型、自动阅卷反馈或跨设备账号体系。检测主要为规则化内容，摸底文字题需要辅导者评阅。

## 06 ｜许可与文件约定

- 第三方软件与字体保持原有许可证。完整内嵌许可、字体许可证和知识来源详见 [THIRD_PARTY.md](THIRD_PARTY.md)。
- DSH 插件原包代码沿用其 [MIT 许可](licenses/DSH-plugin-MIT.txt)。公开作品展示并不自动给原创课程与页面新增开源授权；引用/改编的 OMT 内容仍按 CC BY-SA 4.0 处理。
- 本候选不包含个人学习/答题记录、原分享凭据、分析跟踪、第三方歌曲和录音或教材原始文件。
