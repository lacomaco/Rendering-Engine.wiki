[![Introduce PBR Rendering Engine](https://img.youtube.com/vi/Z_eRRDn8PtA/maxresdefault.jpg)](https://www.youtube.com/watch?v=Z_eRRDn8PtA)
[사진을 클릭하면 유튜브 동영상으로 이동합니다.]

# PBR Rendering Engine

안녕하세요? 이 문서는 제가 취미로 개발한 OpenGL 기반 PBR 렌더링 엔진을 소개하는 문서입니다.

이 프로젝트는 주로 Learn OpenGL, Scratch Pixel 등의 페이지에서 이론을 참고하여 진행되었습니다.

이 엔진은 그래픽 요소의 표현과 렌더링에 중점을 두고 있으며, 씬 관리나 게임 물리와 같은 부가적인 기능은 포함하지 않습니다.

또한, 이 페이지에서는 PBR 이론이나 수학적 배경 설명보다는 엔진에서 사용된 기능들을 소개하는 데 중점을 두었습니다.

## 엔진 주요 기능

**물리 기반 렌더링** : [언리얼 엔진에서 소개된 방식](https://cdn2.unrealengine.com/Resources/files/2013SiggraphPresentationsNotes-26915738.pdf)을 이용하여 구현되었습니다. BRDF 함수로 Cook-Torrance 모델을 사용하엿고 GI는 IBL 기법을 사용하였습니다.

** Bloom ** : Bloom Disaster를 피하기 위해 업스케일과 다운스케일을 사용한 Physically Based Bloom을 사용하였습니다.

** 그림자 ** : 더 사실적인 그림자 묘사를 위해 PCF(Percentage-Closer Filtering)와 CSM(Cascaded Shadow Maps)을 적용하였습니다.

** 작은 환경 효과 ** : Screen Space God Rays, Lens Flare Effect를 추가하였습니다.

** 그 외 사소한 것들 ** : 그외에 SSAO, HDR, ACES Tone Mapping등 여러 기술을 혼합하여 엔진을 구성하였습니다. 하지만 이 부분은 작은 기능들이기 때문에 상세히 소개하지는 않겠습니다.

