# PixelBuilder 스킬 모음

[简体中文](README.zh-CN.md) · [English](README.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

[PixelBuilder Workshop](https://pixelbuilder.cn/#/open-source)

PixelBuilder Workshop에서 공개한 Minecraft 스킬을 모았습니다. 각 ZIP에는 원본 SKILL.md와 관련 파일, 라이선스, 저작자 표기가 들어 있습니다.

필요한 ZIP을 내려받고 폴더 구조를 유지한 채 압축을 풉니다. SKILL.md를 지원하는 도구에서 해당 폴더를 가져오거나 SKILL.md에 따라 환경을 준비하세요.

PixelBuilder의 자체 제작 패키지는 비상업적으로 사용하거나 원본 그대로 공유할 수 있습니다. 상업적 이용과 수정에는 사전 서면 허가가 필요합니다. 제3자 패키지는 원래의 MIT 라이선스를 유지합니다. 각 패키지의 LICENSE와 NOTICE를 참고하세요.

<a id="building-codex-guidance"></a>
## 건축 배치 설계와 외관 검토

Minecraft 건축을 계획하면서 공간 배치, 이동 동선, 지지 구조의 연결, 재료, 윤곽과 세부 요소를 점검합니다. PixelBuilder 전용 배치 및 검증 함수는 다른 CLI에서 사용하려면 별도로 맞춰야 합니다.

`v2026.12.03` · `LicenseRef-PixelBuilder-NC-NoModification-2.0`

[ZIP 다운로드](https://github.com/zpp520-freeman/pixelbuilder-building-design) · [파일 보기](https://github.com/zpp520-freeman/pixelbuilder-building-design) · [LICENSE](skills/building-codex-guidance/LICENSE) · [NOTICE](skills/building-codex-guidance/NOTICE)

<a id="iris-shader-authoring"></a>
## Iris 셰이더 작성 및 컴파일 검증

Minecraft Java 1.21.1의 Iris용 GLSL 셰이더 팩을 작성하거나 수정합니다. 렌더링 단계, 물, 그림자와 색 처리를 점검하며 로컬 컴파일과 게임 내 테스트 환경이 필요합니다.

`v2026.12.03` · `LicenseRef-PixelBuilder-NC-NoModification-2.0`

[ZIP 다운로드](https://github.com/zpp520-freeman/pixelbuilder-iris-shader-authoring) · [파일 보기](https://github.com/zpp520-freeman/pixelbuilder-iris-shader-authoring) · [LICENSE](skills/iris-shader-authoring/LICENSE) · [NOTICE](skills/iris-shader-authoring/NOTICE)

<a id="minecraft-modding"></a>
## Minecraft 모드 개발 및 빌드 검증

프로젝트 설정에서 Fabric, NeoForge 또는 Forge의 대상 버전을 확인하고 개발 및 빌드 검증을 진행합니다. 실제 게임과 모드 로더 버전에 맞는 문서를 참고하세요.

`v2026.11.11` · `MIT`

[ZIP 다운로드](https://pixelbuilder.cn/api/open-source/f57c73a9-ea24-49a5-bcff-0436eda61627/download) · [파일 보기](skills/minecraft-modding/) · [LICENSE](skills/minecraft-modding/LICENSE) · [NOTICE](skills/minecraft-modding/NOTICE) · [원본 출처](https://github.com/Jahrome907/minecraft-agent-skills/tree/dd57c5a97741cdc0eb5bb3a8f876581a4f09eeb0/plugins/minecraft-codex-skills/skills/minecraft-modding/)

<a id="shader-dev"></a>
## GLSL 셰이더 기법

조명, 노이즈, 볼륨 렌더링, 후처리 기법을 찾아볼 수 있습니다. ShaderToy와 WebGL 예제는 Iris의 렌더링 단계와 변수에 맞게 조정해야 합니다.

`v2026.11.11` · `MIT`

[ZIP 다운로드](https://pixelbuilder.cn/api/open-source/9bbaee29-3e26-45e9-907c-864a17707bfd/download) · [파일 보기](skills/shader-dev/) · [LICENSE](skills/shader-dev/LICENSE) · [NOTICE](skills/shader-dev/NOTICE) · [원본 출처](https://github.com/MiniMax-AI/skills/tree/60aaae52bb2af8162732751a4332f62a5fef518b/skills/shader-dev)

<a id="threejs-shaders"></a>
## Three.js GLSL 셰이더

셰이더 수식, 절차적 패턴, 재질 효과를 참고할 수 있습니다. Iris로 옮길 때는 Three.js의 인터페이스, 내장 변수와 렌더링 연결 방식을 바꿔야 합니다.

`v2026.11.11` · `MIT`

[ZIP 다운로드](https://pixelbuilder.cn/api/open-source/ed42bacb-877b-4302-baa6-969d9a628d1d/download) · [파일 보기](skills/threejs-shaders/) · [LICENSE](skills/threejs-shaders/LICENSE) · [NOTICE](skills/threejs-shaders/NOTICE) · [원본 출처](https://github.com/CloudAI-X/threejs-skills/tree/0e181866f095b5f06d005133876e926515390d95/skills/threejs-shaders)

<a id="threejs-postprocessing"></a>
## Three.js 후처리

블룸, 톤 매핑, 스크린 공간 효과를 살펴봅니다. Minecraft에서 사용하려면 해당 처리 단계를 Iris 렌더링 파이프라인에 연결하세요.

`v2026.11.11` · `MIT`

[ZIP 다운로드](https://pixelbuilder.cn/api/open-source/5f964192-0f71-43b8-9b1f-8aef331d1ec5/download) · [파일 보기](skills/threejs-postprocessing/) · [LICENSE](skills/threejs-postprocessing/LICENSE) · [NOTICE](skills/threejs-postprocessing/NOTICE) · [원본 출처](https://github.com/CloudAI-X/threejs-skills/tree/0e181866f095b5f06d005133876e926515390d95/skills/threejs-postprocessing)
