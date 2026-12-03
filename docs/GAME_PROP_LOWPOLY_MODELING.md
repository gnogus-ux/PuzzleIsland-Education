# 로우폴리 게임 소품 모델링 · Blender → Roblox · 3개 영상 학습 매뉴얼

2026-12-03, Claude. 작은 게임 소품(도구·통·식물)을 적은 삼각형으로 만들고, 색은 한 장짜리 그라데이션 아틀라스로 칠하고, 매끈함·각을 노멀로 다루고, Roblox MeshPart로 들여오는 과정을 정리했다. [학습 범위 기록](../reports/ExternalLearning/20261203_GAME_PROP_LOWPOLY_MODELING_STUDY.json).

**학습 방법과 한계**: Aside 브라우저 에이전트가 세 영상의 YouTube 자동 영어 자막을 처음부터 끝까지 읽었다. 말하지 않은 값은 정지 화면에서 일부 읽었다. Claude가 영상을 직접 재생하지 않았다. 강좌를 따라 만든 실기 시험도 하지 않았다. 유료 애드온(MESHmachine, Machine Tools) 기능은 옮기지 않았다. 원본 자막·화면은 싣지 않고 자체 말로 요약했다.

| # | 영상 | 채널 | 길이·게시 | 버전 | 읽은 범위 |
|---|---|---|---|---|---|
| A | [Blender Game Assets Tutorial (low-poly props)](https://www.youtube.com/watch?v=424SR79NN-g) | Polygon Runway | 26:47 · 2025-07-23 | Blender 4.5.0 | 자막 전체 + 정지 화면 |
| B | [#2/2 Optimise your builds with blender (Unions into meshes)](https://www.youtube.com/watch?v=bcUWUVTZzTA) | Kaiwala | 1:15:58 · 2025-06-27 | Blender 3.3(말로만) | 자막 전체 + 정지 화면 |
| C | [Low Poly Modeling & Shading Tricks](https://www.youtube.com/watch?v=8neKCSNG3HA) | PzThree | 46:02 · 2024-12-17 | Blender 3.6.18 | 자막 전체 + 정지 화면 |

## 1. 소품 형태 만들기 (A)

- **곡괭이**
  - 자루: 꼭짓점 8개 원 → E(돌출)·S(크기)·Ctrl+우클릭(커서 쪽 돌출)로 뽑는다. 끝은 F로 막고 Ctrl+B로 살짝 깎는다. 머리에 가려지는 윗면은 열어 둔다.
  - 머리: 평면을 R Y 90 → Ctrl+우클릭으로 점을 뽑아 활 모양 → 끝점은 M > At Center로 한 점 → 두께를 돌출.
  - Ctrl+J로 합치고, 크기를 바꾼 뒤 Ctrl+A로 크기를 적용한다.
- **통**
  - 꼭짓점 12개 원을 위로 돌출하고 윗면을 막는다. 보이지 않는 밑면은 열어 둔다.
  - 루프 컷 2개(Ctrl+R)를 넣고 S Shift+Z로 배를 부풀린다.
  - 테 자리를 Ctrl+B(분할 1)로 깎고, 세로 루프를 하나 건너 안쪽으로 줄여 판자 느낌을 낸다.
  - 윗면은 I(인셋) → LoopTools Circle → M으로 점을 둘씩 합쳐 밀도를 반으로 줄인다.
  - 쇠테는 따로 만든 원을 Alt+E "법선 따라 돌출" → 안쪽 면 삭제 → Shift+D로 복사해 Z로 옮긴다.
- **선인장**
  - 꼭짓점 8개 원으로 프로필을 만든다. 길고 뾰족한 면은 J로 점을 이어 피한다.
  - 혹은 분할 1의 아이코스피어. 스냅을 Face Project + Align Rotation to Target로 두고, Ctrl을 누른 채 표면에 붙인 뒤 G Z Z로 파묻는다.
  - Alt+D(연결 복사)로 같은 모양을 공유한다.
- **음영**: Shade Smooth → Select Sharp Edges(화면상 통 45°, 선인장 팔 55°) → Ctrl+E Mark Sharp.

## 2. 한 장 그라데이션 아틀라스로 칠하기 (A)

1. 모든 소품이 재질 하나를 같이 쓴다. Gradient Texture → Color Ramp(Constant, 정지점을 고르게: 회색 쇠·갈색 나무·초록·빨강 4칸)를 만든다. 그 위에 두 번째 그라데이션을 Mix Color **Overlay**로 겹친다(UV 좌표, Mapping −90°).
2. 새 이미지에 Cycles GPU로 굽는다. Bake Type **Diffuse**, Direct·Indirect 끄고 Color만, Clear Image 켬. Alt+S로 저장.
3. UV: L로 덩어리 선택 → U > Project from View → 섬을 원하는 색 띠 위로 옮기고 줄인다. Y로 길게 늘이면 그라데이션이 살아난다.
4. Ctrl+J로 전부 합친다(화면상 삼각형 1,482개). 다시 구운 뒤 재질을 저장한 이미지로 바꾼다.
5. FBX 내보내기(선택만)
   - 화면상 설정: Scale 1.00, Apply Scalings All Local, Forward −Z, Up Y, Apply Unit, Use Space Transform.
   - Alt+G로 위치를 0으로 먼저 돌린다.
   - 그림을 FBX에 넣는(embed) 것은 시연용이다. 실제 엔진에는 Path Mode Auto로 내보내고 PNG를 따로 들인다.

## 3. 삼각형 수와 매끈함 (C)

- 원통 변 수는 2로 나뉘는 수(6/12/24/48, 8/16/32/64)를 쓴다. 홀수는 피한다. 원통끼리 이을 때 변 수가 맞아야 깔끔하다(Screw 모디파이어로 32 → 16변 재구성).
- 모바일은 3변 "원통"도 Auto Smooth 180 + 뚜껑 Mark Sharp로 둥글게 보일 수 있다.
- 사각형·n각형은 결국 삼각형으로 바뀐다.
  - Triangulate 모디파이어(Shortest Diagonal, Beauty, Keep Normals)로 최종 모양을 미리 본다.
  - 가늘고 긴 삼각형은 피한다. Ctrl+F > Flip Quad Tessellation으로 나뉘는 방향을 바꾼다.
- 윤곽에 기여하지 않는 선은 녹인다(Ctrl+X). 경계 루프는 Mark Sharp.
- **중간폴리 각진 물체**
  - 모서리를 깎고 Weighted Normal(Face Area, Weight 50, Threshold 0.01, Keep Sharp)을 쓴다.
  - 평평한 큰 면은 Alt+N > Set Face Strength Strong.
- **Data Transfer**
  - 숨긴 완벽한 32변 원통에서 Custom Normals를 옮겨 적은 변으로도 둥글게 보이게 한다(Projected Face Interpolated, Replace, 1.0, 정점 그룹 한정).
  - 삼각형 한도를 맞춰야 할 때만 쓴다. 날카로운 모서리 옆에서 까다롭다.
- **LOD를 생각한 토폴로지**
  - 가운데 선이 있으면 선을 하나 건너 녹여 낮은 판을 만들 수 있다(화면상 438 → 218 → 188).
  - 이 영상은 LOD를 내보내지 않는다.
- 4.1 이상에서는 "Auto Smooth 180"이 Shade Auto Smooth / Smooth by Angle로 바뀌었다.

## 4. Blender → Roblox MeshPart (B)

- **가져오기·내보내기**
  - Studio에서 우클릭 > Export Selection(OBJ).
  - OBJ로 들어온 메시는 점이 갈라져 있으니 M > Merge by Distance("At Center" 아님).
  - Statistics 오버레이를 켜고 Q 즐겨찾기에 넣는다.
- **원점**: Edit에서 A → N 패널 Median을 0,0,0으로. 또는 Studio에서 파트를 0,0,0에 두고 내보낸다.
- **흔한 고침**
  - 뒤집힌 면: Face Orientation(파랑 앞, 빨강 뒤) → Alt+N 뒤집기.
  - 각진 곡면: Shade Smooth.
  - 너무 매끈함: Edge Split(작성자는 약 50°).
- **숨은 면**: 지워도 되지만, 뒷면은 어차피 그리지 않으니 남겨 두면 한 메시를 여러 곳(다리 등)에 재사용해 내려받을 메시 수가 준다. 목적에 따라 고른다.
- **정확한 치수**
  - N 패널에 값을 직접 넣어 부동소수 오차를 없앤다.
  - 0.25 스터드 어긋남, 5 스터드 걸음을 쓴다.
  - 타이핑 변환도 쓴다(E X 0.5, G Y −5, R Z 45).
- **방향**: 거꾸로 들어오면 복사본마다 돌리지 말고 Blender에서 R Z 180 후 다시 내보낸다.
- **Studio에 넣기**
  - 장소를 먼저 게시한 뒤 Asset Manager > Bulk Import → Insert with Location.
  - FBX를 쓰고 "mesh has been resized"가 뜨면 원래 Size를 옮겨 적는다.
- **MeshPart 속성**
  - 먼저 Anchor.
  - Studio Settings > Show Decomposition Geometry를 켜고 CollisionFidelity를 보면서 고른다.
  - Hull은 오목한 모양을 못 만든다. 문은 **Box**.
  - DoubleSided는 꼭 필요할 때만 켠다.
- **RenderFidelity(자동 LOD)**: Precise는 디테일을 줄이지 않고, Performance는 늘 줄이고, Automatic은 느릴 때 줄인다. 대부분 Automatic이나 Performance.
- **여러 색 한 메시**
  - Vertex Paint로 Studio의 hex 색을 칠한다(X-ray로 뒷면까지).
  - 색 번짐을 막으려면 부분을 떼어(Shift+D) 둔다. 안쪽·바닥 안 보이는 면은 지운다.
  - Studio에서 Color FFFFFF, TextureID 비움, Material Wood.
  - **주의**: 정점색이 Roblox에서 보이는지는 Roblox 현재 문서와 실제 화면으로 따로 확인한다. 이 학습으로 확인하지 않았다.
- **유니온 대신 파트**: 유니온을 풀고(Ctrl+Shift+U) 그룹으로 묶는다. 겹친 면 깜빡임은 0.001–0.05 스터드 띄움.

## 5. 서로 비교해 정한 적용 원칙 (추론, 실기 미검증)

1. **보이지 않는 면은 처음부터 만들지 않는다.** A는 바닥·가려진 끝을 열어 두고, B는 안쪽·바닥 면을 지운다. 단, B의 지적처럼 재사용할 메시는 남겨도 된다. "안 보임"과 "재사용"을 같이 판단한다.
2. **원통 변 수는 소품 크기와 화면 거리로 정한다.** 손에 드는 도구 자루는 8, 통은 12, 둥근 큰 물체는 16–24. 같은 게임 안에서 비슷한 크기는 같은 수를 쓴다(C의 짝수 규칙).
3. **둥글게 보이는 것은 노멀로, 윤곽은 꼭짓점으로.** 윤곽에 안 보이는 선은 녹이고, 매끈함은 Smooth by Angle·Weighted Normal·Mark Sharp로 만든다.
4. **색이 단순한 소품은 아틀라스 한 장 또는 정점색.** A의 그라데이션 아틀라스는 여러 소품이 그림 한 장을 같이 써서 Roblox 이미지 수가 준다. 정점색은 그림이 0장이지만 Roblox 표시를 먼저 확인한다.
5. **Roblox에 맞춘 마무리 순서**: 원점(바닥 가운데)·방향(앞 −Y 기준이면 Studio에서 확인)·크기 적용 → 삼각형 수 확인 → 뒤집힌 면 확인 → FBX → Studio에서 Size·CollisionFidelity(작은 소품은 Box)·RenderFidelity·Anchor.
6. **삼각형 한도는 공식 문서로 확인한다.** 영상들은 숫자를 주지 않았다. 다른 영상에서도 1만과 약 5만이 엇갈렸다. 이 학습으로 정하지 않는다.

## 6. 남은 확인

- 세 강좌를 따라 만든 실기 결과가 없다. 화면에만 나온 색 정지점, Edge Split 각도 칸은 읽지 못했다.
- Roblox MeshPart 삼각형 한도, 정점색 표시, Import 3D 피벗 옵션은 Roblox 현재 문서와 Studio에서 따로 확인해야 한다.
- 유료 애드온 기능은 쓰지 않았다.

관련: [만화풍 게임 소품 텍스처](STYLIZED_GAME_TEXTURE.md) · [Painter 원격 스크립트 실기](PAINTER_REMOTE_SCRIPTING.md) · [게임용 소품 굽기](PRODUCT_PROP_GAME_READY_BAKE.md) · [Blender 제작 절차](BLENDER_SKILLS_WORKFLOW.md)
