# Painter 원격 스크립트로 게임 소품 텍스처 만들기 · 실기 기록

2026-12-03, Claude. Adobe Substance 3D Painter **12.1.0**(Windows)을 스크립트로만 움직여 정점색 게임 소품(로블록스 곡괭이, 삼각형 556개)에 나뭇결·밧줄·쇠못 텍스처를 입히고 `Roblox (SurfaceAppearance)` 프리셋으로 내보낸 실제 실행 기록이다. [실기 기록 JSON](../reports/ToolInventory/20261203_PAINTER_REMOTE_SCRIPTING_RUNTIME.json).

확인한 것: 원격 실행, 프로젝트 생성, GPU 굽기 7종, 층 6개 생성, 마스크, 내보내기 4장, `.spp` 저장, Blender에서 텍스처를 입힌 미리보기. **확인하지 않은 것**: 로블록스 Studio에 올린 모습, 휴대폰, 새(OCIO/ACE) 색 관리 프로젝트, Painter 다른 버전. 공식 API 문서 웹페이지는 열지 않았고, 설치 폴더의 `resources/python/modules`(공개 모듈 소스와 `automated_tests`)를 읽어 호출법을 확인했다.

## 1. 켜기와 명령 보내기

- 실행 인자 `--enable-remote-scripting`으로 Painter를 켠다. 약 1분 뒤 `[::1]:60041`(IPv6 루프백)에서 듣는다. `127.0.0.1`이 아니라 `::1`이다.
- `POST http://[::1]:60041/run.json`, 본문 `{"python": "<base64로 인코딩한 파이썬 코드>"}`. 응답은 항상 `null`이다. **결과를 돌려받지 못하므로 스크립트가 결과를 파일에 쓰고 그 파일을 읽는다.**
- 오류는 `{"error": {"description": ...}}`로 온다. 파일을 BOM 있는 UTF-8로 저장하면 `invalid non-printable character U+FEFF`가 난다. 보낼 때 `utf-8-sig`로 읽어 BOM을 떼어 낸다.
- 받은 코드는 전역과 지역이 분리된 채 실행된다. 맨 위에서 `import`나 변수를 만들고 함수에서 쓰면 `NameError`가 난다. **`import`까지 전부 `def main():` 안에 넣고 마지막 줄에서 `main()`을 부른다.**
- 오류의 줄 번호는 실제 파일보다 1 크게 나왔다. 고칠 줄을 찾을 때 하나 빼고 본다.
- 로그인은 사용자가 이미 해 둔 상태여야 한다. 스크립트가 대신 인증하지 않는다.

## 2. 메시 준비(Blender)

- 정점색만 있고 UV가 없는 모델은 Painter에 넣기 전에 **원본을 두고 복사본에** UV를 만든다. 이번에는 Smart UV Project(각도 1.15 rad) → 섬 크기 평균 → 2% 정도 간격 패킹 → 모두 0–1 안인지 assert.
- FBX 내보내기: 선택만, 정점색 `SRGB`, 삼각형화, leaf bone 없음. 재질 이름이 Painter의 Texture Set 이름이 된다(`M_VertexColor` → 출력 파일 앞머리).

## 3. 프로젝트·굽기

- `sp.project.create(mesh_file_path=..., settings=sp.project.Settings(default_texture_resolution=2048, normal_map_format=sp.project.NormalMapFormat.OpenGL))`.
- 굽기 값은 `BakingParameters.from_texture_set(ts)`의 `common()`·`baker(MeshMapUsage.X)` 사전에서 속성 객체를 꺼내 `BakingParameters.set({속성: 값})`로 바꾼다. 쓴 값: `LowAsHigh=True`(하이폴리 없이 자기 자신), `OutputSize=(11, 11)`(2의 거듭제곱, 2048), ID 굽기 `ColorSource=0`(정점색).
- 열거값 이름은 **UI 언어로 나온다**(한국어 UI에서 `'꼭지점 색상': 0`). 이름 대신 숫자로 넣는다.
- `bake_selected_textures_async()`는 바로 돌아온다. `ts.get_mesh_map_resource(MeshMapUsage.X)`가 모두 생길 때까지 몇 초마다 확인했다. `MeshMapUsage`를 `for`로 돌리면 실패해서 이름 목록을 직접 적었다.

## 4. 층 쌓기에서 만난 함정과 대처

| 증상 | 원인(관찰) | 대처 |
|---|---|---|
| `set_source(채널, Color(...))`가 `Can't use a non legacy color space...` 또는 `Only GenericColorSpace...` | 이 프로젝트가 레거시 색 관리라 12.1 API가 단색 값을 어떤 색공간으로도 받지 않음 | 8×8 단색 PNG를 `resource.import_session_resource(path, Usage.TEXTURE)`로 들여와 그 ID를 소스로 넣음. 그림 소스는 받아들임 |
| 구운 ID 맵을 BaseColor로 쓰니 전체가 밝고 바램 | ID 맵이 선형 값으로 읽혀 sRGB로 다시 인코딩됨(0.58 → 약 0.79) | 정점색을 Blender에서 Non-Color 이미지로 구워(값 그대로) 텍스처로 들여옴 |
| 색 선택 마스크(`insert_color_selection_effect`)가 엉뚱한 부분을 고름 | 키 색과 ID 맵의 비교 색공간을 알 수 없었음. 키를 sRGB 인코딩하자 머리에 밧줄 무늬가 들어감 | Blender에서 부분별 흑백 마스크(나무/밧줄/못)를 구워, 마스크 안에 `insert_fill(InsertPosition.inside_node(층, NodeStack.Mask))` → `set_source(None, 마스크ID)` |
| 모서리 밝게 층이 전체를 밝게 덮음 | 곡률 생성기의 평평한 곳 값이 0.5라 마스크가 반쯤 켜짐. `global_balance` 0.65는 더 밝아짐 | `global_contrast 0.9`, `global_balance 0.35`, 불투명도 0.15로 낮춤 |
| 틈 어둡게 층이 반대로 들어감 | AO 생성기는 트인 곳이 흰색 | `ao_invert 1`, `global_contrast 0.6` |
| 나뭇결 Overlay 0.8이 황갈색을 붉게 만듦 | Overlay가 채도를 올림 | 0.5로 낮춤 |

- Blender에서 구울 때 경계 번짐 16px, Cycles GPU(OptiX), 샘플 1, Emission 굽기로 충분했다. 정점색 비교는 `color_attributes["Col"].data[i].color`(저장된 값 그대로)로 하고, 모든 모서리(corner)가 어느 한 부분에 들어갔는지 assert로 확인했다. `color_srgb`로 비교하면 0개가 맞았다.

## 5. 재질과 생성기

- 선반 검색: `sp.resource.search("u:material wood")`, `"u:smartmaterial"`, `"u:generator"`, `"u:smartmask edge"`. 이름으로 골라 `.identifier()`를 쓴다.
- 일반 재질: `fill.set_material_source(id)` → 돌려받은 소스의 `get_properties()`로 이름을 보고 `set_parameters({...})`.
- 스마트 재질: `insert_smart_material(위치, id)`는 그룹을 돌려준다. 그룹에 `add_mask` 후 같은 방법으로 마스크.
- 생성기: 마스크 안에 `insert_generator_effect` → `set_source(id).set_parameters({...})`.
- 층 순서: `InsertPosition.from_textureset_stack(stack)`은 맨 위에 넣는다. 아래층부터 차례로 만든다. 다시 돌릴 수 있게 시작할 때 `get_root_layer_nodes`를 모두 `delete_node`.
- `fill.active_channels = {ChannelType.BaseColor, ...}`로 필요한 채널만 켜서 다른 채널을 덮지 않게 한다. 채널별 섞기 `set_blending_mode(BlendingMode.Overlay, ChannelType.BaseColor)`, `set_opacity(0.5, ChannelType.BaseColor)`.

이번 층(아래→위): 바탕색(정점색 그림)+거칠기 0.8 → 나뭇결 `stylized_wood_rough` Overlay 0.5(나무 마스크) → 밧줄 `fabric_linen` Overlay 0.6(밧줄 마스크) → 쇠못 스마트 재질 `Steel Medieval Stylized`(못 마스크) → 모서리 밝게 0.15(곡률) → 틈 어둡게 0.35(AO 반전).

## 6. 내보내기·저장·확인

- `sp.export.list_resource_export_presets()`에 `Roblox (SurfaceAppearance)`가 있다. `export_project_textures({"exportPath":..., "defaultExportPreset": preset.resource_id.url(), "exportList":[{"rootPath": ts.name}], "exportParameters":[{"parameters":{"fileFormat":"png","bitDepth":"8","sizeLog2":10,"paddingAlgorithm":"infinite"}}]})` → `ColorMap`·`NormalMap`·`MetalnessMap`·`RoughnessMap` 4장.
- `sp.project.save_as(path, sp.project.ProjectSaveMode.Full)`로 `.spp` 저장.
- UV 펼친 그림만 보고 판단하지 않는다. 이번에도 UV 그림에서는 잘못 들어간 마스크를 알아보지 못했다. Blender에서 같은 카메라·조명으로 원래 정점색 미리보기와 텍스처 미리보기를 나란히 렌더해 부분별 색을 대조했다(색 이미지 sRGB, 나머지 Non-Color, 노멀은 Normal Map 노드).

## 7. 다음 작업자 확인 목록

1. 로블록스: MeshPart + SurfaceAppearance로 올리고 색·노멀 방향·금속감을 실제 조명에서 본다. 손에 쥐는 위치(Grip)를 다시 맞춘다.
2. 새 색 관리 프로젝트에서 단색 `Color`가 되는지 다시 시험한다. 되면 단색 그림 우회를 걷어 낸다.
3. 색 선택 마스크의 비교 색공간은 아직 모른다. 쓰려면 작은 시험 메시로 먼저 확인한다.

관련: [Painter → Blender](PAINTER_TO_BLENDER.md) · [게임용 소품 굽기](PRODUCT_PROP_GAME_READY_BAKE.md) · [텍스처 세트 인계](UV_TEXTURE_SETS_HANDOFF.md)
