# 가족 여행사진 보정 09–15차

2026-12-30 · Lightroom Classic 15.4.1 / Photoshop 2026 27.8 · [편집 가능한 학습판](https://www.figma.com/design/bUwuwwWRTNbA2d7eKFeErP?node-id=15-2)

## 적용 범위

편집용 TIFF 127장과 지난 현상 기록이 일치했다. 마스크 이름 기록 95장, 자르기 각도 항목 14장이다. 항목 유무만으로 보정 품질을 판정하지 않는다.

127장 모두 긴 변 2500px 이상이다. 기존 미리보기 127장은 긴 변 960px이다. 미리보기로 원본 배율의 세부 묘사를 승인하지 않는다.

Lightroom Classic 15.4.1  ·  Photoshop 27.8 기존 기록과 파일 정보를 읽기 전용으로 확인했다. 이번 과정의 보정 적용과 기기별 테스트는 진행하지 않았다.

수정 전후를 같은 위치와 배율에서 대조한다. 문제가 있으면 마지막으로 확인한 설정으로 되돌린다. 가족 사진과 개인 정보는 학습 자료로 게시하지 않는다.

설치된 도구를 기준으로 정리한 수동 작업 제안이다. 자동화는 파일 정보와 기존 설정 대조까지만 확인했다. 기존 편집용 사본을 계속 사용하고 스냅샷을 남긴다. Photoshop은 레이어가 보존되는 작업본에서 진행한다. 아래 GitHub 문서는 개념 비교용이며 Adobe 메뉴의 근거는 각 절 공식 문서다. 영상은 링크 시작점부터 표시된 구간의 자동 자막을 대조했다. 단체 합성(VW8f_msSr1U)과 풍경(JEwR2PPCSVA) 강의는 429로 자막 미확인이다. 11·12차에는 실제 확인한 대체 강의를 연결했다.

## 09 수평과 원근

바다와 건물의 기준선을 구분한다.

1. 렌즈 교정을 확인하고 실제 수평선에 맞춰 회전한다.
2. 건물은 변형 패널에서 Guided를 켜고 수직 모서리 두 곳을 긋는다.
3. 수렴선을 교정한 뒤 인물 비율이 늘어나면 강도를 낮춘다.

**검수**  머리와 발끝, 빈 모서리, 기존 자르기 영역을 비교한다.

**강의 대조**  00:32–00:43  ·  영어 자동 자막 수직 둘과 수평 둘을 사용한다. Adobe 기준 최소 두 선이다. 네 선이 필수는 아니다. 수렴선과 회전 원리를 darktable 문서와 대조했다.

[Adobe](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/guided-upright-perspective-correction.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/processing-modules/rotate-perspective.md) · [YouTube](https://www.youtube.com/watch?v=jlp8iXoWvU8&t=32s)

## 10 행인과 전선 정리

지정한 방해물만 지운다.

1. 같은 구도의 연속 컷에서 가려지지 않은 배경을 찾는다.
2. 정렬한 레이어에 검정 마스크를 씌우고 필요한 배경만 흰색으로 연다.
3. 한 컷이면 생성형 AI를 끄고 빈 레이어에서 복제 도장과 복구를 나눠 쓴다.

**검수**  난간 연결, 반복 무늬와 남은 그림자를 살피고 가족 윤곽을 대조한다.

**강의 대조**  00:49–01:04  ·  영어 자동 자막 삼각대 구도를 고정하고 행인만 이동한다. 한 장에서 가려진 실제 배경을 알 수는 없다. 복제와 복구 원리를 darktable 문서와 대조했다.

[Adobe](https://helpx.adobe.com/photoshop/desktop/repair-retouch/remove-objects-fill-space/remove-unwanted-objects-and-distractions.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/processing-modules/retouch.md) · [YouTube](https://www.youtube.com/watch?v=sLLwp6GQssE&t=49s)

## 11 눈과 안경 반사

같은 사람의 표정과 시선을 보존한다.

1. 동의한 같은 인물의 인접 컷에서 각도와 빛, 눈 방향을 대조한다.
2. Photoshop 자동 정렬 후 검정 마스크에서 눈꺼풀 주변만 드러낸다.
3. 녹색 반사는 색조·채도 조정 레이어로 렌즈 안에서만 약하게 줄인다.

**검수**  안경테와 동공, 피부 경계를 확인한다. 적합한 눈 자료가 없으면 보류한다.

**강의 대조**  02:11–02:18  ·  영어 자동 자막 Shift 클릭으로 마스크 효과를 껐다 켠다. 삭제 동작이 아니다. 눈 교체는 Adobe 합성 절차의 응용 제안이다. 수동 마스크 원리를 darktable 문서와 대조했다.

[Adobe](https://helpx.adobe.com/photoshop/desktop/create-masks/blend-images/combine-multiple-images-into-group-portrait.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/darkroom/masking-and-blending/masks/drawn.md) · [YouTube](https://www.youtube.com/watch?v=sP1YR8ryzYk&t=131s)

## 12 하늘과 산의 깊이

하늘과 피부가 함께 파랗게 변하지 않도록 한다.

1. 하늘을 선택하고 인물과 능선을 빼서 오버레이로 경계를 확인한다.
2. 선택이 실패하면 선형 그레이디언트와 색상 범위를 교차하고 브러시로 뺀다.
3. 안개 제거는 색과 대비도 강해진다. 구름 밝기부터 맞추고 조금씩 올린다.

**검수**  솔잎과 능선의 흰 테, 바다의 청록 과포화와 피부 색 번짐을 비교한다.

**강의 대조**  05:58–06:14  ·  영어 자동 자막 하늘을 가리는 나무와 크롭 시 사라질 보트 창고를 비교한다. 구도 판단 사례다. 안개 제거 수치의 근거로 쓰지 않는다. 색과 대비 변화 원리를 darktable 문서와 대조했다.

[Adobe](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/masking.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/processing-modules/haze-removal.md) · [YouTube](https://www.youtube.com/watch?v=lwjJiTA2P34&t=358s)

## 13 카메라별 색 맞춤

같은 조명에서 기준 컷을 정한다.

1. 카메라와 조명, RAW와 JPEG를 구분해 대표 컷을 고른다.
2. 참조 보기에서 왼쪽 기준과 오른쪽 작업 컷의 중립색 RGB를 비교한다.
3. 노출과 화이트 밸런스를 먼저 맞춘 뒤 피부와 하늘의 채도를 비교한다.

**검수**  유사한 컷만 선택 동기화한다. 마스크와 자르기는 제외하고 끝 컷도 본다.

**강의 대조**  02:55–03:10  ·  영어 자동 자막 R과 A가 참조 사진과 활성 사진의 값을 보여 준다. 비교 표시만으로 설정이 동기화되지는 않는다. 중립색과 RGB 원리를 darktable 문서와 대조했다.

[Adobe](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/develop-module-tools.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/processing-modules/white-balance.md) · [YouTube](https://www.youtube.com/watch?v=-JaOmo9bq-A&t=175s)

## 14 최종 품질 검수

전체 보기와 100% 검사를 따로 한다.

1. 전체 보기에서 수평과 연속 컷의 밝기 차이를 먼저 찾는다.
2. RGB 채널 경고를 켜고 얼굴과 흰옷의 질감 손실을 확인한다.
3. 동일 위치를 100%로 전후 비교하며 눈, 안경, 머리카락과 노이즈를 본다.

**검수**  저장본을 다시 열어 크기와 색을 대조한다. 미확인 컷은 승인에서 뺀다.

**강의 대조**  02:10–02:29  ·  영어 자동 자막 일몰의 작은 광원은 밝은 부분이 잘려도 허용할 수 있다. 02:15 전후 자막을 이어 읽어 모든 클리핑이 문제라는 오독을 피한다. 채널별 손실 원리를 darktable 문서와 대조했다.

[Adobe](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/image-tone-color.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/utility-modules/darkroom/clipping.md) · [YouTube](https://www.youtube.com/watch?v=hTF2EV83uTo&t=130s)

## 15 기기별 내보내기

보관용과 모바일용, 인쇄용을 구분한다.

1. 필름 스트립 선택 수를 확인하고 TIFF는 Lightroom에서 먼저 현상 출력한다.
2. 승인 JPEG는 EDITED FULL SIZE에 바이트 그대로 복사하고 해시를 비교한다.
3. EDITED WEB SIZE는 sRGB JPEG 긴 변 2500px, 비율 유지 반올림, 작은 사진은 확대 보류.

**검수**  인쇄소 ICC와 요구 ppi를 확인한다. 모바일은 GPS와 방향, 실제 기기 표시를 점검한다.

**강의 대조**  05:16–05:31  ·  영어 자동 자막 웹용 sRGB를 선택하며 예시에서는 크기를 바꾸지 않는다. 2500px은 로컬 납품 기준이다. Drive 공유와 QR 배포는 별도 승인 후 진행한다. 선택 범위와 출력 원리를 darktable 문서와 대조했다.

[Adobe](https://helpx.adobe.com/lightroom-classic/desktop/export-photos/export-files-disk-or-cd.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/utility-modules/shared/export.md) · [YouTube](https://www.youtube.com/watch?v=5PGtiQkGO2I&t=316s)

## 관련 절차

[수동 마스크](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/docs/TRAVEL_MANUAL_MASK_KO.md) · [경계](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/docs/TRAVEL_MASK_EDGES_KO.md) · [색감](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/docs/TRAVEL_COLOR_GRADE_KO.md) · [노이즈](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/docs/TRAVEL_NOISE_DETAIL_KO.md)
