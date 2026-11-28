<div align="center">

AI 工具重度用户；缺什么，就自己造。<br>
初三学生。写代码之外，还会弹钢琴。


<sub>Local-first AI tooling — desktop agents, plugins, and the glue around them.</sub>

[tqsy.pages.dev](https://tqsy.pages.dev)

</div>

## 项目

**[Aether](https://github.com/TQSY114514/Aether)** — 本地优先的 AI 工程工作台，把模型实证评估、项目工作区上下文、受控的 agent 执行连成一条线。Arena 2.0 把同一个任务并发交给 2–4 个模型盲评，按意图（编程 / 数学 / 摘要 / 翻译 / 通用）各算一份本地 ELO 榜，胜出方的 diff 可一键落到仓库；执行侧是 Plan / Act 二元门禁加写前快照与一键回滚，取代原来的多档权限矩阵，配 Prefix-Cache-Safe 的双层工具路由。会话、记忆（SQLite WAL + FTS5，预取 <2ms）、评估数据与加密凭据全部落在本地，零外部遥测。Electron + React/TypeScript，另有 Ink 终端 TUI 与无头 CLI。

**[dsh-ui-appearance](https://github.com/TQSY114514/dsh-ui-appearance)** — DeepSeek Harness 的外观定制插件：浅色 / 深色各存一套 6 色角色调色盘，主面板、侧边栏、设置弹窗、菜单浮层、输入框、代码块六处不透明度彼此独立，毛玻璃与背景模糊分开控制；背景走三层架构（纯色画布 / 壁纸或视频媒体层 / 防眩光遮罩），支持上传、拖拽与 URL 一键加载，配色可导出 JSON 分享。纯官方扩展点实现，零核心代码改动，卸载后自动回收所有覆写 token 与图层，界面恢复默认。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-one-bice.vercel.app/api?username=TQSY114514&role=OWNER%2CORGANIZATION_MEMBER&show_icons=true&count_private=true&bg_color=0A0D2B&title_color=DCE3FF&text_color=9AA6D4&icon_color=6E7FD6&border_radius=12&ring_color=9b59b6&border_color=2A3560">
    <img src="https://github-readme-stats-one-bice.vercel.app/api?username=TQSY114514&role=OWNER%2CORGANIZATION_MEMBER&show_icons=true&count_private=true&bg_color=F7F8FA&title_color=080a44&text_color=303f64&icon_color=080a44&border_radius=12&ring_color=9b59b6" height="165" alt="TQSY's GitHub Stats" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=TQSY114514&layout=compact&langs_count=5&count_private=true&bg_color=0A0D2B&title_color=DCE3FF&text_color=9AA6D4&border_radius=12&border_color=2A3560">
    <img src="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=TQSY114514&layout=compact&langs_count=5&count_private=true&bg_color=F7F8FA&title_color=080a44&text_color=303f64&border_radius=12" height="165" alt="Most Used Languages" />
  </picture>
</p>

