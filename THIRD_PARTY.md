# 第三方组件与内容来源声明（NOTICE）

本插件（`dsh-plugin-zhiyin`）自身的代码以 MIT 许可发布（见 `LICENSE`）。
插件包内 `pages/` 下的两份 HTML 为《知音研习室 · 音乐学习体验包》成品，其运行时使用了下列 GitHub 开源项目，
完整许可文本已内嵌在每份 HTML 末尾的 `<script type="text/plain" id="open-source-notices">` 中。

## 直接依赖（运行时）

| 组件 | 版本 | 许可证 | GitHub 仓库 | 在成品中的用途 |
|---|---|---|---|---|
| React / React DOM | 19.2.6 | MIT | https://github.com/facebook/react | 两份页面的全部界面渲染与挂载 |
| VexFlow | 5.1.0 | MIT | https://github.com/vexflow/vexflow | 五线谱与谱例绘制（`vexflow/bravura`） |
| react-markdown | 10.1.0 | MIT | https://github.com/remarkjs/react-markdown | 课程与解析 Markdown 渲染（仅 02） |
| remark-gfm | 4.0.1 | MIT | https://github.com/remarkjs/remark-gfm | GFM 语法扩展（仅 02） |
| Lucide（lucide-react） | 1.31.0 | ISC | https://github.com/lucide-icons/lucide | 界面图标 |

构建期另使用 esbuild 0.28.0（MIT，https://github.com/evanw/esbuild），不进入成品运行时代码。
传递依赖的许可声明：01 音乐基础摸底内嵌 6 个包，02 认识三和弦内嵌 78 个包。

## 内容依据（非代码）

- Open Music Theory（第 2 版）· Triads — https://viva.pressbooks.pub/openmusictheory/chapter/triads/
- 作者：Mark Gotham; Kyle Gullings; Chelsey Hamm; Bryn Hughes; Brian Jarvis; Megan Lavengood; John Peterson
- 许可：CC BY-SA 4.0（https://creativecommons.org/licenses/by-sa/4.0/）；部分插图另有许可，本项目未复用其插图。
- GitHub：https://github.com/openmusictheory/openmusictheory.github.io（旧版站点源码仓库）
- 本项目的中文讲解、随堂小问、检测题与摸底题均为原创整理。

## 字体许可补充（谱例渲染）

VexFlow 的 JS bundle 中嵌入了 Bravura（Steinberg 2021）及 Academico 常规、粗体字形（Steinberg 2020/2022），不是独立音乐素材。通过 WOFF2 自带的 name 元数据核实 SIL OFL-1.1（与 JS 的 MIT 许可不同）。字体保持原样，独立许可全文见 [licenses/Bravura-OFL.txt](licenses/Bravura-OFL.txt)、[licenses/Academico-OFL.txt](licenses/Academico-OFL.txt)。上游字体仓库：[vexflow/vexflow-fonts](https://github.com/vexflow/vexflow-fonts)、[steinbergmedia/bravura](https://github.com/steinbergmedia/bravura)。

## 发布范围

此仓库只提供原两份离线成品、去除分析跟踪与分享参数透传的入口，以及已有的 DSH 插件包。插件代码按原包 MIT 授权，原项目页面及其原创内容未在此新增开源授权；嵌入的第三方代码与字体仍按各自许可证，引用的 OMT 内容仍按 CC BY-SA 4.0。未收录第三方曲目、音频录音或教材原始照片。
