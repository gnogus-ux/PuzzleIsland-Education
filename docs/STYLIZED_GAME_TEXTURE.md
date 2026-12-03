# 만화풍 게임 소품 텍스처 · 4개 영상 학습 매뉴얼

2026-12-03, Claude. 실사(PBR) 재질을 만화·애니 느낌으로 바꾸는 법, 그 결과를 게임 엔진이 쓸 수 있는 **텍스처 그림으로 굽는 법**, Painter에서 손그림 느낌 나무·쇠를 쌓는 법, Painter 텍스처를 로블록스에 넣는 법을 정리했다. [학습 범위 기록](../reports/ExternalLearning/20261203_STYLIZED_GAME_TEXTURE_STUDY.json).

**학습 방법과 한계**: Aside 브라우저 에이전트가 각 영상의 YouTube 자동 영어 자막을 처음부터 끝까지 읽고 요약했다. 말로 하지 않은 값은 영상 3·4·2번에서 일부 정지 화면으로만 읽었다. Claude가 영상을 직접 재생해 보지는 않았다. 강좌를 그대로 재현한 실기 시험도 하지 않았다. 다만 같은 날 Painter로 실제 소품을 칠한 기록은 [Painter 원격 스크립트](PAINTER_REMOTE_SCRIPTING.md)에 따로 있다. 원본 자막·화면은 싣지 않고 자체 말로 요약했다.

| # | 영상 | 채널 | 길이·게시 | 읽은 범위 |
|---|---|---|---|---|
| A | [Turning Photo Realistic Textures into Anime Style Shaders in Blender (EEVEE)](https://youtu.be/5ajQHT6SIqM) | Comfee Mug | 8:45 · 2024-06-15 | 자막 전체. 노드 연결·색 정지점 위치·색값은 화면에만 있어 못 읽음 |
| B | [Creating Low Poly Cartoon Textures In Blender For Godot](https://www.youtube.com/watch?v=bTUG7N9pfs4) | NoPoly | 11:04 · 2025-05-03 | 자막 전체 + 정지 화면 일부 값 |
| C | [HOW I texture STYLIZED WOOD in SUBSTANCE PAINTER](https://www.youtube.com/watch?v=HG1DQttYT54) | Stylized Schools | 9:46 · 2023-07-09 | 자막 전체. 화면의 Painter는 2019.3.3, 수치는 말하지 않음 |
| D | [How to get textures from Substance Painter into Roblox Studio!](https://www.youtube.com/watch?v=Sgom579jF-o) | Smallhat 3d | 6:26 · 2026-02-03 | 자막 전체 + 정지 화면(Painter 11.1.2, Blender 4.5.2) |

## 1. 실사 재질을 만화풍으로 (A, Blender 셰이더)

- 실사 재질의 입력은 보통 색·거칠기·울퉁불퉁함(노멀/범프/변위) 셋이다. 만화풍에는 **색만 남긴다**. Principled BSDF와 나머지 연결을 지운다.
- 나무 순서: 색 → Diffuse BSDF → Shader to RGB → Brightness/Contrast(0.3/0.6) → Color Ramp(정지점을 가깝게 모아 디테일을 지움) → Mix Color 1(Factor = 램프, A 진한 황갈 / B 밝은 황갈) → Mix Color 2(Color Dodge, B 진한 주황, Factor 0.3).
- 색 조명에 반응시키려면 Diffuse BSDF + Shader to RGB 한 쌍을 복제해 맨 끝에 다시 붙인다.
- 바위 순서: 나무 노드를 복사해 와서 Mix Color 1을 빼고, 램프를 **Constant**, 흰 정지점은 약간 회색, 정지점은 총 8개로 둔다(큰 명암 단계 4개 + 각 단계 사이의 부드러운 중간 단계). Color Dodge 색은 하늘색으로 바꾼다.
- 덤 팁: 마지막에 **옅은 흰 노이즈를 Overlay로** 덮는다(White Noise → Color Ramp → Mix Color Overlay의 B, 좌표는 Object). 모든 재질에 같은 크기 알갱이가 깔려 3D 물체가 2D 그림체에 섞인다.
- 외곽선은 뒤집은 껍데기(inverted hull) 방식. 이 영상에는 설정이 없다.

## 2. 만화풍 결과를 텍스처로 굽기 (B, Blender → 게임 엔진)

셰이더는 엔진으로 넘어가지 않는다. 엔진에는 **그림으로 구운 색**만 간다.

1. 같은 물체를 둘로 복제한다(높은 판·낮은 판). 높은 판에 Geometry의 Pointiness → Color Ramp(Constant, 흰 정지점 약 0.505)로 모서리 선 마스크를 만든다. Cycles 렌더 미리보기에서만 보인다.
2. 높은 판을 Sculpt에서 Voxel 0.01로 리메시하고 Clay Strips·Crease Sharp·Scrape·Smooth(세기 0.5–0.6)로 선이 생길 자리를 조금만 새긴다. 소품은 가볍게.
3. 낮은 판: Smart UV Project(섬 간격 약 0.003). 이미지 2048², **Non-Color**. Cycles GPU, Bake Type **Emit**, Selected to Active, Extrusion 0.5 m, 여백 16 px → "선 그림".
4. 선 그림 → Math Less Than(0.5)으로 딱딱하게 → Mix Color(A 검정)의 Factor. B는 Gradient(Mapping Y 90°) → Constant 램프 + Noise(Object, scale 2)로 흔들기. Roughness 1.
5. 새 2048² 이미지에 Bake Type **Diffuse**, Direct·Indirect 끄고 Color만 → "색 그림". Selected to Active 끈다.
6. 원점을 바닥에 두고 glTF(선택만) 내보내기. Godot에서는 색 그림 + Toon 음영. Unity/Unreal은 FBX를 쓰라고 작성자가 댓글로 안내함.

## 3. Painter에서 손그림 느낌 나무·쇠 (C)

순서가 핵심이고 수치는 영상에 없다. 값은 실제 모델 크기에서 눈으로 맞춘다.

- 나무 폴더(검은 마스크로 나무만): 기본 Fill(Color+Roughness만, 거칠기 높게) → 밝은 변화(얼룩 grunge 마스크 + Blur Slope, 낮은 불투명도) → 어두운 변화(Multiply, 시드 바꿈).
- 곡률: 구운 Curvature를 비트맵 마스크로 + **Levels**로 검정을 내려 모서리만 → 복제해 Blur로 퍼짐 따로 → 복제해 Multiply + Levels 반전으로 틈 어둡게.
- AO: 검정 색 + 구운 AO 마스크 + Levels 반전 + 불투명도.
- 색조 변화: 변화 층을 더 복제해 grunge 크기·blur·불투명도를 다르게.
- 그라데이션: 맨 위 검정 Fill의 투영을 UV → **Planar**로 바꿔 아래에서 올라오는 어둠, Soft Light로 위쪽 따뜻한 빛.
- 판자 끝은 손으로 칠한 마스크 + blur. 거칠기는 C 키로 채널을 보며 따로 다듬는다.
- 쇠못 폴더: 금속 약 0.8·어둡고 매끈 → 모서리 밝고 더 매끈(곡률+Levels) → 틈 어둡고 거칠게(금속 0) → AO → 거칠기 grunge.

## 4. Painter 텍스처를 로블록스로 (D)

- 로블록스 MeshPart 하나에 SurfaceAppearance 하나다. 재질이 다른 부분을 따로 칠하려면 Blender에서 **메시를 나눠 각자 재질**을 주거나, Painter에서 검은 마스크로 나눈다.
- Painter: 텍스처 1024²(작성자는 로블록스 한도로 봄), 굽기(Normal·World Space Normal·ID·AO·Curvature·Position·Thickness) 먼저.
- 내보내기 템플릿 **Roblox Surface Appearance** → 세트마다 ColorMap·MetalnessMap·NormalMap·RoughnessMap 4장(화면상 노멀만 16비트).
- Studio: Import(FBX, Studio Default) → 대개 크게 들어오니 줄인다 → MeshPart에 **SurfaceAppearance** 추가(먼저 저장) → 4칸에 각각 Choose File → Create로 올리면 rbxassetid가 된다.
- 다루지 않음: 발광·투명 맵. 칠하지 않은 세트는 Opacity 맵 없음 경고가 남는다.

## 5. 서로 비교해 정한 적용 원칙 (추론, 실기 미검증)

1. **빛은 굽지 않는다.** A의 Diffuse + Shader to RGB 명암은 조명에 따라 바뀌는 값이다. 그림에 구우면 게임 해·그림자와 어긋난다. 엔진으로 넘길 때는 B처럼 Direct·Indirect를 끄고 **색만** 굽는다. 그림에 넣어도 되는 것: 색 단계 줄이기(Constant 램프), Color Dodge 색 덮기, 옅은 노이즈, 모서리 선·곡률·AO처럼 모양에서 나오는 값.
2. **명암 단계는 곡률·AO로 만든다.** A는 조명으로 단계를 만들고, B·C는 모양(Pointiness, 곡률, AO)으로 만든다. 게임용 텍스처는 B·C 방식이 조명과 싸우지 않는다.
3. **한 게임 안의 소품은 같은 규칙을 쓴다.** A의 노이즈 크기, C의 곡률 Levels·Multiply 순서를 소품마다 같게 하면 한 그림체로 보인다.
4. **로블록스 한도와 분할을 먼저 정한다.** 1024², MeshPart 하나에 SurfaceAppearance 하나. 소품 하나를 한 텍스처 세트로 칠할 수 있게 UV·재질을 미리 맞춘다.
5. **Painter 버전 차이를 확인한다.** C는 2019.3.3, D는 11.1.2 화면이다. 12.x의 메뉴 이름·기본 재질 이름은 다를 수 있다.

## 6. 남은 확인

- 위 원칙으로 로블록스 소품 하나를 실제로 만들어 Studio 조명에서 본 기록이 아직 없다.
- A의 노드 연결 모양, C의 Levels·Blur 수치는 화면에만 있어 이 학습으로 얻지 못했다.
- 외곽선(inverted hull)을 로블록스 메시로 붙였을 때 삼각형 수·보이는 모습은 미검증.

관련: [Painter 원격 스크립트 실기](PAINTER_REMOTE_SCRIPTING.md) · [Stylized 캐릭터 채색](PAINTER_STYLIZED_CHARACTER.md) · [Painter → Blender](PAINTER_TO_BLENDER.md) · [게임용 소품 굽기](PRODUCT_PROP_GAME_READY_BAKE.md)
