[![Introduce PBR Rendering Engine](https://img.youtube.com/vi/Z_eRRDn8PtA/maxresdefault.jpg)](https://www.youtube.com/watch?v=Z_eRRDn8PtA)
[사진을 클릭하면 유튜브 동영상으로 이동합니다.]

# PBR Rendering Engine

안녕하세요? 이 문서는 제가 취미로 개발한 OpenGL 기반 PBR 렌더링 엔진을 소개하는 문서입니다.

이 프로젝트는 주로 Learn OpenGL, Scratch Pixel 등의 페이지에서 이론을 참고하여 진행되었습니다.

이 엔진은 그래픽 요소의 표현과 렌더링에 중점을 두고 있으며, 씬 관리나 게임 물리와 같은 부가적인 기능은 포함하지 않습니다.

또한, 이 페이지에서는 PBR 이론이나 수학적 배경 설명보다는 엔진에서 사용된 기능들을 소개하는 데 중점을 두었습니다.

## 엔진 주요 기능

**Spherical Harmonics Based Irradiance Map 생성** : Spherical Harmonics을 응용하여 Irradiance Map을 생성하는 기능입니다. 이 기법은 [GPU Gems에서 소개되었고](https://developer.nvidia.com/gpugems/gpugems2/part-ii-shading-lighting-and-shadows/chapter-10-real-time-computation-dynamic) Robin Green의 [논문](https://3dvar.com/Green2003Spherical.pdf)을 참고하여 구현하였습니다.

**물리 기반 렌더링** : [언리얼 엔진에서 소개된 방식](https://cdn2.unrealengine.com/Resources/files/2013SiggraphPresentationsNotes-26915738.pdf)을 이용하여 구현되었습니다. BRDF 함수로 Cook-Torrance 모델을 사용하였고 GI는 IBL 기법을 사용하였습니다.

**Bloom** : Bloom Disaster를 피하기 위해 업스케일과 다운스케일을 사용한 Physically Based Bloom을 사용하였습니다.

**그림자** : 더 사실적인 그림자 묘사를 위해 PCF(Percentage-Closer Filtering)와 CSM(Cascaded Shadow Maps)을 적용하였습니다.

**작은 환경 효과** : Screen Space God Rays, Lens Flare Effect를 추가하였습니다.

**그 외 사소한 것들** : 그외에 SSAO, HDR, ACES Tone Mapping,Deferred Rendering등 여러 기술을 혼합하여 엔진을 구성하였습니다. 하지만 이 부분은 작은 기능들이기 때문에 상세히 소개하지는 않겠습니다.


***

## Spherical Harmonics

![Spherical_Harmonics](https://github.com/user-attachments/assets/da6492e1-3c0d-4bea-91a4-15de2a997355)

Spherical Harmonics는 조명 환경을 좀 더 효율적으로 표현하기 위한 수학적 기법입니다. 
SH(Spherical Harmonics)에 대해서 간단하게 설명하면 SH는 구면 좌표계에서 특정 기저를 만들어 내고 그 기저를 바탕으로 계수를 생성할 수 있습니다.
렌더링시 생성된 SH 계수와 기저를 활용해 실제 조명과 유사한 효과를 근사하여 구현할 수 있었습니다.

이 프로젝트에선 Compute Shader를 사용해 SH 계수를 생성하고 이를 활용해 간접조명을 표현하였습니다.

Spherical Harmonics에 대한 자세한 내용은 제가 운영하는 [블로그](https://blog.naver.com/lacomaco122/223542335924)를 참고해주세요. 

### 성과


| ![좌](https://github.com/user-attachments/assets/4eb198e5-b747-4d2d-99be-3f30ef7462ce) | ![우](https://github.com/user-attachments/assets/618f4648-0b08-4a20-96dd-80fc1f3d417a) |
|:--------------------------:|:--------------------------:|
| Spherical Harmonics 적용 | 미적용 |

왼쪽은 SH 계수를 사용해서 렌더링한 화면, 오른쪽은 큐브맵을 활용하여 렌더링한 화면입니다.

육안으로 다름을 구분하길 어려울 정도로 비슷한 결과를 볼 수 있습니다.

기존 큐브맵을 사용하는 씬은 256 * 256 * 6 면의 이미지를 사용하고 만약 픽셀이 32비트라면

1,572,864byte (1.5MB)의 용량을 큐브맵으로써 차지하게 됩니다.

하지만 SH 계수를 사용하게 되면 단 3layer로 9 * 3 * 4(byte) = 108 byte만으로 씬의 조명을 표현할 수 있게 됩니다.

이를 압축 비율로 계산하면 1,572,864 / 108 = 14,563으로, 약 14,560배의 메모리 절약이 가능합니다.


## 물리 기반 렌더링

물리 기반 렌더링을 구성하는덴 크게 DFG 항이 필요합니다. DFG항은 PBR에서 중요한 역할을 맡고 있고 세부적인 요소는 아래와 같습니다.

**1. D(Normal Distribution)** : 마이크로패싯의 표먼 거칠기를 나타냅니다. 텍스처의 roughness값을 사용하여 물체의 거칠기를 표현하는 항입니다. 이 프로젝트에선 NDF GGX를 사용하였습니다. [코드](https://github.com/lacomaco/Rendering-Engine/blob/8b358c4c00b0062f8ff34f2eaeecd534f014c5ca/GameEngine/shader/pbr.glsl#L58)


**2. F(Fresnel)** : 입사 각도에 따라 반사되는 빛의 양을 나타냅니다. 빛의 입사각도가 커질수록 반사율이 증가합니다. 물표면을 바라볼때 수직에 있는 물은 투시가 잘 되지만 수평선에 있는 물에선 하늘이 반사되어 비치는것과 같은 원리입니다. [코드](https://github.com/lacomaco/Rendering-Engine/blob/8b358c4c00b0062f8ff34f2eaeecd534f014c5ca/GameEngine/shader/pbr.glsl#L24)

**3. G(Geometry)** : 표면 미세 구조에서 빛이 차폐되는 정도를 나타냅니다. [코드](https://github.com/lacomaco/Rendering-Engine/blob/8b358c4c00b0062f8ff34f2eaeecd534f014c5ca/GameEngine/shader/pbr.glsl#L71C7-L71C17)

![340966073-7cf39f0e-e491-47bc-8833-2ff3bbdc0941](https://github.com/user-attachments/assets/bf21125c-4dc1-47a6-a611-dacd98bc0fa7)

이런 DGF항을 사용하는 Cook Torrance 모델을 BRDF로 Direct Lighting을 구사하였습니다.

GI에는 IBL을 사용하였습니다. 언리얼엔진 논문에서 소개한 방식으로 Irradiance Diffuse IBL Map과 Specular IBL Map을 사전에 CubeMap에 생성하여 렌더링시 샘플링하여 광원으로 사용하도록 구현하였습니다.

| ![Diffuse Map](https://github.com/user-attachments/assets/11492b3b-28b4-44bb-9a3a-6a9784561f55) | ![Specular Map](https://github.com/user-attachments/assets/1ec56a6c-1693-46cd-a53f-d5eb465c31c8) |
|:--------------------------:|:--------------------------:|
| Diffuse Map                | Specular Map               |

### 성과

| ![좌](https://github.com/user-attachments/assets/2412764d-56fb-4c24-913a-6249094d1c7a) | ![우](https://github.com/user-attachments/assets/62beb9e0-5c48-4a59-966a-cbfae954f1dd) |
|:--------------------------:|:--------------------------:|
| Phong + IBL | PBR + IBL |

왼쪽은 과거에 Phong 라이팅과 IBL을 섞어서 만든 엔진이고, 오른쪽은 PBR + IBL을 사용한 모델입니다.

오른쪽이 더 화사한 느낌을 주고 있음을 확인할 수 있습니다.

Phong 라이트 모델은 간편하고 계산이 빠르지만, 현실적인 재질 표현에는 명확한 한계가 있습니다. 

PBR을 도입하면서 더 사실적인 고품질 그래픽 이미지를 생성할 수 있었고, 라이팅에 대해 심층적으로 이해할 수 있는 계기가 되었습니다.

## 그림자 구현 및 개선

그림자는 제가 가장 열정적으로 구현한 요소 중 하나입니다. 그림자는 물체의 위치와 깊이를 파악하게 해주는 화면에서 중요한 요소이면서 동시에 구현하기 까다로운 부분이 다소 있습니다. 이 과정에서 저는 PCF와 CSM을 적용하여 여러 개선을 진행하였습니다.

그림자는 Shadow Map에 z값을 기록합니다. 이후, 이 Shadow Map은 렌더링 시 물체가 그림자에 있는지 아닌지를 분간하는 데 사용됩니다.

만약 광원이 Orthogonal Projection을 사용하는 Directional Light라면 그림자 해상도 문제에 직면하게 됩니다.

![1](https://github.com/user-attachments/assets/b6150282-10df-4886-9672-75f73d3b5d09)

Orthogonal Projection 특성상 카메라에 보이는 영역 이외의 영역도 뎁스를 Shadow Map에 기록하게 되고 이는 필연적으로 Shadow Map 해상도 이슈에 직면하게 됩니다.

충분히 해상도가 확보되지 않으면 아래와 같이 그림자가 직각직각으로 나타나는 현상이 보이게 됩니다.

![2](https://github.com/user-attachments/assets/5b6d2372-8a46-4527-a8a2-02bd3d16f8dc)

이를 해결하고자 CSM을 적용하였습니다.

CSM은 Cascade Shadow Mapping의 약자로 여러개의 뎁스맵을 사용하여 그림자를 정밀하게 표현하는 기술입니다.

View Frustum에서 거리별 섹션을 나누어 별도의 뎁스맵을 만듭니다. 가까운 거리는 더 높은 해상도를 가지고 먼 거리의 그림자는 낮은 해상도를 가지게 됩니다.

![1](https://github.com/user-attachments/assets/642f2c1a-2ccd-4332-8e82-7a04edbefd15)

저의 렌더링 엔진에선 그림자가 아래와 같이 기록됩니다.

| ![1](https://github.com/user-attachments/assets/6478c1c8-d716-4929-8e0f-d272a0d160d3) | ![2](https://github.com/user-attachments/assets/4fe56370-5b25-46f2-9b95-5092f9bb2316) | ![3](https://github.com/user-attachments/assets/7f8908c4-9beb-401f-ad34-21cf455b7c16) |
|:--------------------------:|:--------------------------:|:--------------------------:|

한번에 여러개의 쉐도우맵을 만들어낼시 프레임드랍이 발생하는걸 피하기 위해 인스턴싱을 활용하여 그려내고 이를 Texture2DArray에 담아 쉐이더에서 사용할 수 있도록 구조를 개선하는 작업도 병행하였습니다.

![스크린샷 2024-07-28 005927](https://github.com/user-attachments/assets/729c3746-1cf0-4627-b0a8-e30f69e7d5f0)

CSM의 도입으로 좀 더 선명한 그림자를 얻을 수 있게 되었습니다.

하지만 CSM을 도입한다 하더라도 근본적인 그림자 해상도 이슈에선 벗어날 수 없습니다. 예를 들어서 커튼 사이로 빛이 세어나오는 장면을 보겠습니다.

![before2](https://github.com/user-attachments/assets/ba3b72db-6844-4345-92a5-350f1b6ad784)

이 빛이 세어나오는데 사용된 쉐도우 맵은 다음과 같습니다.

![스크린샷 2024-07-28 010143](https://github.com/user-attachments/assets/fba9ccdd-b0e8-4770-aa32-37e7de72dc7a)

여전히 작은 해상도로 인하여 직각직각의 그림자를 얻게 되었는데 이 부분은 해상도를 늘리기보다는 샘플링 방식을 변경하여 해결했습니다. [코드](https://github.com/lacomaco/Rendering-Engine/commit/8b358c4c00b0062f8ff34f2eaeecd534f014c5ca)

PCF에서 주변 그림자를 샘플링할때 4개의 depth값을 보간하여 채우는 방식을 사용하였습니다.


![before3](https://github.com/user-attachments/assets/65e3edf2-db69-4dba-9306-85386bcf61ef)

bilinear sampling을 도입하자 그래도 직각보단 더 나은 그림자를 얻을 수 있게 되었습니다.


## Bloom

화면에서 빛이 퍼지는 느낌을 더욱 잘 표현하기 위해 Bloom 이펙트를 도입하였습니다.

처음에는 널리 알려진 Bloom 알고리즘을 적용하였으나, 어두운 부분도 Bloom이 퍼져 그림자의 경계선이 흐려지는 Bloom Disaster를 경험하였습니다. 이를 해결하고자 Physically Based Bloom을 적용하였습니다.

![Bloom Disaster](https://github.com/user-attachments/assets/7fc8b3c3-d60d-4a17-9c2c-4625c16ffef2)

(Bloom Disaster 예시)

이 기술은 Call of Duty 팀이 제안하였고, Learn OpenGL에서 소개한 방식을 참고하여 구현하였습니다.

기존 Bloom은 2개의 버퍼로 밝은 영역의 색을 축출해 뭉개는 방식이라면 Physcailly Based Bloom은 UpSample, Down Sample 알고리즘을 통해 밝은영역을 축출한다는 점이 다릅니다.

![bloom-diagram](https://github.com/user-attachments/assets/a58fac11-9c90-4ef0-a4c5-8db86dcd9b73)

좀 더 직관적인 설명을 위하여 Render Doc에서 캡처한 이미지도 추가하겠습니다.

| ![1](https://github.com/user-attachments/assets/a8f824fa-7099-4faa-a688-df9efb606239) | ![2](https://github.com/user-attachments/assets/8d538ffd-9ada-4f2a-93dd-12070522f8d5) | ![3](https://github.com/user-attachments/assets/3d030ac1-ff80-4808-b114-fdb0dff59c91) | ![4](https://github.com/user-attachments/assets/cd76ff63-c297-4654-94b8-a65b17b55ec7) | ![5](https://github.com/user-attachments/assets/84549a44-8eee-4193-9d06-80ae3ca775aa) |
|:--------------------------:|:--------------------------:|:--------------------------:|:--------------------------:|:--------------------------:|

이렇게 생성된 Bloom 이펙트는 최종화면과 결합되어 Bloom 효과를 주게 됩니다.
| 
![1](https://github.com/user-attachments/assets/b6e8d65f-e02c-4d37-8e0b-bcf9d01d1c2d) | ![2](https://github.com/user-attachments/assets/9b84e1ea-345d-4111-8791-81488090d638) |
|:--------------------------:|:--------------------------:|

(좌 : Bloom 없음, 우 : Bloom 있음)


## 작은 환경 효과

화면을 렌더링 하는 것 외에도 태양의 빛이 퍼지는 God Rays 효과, 렌즈 플레어 효과들을 추가하여 재미요소를 더 했습니다.

[God Rays](https://developer.nvidia.com/gpugems/gpugems3/part-ii-light-and-shadows/chapter-13-volumetric-light-scattering-post-process)는 Nvidia의 GPU Gems를 참고하였습니다.

God Rays 수식에 대한 설명은 생략하겠습니다.

Gpu Gems에서 소개된 Screen Space God Rays 쉐이더를 사용하여 태양은 별도의 렌더 버퍼에서 씬과 독립적으로 렌더링 하도록 하였습니다.

![1](https://github.com/user-attachments/assets/34bbe019-273e-445c-b909-c7507d4a9b22)

이렇게 빛이 강렬하게 퍼지는 씬을 최종 화면에 결합하면 아래와 같은 결과가 나옵니다.

![2](https://github.com/user-attachments/assets/e10d93ef-1490-4bb7-95c8-2d00271284f1)

이러한 화면에 작은 환경효과들을 적용하여 더욱 생동감 있는 씬을 렌더링 할 수 있었습니다.


***

이상 글을 마무리 합니다. 긴 글 읽어주셔서 감사합니다.

만약 피드백이 필요하다면 아래 블로그에 댓글을 남겨주세요.

 https://blog.naver.com/lacomaco122 

감사합니다.