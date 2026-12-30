# 가족 여행사진 16–26차 · 설정별 비교 실습 안내

2026-12-30 · [학습판](https://www.figma.com/design/bUwuwwWRTNbA2d7eKFeErP?node-id=17-2) · [이전 과정](TRAVEL_FINISH_09_15_KO.md)

Lightroom Classic 15.4.1 실행 버전과 Photoshop 2026 27.8 설치 파일 버전을 확인했다. 기존 플러그인의 자동 처리는 이번 범위에서 검증하지 않았다. 기존 편집용 사본에 스냅샷을 남긴 후 하나씩 바꾸는 수동 실습 제안이다. 원본과 승인본을 보존한다. 사진 수정 및 출력 실기는 미실시다.

각 절의 Adobe 문서는 조작 기준이며 darktable 문서는 원리 비교용이다. GitHub 링크는 검토한 커밋으로 고정했다. 5편의 영어 자동 자막에서 표시 구간을 발췌 대조했다. 자막만으로 화면의 수치나 영상 속 앱 버전을 확정하지 않았다. 강사의 사례와 적용 제안을 분리했다.

## 16차 브러시 누적량

역광 얼굴의 한쪽만 어두울 때 · Lightroom Classic  ·  15.4.1

1. 흐름을 낮추고 같은 볼을 짧게 두 번 칠한다.
2. 밀도를 낮춘 뒤 같은 횟수로 반복해 최대 적용량을 비교한다.
3. 콧등과 안경 반사가 뜨면 해당 부분을 지우고 상한을 낮춘다.

**강의 관찰** 01:19–01:29  ·  영어 자동 자막 — 흐름은 쌓이는 속도이고 밀도는 적용 상한이다.

**해석과 주의점** 흐름을 낮춰도 반복하면 진해질 수 있다.

**GitHub 원리 비교** 직접 그린 모양과 불투명도로 적용 범위를 조절한다.

[Adobe](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/masking.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/darkroom/masking-and-blending/masks/drawn.md) · [YouTube](https://www.youtube.com/watch?v=xnECvQ0wNBU&t=79s)

## 17차 옷깃의 색 테두리

밝은 배경에서 옷깃에 선이 남을 때 · Photoshop 2026  ·  27.8

1. 선택 및 마스크에서 배경을 검정과 흰색으로 바꿔 본다.
2. 페더를 조금 준 뒤 가장자리 이동을 안쪽으로 미세 조절한다.
3. 솔기까지 없어지면 이동량을 되돌리고 그 부분만 직접 칠한다.

**강의 관찰** 03:11–03:36  ·  영어 자동 자막 — 페더로 부드럽게 만든 뒤 경계를 이동한다.

**해석과 주의점** 마이너스 방향으로 많이 밀면 오히려 외곽이 깎인다.

**GitHub 원리 비교** 직접 그린 모양과 불투명도로 적용 범위를 조절한다.

[Adobe](https://helpx.adobe.com/uk/photoshop/desktop/make-selections/automatic-color-based-selections/make-improved-hair-selections.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/darkroom/masking-and-blending/masks/drawn.md) · [YouTube](https://www.youtube.com/watch?v=sP1YR8ryzYk&t=191s)

## 18차 잔머리 선택 실패

나뭇가지 사이 머리카락이 끊길 때 · Photoshop 2026  ·  27.8

1. 기존 마스크를 보존하고 머리카락과 배경이 섞인 좁은 띠만 찾는다.
2. 작은 가장자리 다듬기 브러시로 한 구간만 긋고 원래 상태와 비교한다.
3. 가지까지 들어오면 취소한다. 확인되는 머리카락만 수동 마스크로 남긴다.

**강의 관찰** 04:01–04:15  ·  영어 자동 자막 — 작은 브러시로 시도했지만 원하는 결과가 바로 나오지 않는다.

**해석과 주의점** 이 구간을 자동 분리 성공으로 판단하지 않는다.

**GitHub 원리 비교** 직접 그린 모양과 불투명도로 적용 범위를 조절한다.

[Adobe](https://helpx.adobe.com/uk/photoshop/desktop/make-selections/automatic-color-based-selections/make-improved-hair-selections.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/darkroom/masking-and-blending/masks/drawn.md) · [YouTube](https://www.youtube.com/watch?v=sP1YR8ryzYk&t=241s)

## 19차 석양의 색 균형

노을 색이 얼굴 그림자까지 번질 때 · Lightroom Classic  ·  15.4.1

1. 색상 등급에서 그림자와 밝은 영역의 색을 고정한다.
2. 균형을 음수와 양수로 나눠 움직이며 볼과 구름을 비교한다.
3. 피부가 주황색이면 균형을 되돌리고 밝은 영역의 채도를 낮춘다.

**강의 관찰** 02:37–02:54  ·  영어 자동 자막 — 왼쪽으로 움직일 때 그림자 색의 영향이 커진다.

**해석과 주의점** 화이트 밸런스의 색온도 조절과 구분한다.

**GitHub 원리 비교** RGB 색상 균형은 명도 영역을 마스크로 구분한다.

[Adobe](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/image-tone-color.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/processing-modules/color-balance-rgb.md) · [YouTube](https://www.youtube.com/watch?v=lkB0iAX4-r8&t=157s)

## 20차 중간톤 색 전환

안개 낀 산의 색이 층마다 갈릴 때 · Lightroom Classic  ·  15.4.1

1. 색상 등급에서 균형과 각 색상의 채도를 고정한다.
2. 혼합을 올리며 능선에서 중간톤으로 넘어가는 색을 본다.
3. 산과 피부가 같은 색으로 탁해지면 혼합을 줄이고 채도를 재검토한다.

**강의 관찰** 04:34–04:51  ·  영어 자동 자막 — 혼합을 높이면 서로 다른 색 구간이 부드럽게 이어진다.

**해석과 주의점** 톤 영역의 겹침이 변한다. 실제 계조 손실의 복구는 보장되지 않는다.

**GitHub 원리 비교** RGB 색상 균형은 명도 영역을 마스크로 구분한다.

[Adobe](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/image-tone-color.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/processing-modules/color-balance-rgb.md) · [YouTube](https://www.youtube.com/watch?v=lkB0iAX4-r8&t=274s)

## 21차 선명도 반경

직물과 굵은 건물 윤곽이 함께 있을 때 · Lightroom Classic  ·  15.4.1

1. 현상 모듈의 세부에서 양과 세부 수치를 고정하고 100%로 본다.
2. 낮은 반경에서 시작해 직물의 결, 안경테, 지붕을 차례로 비교한다.
3. 안경 주변에 밝은 선이 두 겹으로 보이면 반경을 줄인다.

**강의 관찰** 02:01–02:24  ·  영어 자동 자막 — 작은 반경과 큰 반경에서 강조되는 무늬의 크기가 다르다.

**해석과 주의점** 반경을 키워도 초점이 맞지 않은 눈의 정보가 생기지는 않는다.

**GitHub 원리 비교** USM은 경계 대비를 높여 선명하게 보이게 한다.

[Adobe](https://helpx.adobe.com/ie/lightroom-classic/desktop/process-and-develop-photos/retouch-photos.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/processing-modules/sharpen.md) · [YouTube](https://www.youtube.com/watch?v=R0n5eOAajJ0&t=121s)

## 22차 피부와 미세 질감

축소 화면에서는 깨끗한데 피부가 거칠 때 · Lightroom Classic  ·  15.4.1

1. 노이즈 감소를 먼저 확인하고 양을 과도하게 높이지 않는다.
2. 세부만 바꾸며 눈썹, 피부, 어두운 패딩을 같은 배율에서 본다.
3. 눈썹보다 볼의 잡티와 입자가 먼저 두드러지면 세부를 낮춘다.

**강의 관찰** 03:15–03:35  ·  영어 자동 자막 — 확대하면 과도한 선명화가 보이고 양도 최대로 설정돼 있다.

**해석과 주의점** 세부 하나만의 영향으로 단정하지 않는다.

**GitHub 원리 비교** USM은 경계 대비를 높여 선명하게 보이게 한다.

[Adobe](https://helpx.adobe.com/ie/lightroom-classic/desktop/process-and-develop-photos/retouch-photos.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/processing-modules/sharpen.md) · [YouTube](https://www.youtube.com/watch?v=R0n5eOAajJ0&t=195s)

## 23차 하늘의 입자 억제

하늘은 매끈하게 두고 능선만 살릴 때 · Lightroom Classic  ·  15.4.1

1. 세부 패널의 마스킹을 Alt 키와 함께 움직여 경계 지도를 확인한다.
2. 하늘은 검게, 능선은 밝게 남는 지점에서 멈추고 키를 놓는다.
3. 머리카락과 얇은 가지까지 사라져 보이면 마스킹을 완화한다.

**강의 관찰** 03:55–04:23  ·  영어 자동 자막 — 평탄한 하늘까지 선명해지는 현상을 마스킹으로 줄인다.

**해석과 주의점** 선명화 범위만 바뀐다. 기존 하늘 노이즈를 없애는 기능은 아니다.

**GitHub 원리 비교** USM은 경계 대비를 높여 선명하게 보이게 한다.

[Adobe](https://helpx.adobe.com/ie/lightroom-classic/desktop/process-and-develop-photos/retouch-photos.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/processing-modules/sharpen.md) · [YouTube](https://www.youtube.com/watch?v=R0n5eOAajJ0&t=235s)

## 24차 축소본 선명화

휴대폰용 축소본의 글자와 눈매가 거칠 때 · Lightroom Classic  ·  15.4.1

1. 같은 크기와 JPEG 품질로 출력 선명화 끔과 화면용 표준을 비교한다.
2. 최종 픽셀 크기에서 흰 글자 둘레와 속눈썹을 확인한다.
3. 밝은 테두리가 늘면 출력 강도를 낮춘다. 보관 파일에는 덮어쓰지 않는다.

**강의 관찰** 05:35–05:40  ·  영어 자동 자막 — 축소하는 경우 화면용 선명화를 소개한다.

**해석과 주의점** 현상 선명화에 추가로 적용되므로 항상 켜야 하는 옵션은 아니다.

**GitHub 원리 비교** 출력 형식과 내보낼 메타데이터를 구분한다.

[Adobe](https://helpx.adobe.com/lightroom-classic/desktop/export-photos/export-files-disk-or-cd.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/utility-modules/shared/export.md) · [YouTube](https://www.youtube.com/watch?v=5PGtiQkGO2I&t=335s)

## 25차 공유본 위치정보

가족 사진에서 촬영 장소를 감추고 싶을 때 · Lightroom Classic  ·  15.4.1

1. 별도 JPEG 출력에서 필요한 저작권 정보만 선택한다.
2. 위치와 인물 정보 제거 옵션을 확인하고 파일명과 캡션도 살핀다.
3. 출력 파일을 다시 열어 GPS와 이름을 확인한다. 미확인본은 공유하지 않는다.

**강의 관찰** 05:42–05:58  ·  영어 자동 자막 — 강사는 저작권 정보를 남기기 위해 전체 메타데이터를 선택한다.

**해석과 주의점** 가족 사진에는 그대로 적용하지 않는다. 배경 간판도 위치를 드러낼 수 있다.

**GitHub 원리 비교** 출력 형식과 내보낼 메타데이터를 구분한다.

[Adobe](https://helpx.adobe.com/lightroom-classic/desktop/export-photos/export-files-disk-or-cd.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/utility-modules/shared/export.md) · [YouTube](https://www.youtube.com/watch?v=5PGtiQkGO2I&t=342s)

## 26차 검토본과 납품본

검토 표시가 최종 사진에도 남는 실수를 막을 때 · Lightroom Classic  ·  15.4.1

1. 검토용과 납품용 내보내기 사전 설정과 폴더를 분리한다.
2. 요청받은 검토본에만 워터마크를 넣고 세로와 가로 각 한 장을 확인한다.
3. 최종본은 표시를 끄고 재출력한다. 별도 승인 전에는 배포하지 않는다.

**강의 관찰** 14:04–14:24  ·  영어 자동 자막 — 큰 워터마크는 검토 과정에서 쓰는 선택 사항이다.

**해석과 주의점** 무단 복제를 완전히 막거나 저작권을 자동 등록하는 기능은 아니다.

**GitHub 원리 비교** SVG를 사진에 겹치는 출력 방식이 있다.

[Adobe](https://helpx.adobe.com/lightroom-classic/desktop/export-photos/export-files-disk-or-cd.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/processing-modules/watermark.md) · [YouTube](https://www.youtube.com/watch?v=5PGtiQkGO2I&t=844s)

## 검수 기록

실습 시 변경 전 설정, 변경한 한 항목, 동일 배율에서 관찰한 차이, 유지 또는 되돌림 사유를 기록한다. 출력은 크기와 색 공간을 맞춰 비교하고 위치정보·워터마크를 재확인한다. 가족 사진과 개인 식별 정보는 공용 자료에 넣지 않는다.
