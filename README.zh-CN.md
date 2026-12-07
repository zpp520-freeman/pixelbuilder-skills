# PixelBuilder 技能库

[简体中文](README.zh-CN.md) · [English](README.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

[PixelBuilder Workshop](https://pixelbuilder.cn/#/open-source)

这里收录像素景构开源工坊公开发布的 Minecraft 技能。每个下载包含原版 SKILL.md、已有配套文件、许可证与署名。

在下方下载对应 ZIP，解压并保留原目录结构。在支持 SKILL.md 的工具里导入该目录，或先阅读 SKILL.md 并按要求配好环境。

像素景构原创包仅许可非商业使用和分享未经修改的原版。商用或修改须事先获得书面许可。第三方包沿用 MIT 许可，具体以各包的 LICENSE 和 NOTICE 为准。

<a id="building-codex-guidance"></a>
## 建筑 · 整图构造与审美验收

适合规划和审核 Minecraft 建筑。检查空间布局、动线、支撑连接、材料搭配、轮廓和细节。网站专用的施工和检查函数在其他 CLI 中需要适配。

`v2026.12.03` · `LicenseRef-PixelBuilder-NC-NoModification-2.0`

[下载 ZIP](https://github.com/zpp520-freeman/pixelbuilder-building-design) · [打开技能目录](https://github.com/zpp520-freeman/pixelbuilder-building-design) · [LICENSE](skills/building-codex-guidance/LICENSE) · [NOTICE](skills/building-codex-guidance/NOTICE)

<a id="iris-shader-authoring"></a>
## Iris 光影 · 编写与编译验收

编写和修复 Minecraft Java 1.21.1 Iris 的 GLSL 光影包。检查渲染阶段、水、阴影及色彩处理。需要本地编译与游戏测试环境。

`v2026.12.03` · `LicenseRef-PixelBuilder-NC-NoModification-2.0`

[下载 ZIP](https://github.com/zpp520-freeman/pixelbuilder-iris-shader-authoring) · [打开技能目录](https://github.com/zpp520-freeman/pixelbuilder-iris-shader-authoring) · [LICENSE](skills/iris-shader-authoring/LICENSE) · [NOTICE](skills/iris-shader-authoring/NOTICE)

<a id="minecraft-modding"></a>
## Minecraft 模组 · 开发与构建规范

从项目配置判断 Fabric、NeoForge 或 Forge 的目标版本，按对应接口开发并运行构建检查。以当前加载器与游戏版本的文档为准。

`v2026.11.11` · `MIT`

[下载 ZIP](https://pixelbuilder.cn/api/open-source/f57c73a9-ea24-49a5-bcff-0436eda61627/download) · [打开技能目录](skills/minecraft-modding/) · [LICENSE](skills/minecraft-modding/LICENSE) · [NOTICE](skills/minecraft-modding/NOTICE) · [上游来源](https://github.com/Jahrome907/minecraft-agent-skills/tree/dd57c5a97741cdc0eb5bb3a8f876581a4f09eeb0/plugins/minecraft-codex-skills/skills/minecraft-modding/)

<a id="shader-dev"></a>
## GLSL · 光影技法库

按专题查阅光照、噪声、体积渲染和后期处理等算法。ShaderToy 与 WebGL 示例须适配 Iris 的渲染阶段和变量。

`v2026.11.11` · `MIT`

[下载 ZIP](https://pixelbuilder.cn/api/open-source/9bbaee29-3e26-45e9-907c-864a17707bfd/download) · [打开技能目录](skills/shader-dev/) · [LICENSE](skills/shader-dev/LICENSE) · [NOTICE](skills/shader-dev/NOTICE) · [上游来源](https://github.com/MiniMax-AI/skills/tree/60aaae52bb2af8162732751a4332f62a5fef518b/skills/shader-dev)

<a id="threejs-shaders"></a>
## Three.js · GLSL 着色器

用于着色器公式、图案与材质效果研究。移植到 Iris 时需要替换 Three.js 的接口、内置变量和渲染接入代码。

`v2026.11.11` · `MIT`

[下载 ZIP](https://pixelbuilder.cn/api/open-source/ed42bacb-877b-4302-baa6-969d9a628d1d/download) · [打开技能目录](skills/threejs-shaders/) · [LICENSE](skills/threejs-shaders/LICENSE) · [NOTICE](skills/threejs-shaders/NOTICE) · [上游来源](https://github.com/CloudAI-X/threejs-skills/tree/0e181866f095b5f06d005133876e926515390d95/skills/threejs-shaders)

<a id="threejs-postprocessing"></a>
## Three.js · 后期处理

用于研究泛光、色调映射和屏幕空间效果。应用到 Minecraft 光影前，需要把处理步骤接入 Iris 渲染管线。

`v2026.11.11` · `MIT`

[下载 ZIP](https://pixelbuilder.cn/api/open-source/5f964192-0f71-43b8-9b1f-8aef331d1ec5/download) · [打开技能目录](skills/threejs-postprocessing/) · [LICENSE](skills/threejs-postprocessing/LICENSE) · [NOTICE](skills/threejs-postprocessing/NOTICE) · [上游来源](https://github.com/CloudAI-X/threejs-skills/tree/0e181866f095b5f06d005133876e926515390d95/skills/threejs-postprocessing)
