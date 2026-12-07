# PixelBuilder スキル集

[简体中文](README.zh-CN.md) · [English](README.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

[PixelBuilder Workshop](https://pixelbuilder.cn/#/open-source)

PixelBuilder Workshop が公開している Minecraft 向けスキルをまとめています。各 ZIP にはオリジナルの SKILL.md、関連ファイル、ライセンス、著作者表記が含まれます。

必要な ZIP をダウンロードし、フォルダー構成を保ったまま展開してください。SKILL.md 対応ツールにフォルダーを取り込むか、SKILL.md を読んで実行環境を用意してください。

PixelBuilder のオリジナルパッケージは、非商用での利用と未改変版の共有が可能です。商用利用や改変には事前の書面による許可が必要です。第三者パッケージには元の MIT ライセンスが適用されます。各パッケージの LICENSE と NOTICE をご確認ください。

<a id="building-codex-guidance"></a>
## 建築の全体設計と外観レビュー

Minecraft の建築を計画し、空間構成、動線、支持部のつながり、素材、輪郭、細部を確認します。PixelBuilder 専用の施工・検査関数は、別の CLI で使う際に調整が必要です。

`v2026.12.03` · `LicenseRef-PixelBuilder-NC-NoModification-2.0`

[ZIP をダウンロード](https://github.com/zpp520-freeman/pixelbuilder-building-design) · [ファイルを見る](https://github.com/zpp520-freeman/pixelbuilder-building-design) · [LICENSE](skills/building-codex-guidance/LICENSE) · [NOTICE](skills/building-codex-guidance/NOTICE)

<a id="iris-shader-authoring"></a>
## Iris シェーダーの開発とコンパイル確認

Minecraft Java 1.21.1 の Iris 向けに GLSL シェーダーパックを作成・修正し、描画工程、水面、影、色処理を確認します。ローカルでのコンパイルとゲーム内テストが必要です。

`v2026.12.03` · `LicenseRef-PixelBuilder-NC-NoModification-2.0`

[ZIP をダウンロード](https://github.com/zpp520-freeman/pixelbuilder-iris-shader-authoring) · [ファイルを見る](https://github.com/zpp520-freeman/pixelbuilder-iris-shader-authoring) · [LICENSE](skills/iris-shader-authoring/LICENSE) · [NOTICE](skills/iris-shader-authoring/NOTICE)

<a id="minecraft-modding"></a>
## Minecraft Mod の開発とビルド確認

プロジェクト設定から Fabric、NeoForge、Forge の対象バージョンを確認し、該当する開発手順とビルド検証を行います。実際に使用するゲームとローダーの資料を参照してください。

`v2026.11.11` · `MIT`

[ZIP をダウンロード](https://pixelbuilder.cn/api/open-source/f57c73a9-ea24-49a5-bcff-0436eda61627/download) · [ファイルを見る](skills/minecraft-modding/) · [LICENSE](skills/minecraft-modding/LICENSE) · [NOTICE](skills/minecraft-modding/NOTICE) · [配布元](https://github.com/Jahrome907/minecraft-agent-skills/tree/dd57c5a97741cdc0eb5bb3a8f876581a4f09eeb0/plugins/minecraft-codex-skills/skills/minecraft-modding/)

<a id="shader-dev"></a>
## GLSL シェーダー技法集

照明、ノイズ、ボリュームレンダリング、ポストプロセスなどの技法を調べられます。ShaderToy や WebGL の例は Iris の描画工程と変数に合わせて調整してください。

`v2026.11.11` · `MIT`

[ZIP をダウンロード](https://pixelbuilder.cn/api/open-source/9bbaee29-3e26-45e9-907c-864a17707bfd/download) · [ファイルを見る](skills/shader-dev/) · [LICENSE](skills/shader-dev/LICENSE) · [NOTICE](skills/shader-dev/NOTICE) · [配布元](https://github.com/MiniMax-AI/skills/tree/60aaae52bb2af8162732751a4332f62a5fef518b/skills/shader-dev)

<a id="threejs-shaders"></a>
## Three.js の GLSL シェーダー

シェーダーの数式、手続き的な模様、マテリアル効果の資料です。Iris へ移植する際は Three.js のインターフェース、組み込み変数、描画への接続を置き換えてください。

`v2026.11.11` · `MIT`

[ZIP をダウンロード](https://pixelbuilder.cn/api/open-source/ed42bacb-877b-4302-baa6-969d9a628d1d/download) · [ファイルを見る](skills/threejs-shaders/) · [LICENSE](skills/threejs-shaders/LICENSE) · [NOTICE](skills/threejs-shaders/NOTICE) · [配布元](https://github.com/CloudAI-X/threejs-skills/tree/0e181866f095b5f06d005133876e926515390d95/skills/threejs-shaders)

<a id="threejs-postprocessing"></a>
## Three.js のポストプロセス

ブルーム、トーンマッピング、スクリーンスペース効果を扱います。Minecraft で利用する場合は該当する処理を Iris の描画パイプラインに組み込みます。

`v2026.11.11` · `MIT`

[ZIP をダウンロード](https://pixelbuilder.cn/api/open-source/5f964192-0f71-43b8-9b1f-8aef331d1ec5/download) · [ファイルを見る](skills/threejs-postprocessing/) · [LICENSE](skills/threejs-postprocessing/LICENSE) · [NOTICE](skills/threejs-postprocessing/NOTICE) · [配布元](https://github.com/CloudAI-X/threejs-skills/tree/0e181866f095b5f06d005133876e926515390d95/skills/threejs-postprocessing)
