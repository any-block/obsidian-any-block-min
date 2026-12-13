> **This repo is the distribution repo for the Obsidian plugin.** Development and the release
> build happen in the main repo [any-block/any-block](https://github.com/any-block/any-block); the contents here are synced
> from it. Please open issues / PRs there, and star the main repo instead of this one.
>
> Compared with the main repo, two things differ:
>
> - Code unrelated to the Obsidian version (VuePress, Markdown-it, the web App, …) is not included,
>   so Obsidian's automatic review only has to cover what actually ships with the plugin.
> - The shared core module `src/ABConverter` is not inlined as source but consumed from its published
>   npm package `@anyblock/any-block-core`. The plugin review rules expect Obsidian's own APIs (e.g.
>   `sanitizeHTMLToDom` instead of `innerHTML`); a module that also runs outside Obsidian
>   (Markdown-it, the web app) cannot use those, and as an npm dependency it keeps its own style.
>
> The released `main.js` is still built in the main repo.
>
> **本仓库是 Obsidian 版的发布仓库。** 开发与构建都在主仓库 [any-block/any-block](https://github.com/any-block/any-block)，
> 这里的内容由主仓库的工作流自动同步；issue / PR 请提到主仓库，star 也请给主仓库。
>
> 相比主仓库有两处不同：
>
> - 去除了 VuePress、Markdown-it、网页版 App 等与 Obsidian 版无关的代码，Obsidian 的自动审查
>   因此只需要覆盖插件本身。
> - 通用核心模块 `src/ABConverter` 不再以源码形式放在仓库里，改为依赖它发布的 npm 包
>   `@anyblock/any-block-core`。插件的审查规则默认使用 Obsidian 提供的 API（例如用 `sanitizeHTMLToDom`
>   代替 `innerHTML`），而这个模块还要跑在 Markdown-it、网页版等非 Obsidian 环境里、用不了
>   这些 API；作为 npm 依赖它保留自己的写法。
>
> 正式发布的 `main.js` 仍由主仓库编译。

# obsidian-any-block-min

<!--
本文件同时是 obsidian-any-block-min 仓库的首页 README 源
（见 .github/scripts/prepare-mirror.mjs 里 MIRRORS.min.readme）。

镜像仓库会在开头自动加一段「发布仓库说明」（本仓库定位 + 与主仓库的两处差异），
所以这里不要再写仓库定位、star 引导、issue 引导这类内容 —— 只写 min 版自身的东西。
-->

## Min version

- en
  - obsidian-any-block mini version. Remove some features and dependencies to reduce size and improve performance.
  - See [AnyBlock](https://github.com/any-block/any-block)'s introduction for details
  - Mainly deleted mermaid, plantuml, markmap related dependencies and try to ensure the function, in order to obtain memory and load speed improvement.
    For reference (v3.2.1), the size is 8.82MB -> 262KB, and the startup time is 424ms -> 30ms
- zh
  - AnyBlock 的迷你版。删除一些特性和依赖项以减小尺寸并提高性能
  - 详请见 [AnyBlock](https://github.com/any-block/any-block) 的介绍
  - 主要删除了mermaid、plantuml、markmap相关依赖并尽量保证功能，以获得内存和加载速度的提升。
    提升幅度参考 (v3.2.1): 尺寸 8.82MB -> 262KB, 启动时间 424ms -> 30ms / 159ms -> 5ms (视设备性能而定)

## How to use mermaid/plantuml/markmap in min version

虽然min版不再内置mermaid/plantuml/markmap包，但这仅意味着编辑体验有所下降，对应功能并不一定就完全用不了。

- 例如你可以安装 mindmap-nextgen 插件并配合使用：[精彩用例#mindmap-nextgen](https://lincdocs.github.io/AnyBlock/docs/zh/05.%20%E7%B2%BE%E5%BD%A9%E7%94%A8%E4%BE%8B.html#mindmap-nexgen)
- 例如你依然可以使用mermaid，只是对应的库由插件内置改为ob内置的版本。但这会有一些编辑上的不流程的影响 (误刷新问题)，但整体其实也不算太影响
- 例如你可以配合 mehrmaid 插件，来代替 mermaid，也行。参考: [精彩用例.html#mehrmaid](https://lincdocs.github.io/AnyBlock/docs/zh/05.%20%E7%B2%BE%E5%BD%A9%E7%94%A8%E4%BE%8B.html#mehrmaid)

(这部分的文档后续会补充更多)
