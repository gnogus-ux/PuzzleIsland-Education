# 가족 여행사진 28–33차 · 주인공 중심 보정

2026-12-30 · [피그마 학습판](https://www.figma.com/design/bUwuwwWRTNbA2d7eKFeErP?node-id=20-2) · [27차 주인공 기준](TRAVEL_GLARE_27_KO.md)

Lightroom Classic 15.4.1과 Photoshop 27.8 설치본 및 기존 Memento 플러그인 출력 기록을 확인했다. 기존 편집용 한 장에서 이전 설정과 마스크를 보존한다. 기념사진의 일행을 포함해 주인공을 먼저 정한다. 정상 초점은 필요한 색과 밝기만 다듬고 약한 초점 이탈은 선택적으로 보정한다. 뒤쪽 행인과 의도적인 아웃포커싱은 초점 평가와 복원에서 제외한다.

아래는 수동 적용 제안이다. 각 절의 YouTube 링크부터 기재한 시각까지 영어 자동 자막을 확인했다. 강의 화면의 설정값과 앱 버전은 추정하지 않았다. GitHub darktable 문서는 고정 커밋의 원리를 대조하는 용도다. 조작은 Adobe 문서를 기준으로 한다.

## 28차 주인공의 미세한 흐림

속눈썹과 안경테가 함께 흐린지 살핀다.

1. 안경테와 옷깃의 번짐 방향이 같은지 확인한다. 렌즈 반사는 별도 판정한다.
2. Photoshop에서 스마트 오브젝트로 변환하고 고급 선명 효과를 연다.
3. 방향성 잔상이 확인될 때만 Motion Blur의 각도를 맞춘다. 방향을 추측하지 않는다.
4. 방향 없는 약한 흐림은 Lens Blur로 비교한다. 필터 마스크는 주인공에 한정한다.
5. 정상 초점은 기본값을 유지한다. 윤곽이 겹치거나 눈의 형태가 달라지면 취소한다.

**강의 관찰과 해석** 00:10–00:32 영어 자동 자막 필요한 경우에만 선명화를 적용하고 과도한 사용을 경계한다. 각도와 복구 가능성은 이 강의 구간에서 확인되지 않았다.

**원문 대조** 경계 대비 상승은 선명하게 보이게 한다. 잃은 정보를 입증하지는 않는다.

**기존 출력 관찰** 흐린 얼굴은 출력 강도를 높여도 눈 윤곽이 분리되지 않았다. 인접 컷을 확인한다.

[Adobe](https://helpx.adobe.com/id_en/photoshop/desktop/effects-filters/smart-filters/sharpen-controls-with-smart-sharpen.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/processing-modules/sharpen.md) · [YouTube](https://www.youtube.com/watch?v=ejaqdJYggSE&t=10s)

## 29차 직사광 얼굴의 명암

얼굴의 밝은 볼과 안경 그림자를 따로 다룬다.

1. 얼굴 피부 마스크에서 눈과 안경테를 제외한다. RGB 경고와 밝은 볼의 결을 확인한다.
2. 밝기 범위와 교차해 밝은 쪽만 하이라이트를 낮춘다.
3. 별도 마스크로 그늘진 볼을 선택해 어두운 영역을 조금 올린다.
4. 자동 선택 실패 시 낮은 흐름의 브러시로 양쪽을 따로 칠하고 겹침을 확인한다.
5. 코 그림자를 없애지 않는다. 흰 부분이 회색으로만 변하면 추가 감광을 멈춘다.

**강의 관찰과 해석** 03:34–03:51 영어 자동 자막 얼굴 피부와 홍채·동공을 별개 마스크로 만든다. 자동 자막 IRS는 눈 선택 문맥상 Iris로 해석한다. 안경테는 별도 확인한다.

**원문 대조** 밝기값만으로는 위치를 구분할 수 없어 얼굴 영역과 교차한다.

**기존 출력 관찰** 직사광 예시에서 볼의 밝은 부분과 안경 그림자가 인접했다. 전역 조정은 보류한다.

[Adobe](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/masking.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/darkroom/masking-and-blending/masks/parametric.md) · [YouTube](https://www.youtube.com/watch?v=0oROa772Cf8&t=214s)

## 30차 역광 인물의 피부색

노출을 먼저 맞춘 뒤 얼굴의 색을 비교한다.

1. 같은 장소와 조명의 기준 컷을 고른다. 서로 다른 사람의 피부색을 같게 만들지 않는다.
2. 인물별 얼굴 피부를 선택하고 가장 어두운 쪽부터 국소 노출을 올린다.
3. 노출 조절 후에도 푸른 기가 남을 때만 마스크 색온도를 따뜻한 쪽으로 조절한다.
4. 붉은 기는 피부만 좁혀 조금 줄인다. 입술과 볼의 자연스러운 색은 보호한다.
5. 뒤쪽 하늘 밝기와 머리카락 경계를 전후 대조한다. 밝은 띠가 생기면 마스크를 줄인다.

**강의 관찰과 해석** 02:06–02:26 영어 자동 자막 얼굴 한쪽을 중심으로 선택 영역을 조절하고 노출을 소폭 올린다. 이 사례는 전 인물에 동일한 노출값을 쓰는 근거가 아니다.

**원문 대조** 브러시와 그레이디언트의 경계를 조절해 빛의 방향을 유지한다.

**기존 출력 관찰** 역광 단체 컷의 눈 주변 그늘은 출력 선명화로 해소되지 않았다.

[Adobe](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/masking.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/darkroom/masking-and-blending/masks/drawn.md) · [YouTube](https://www.youtube.com/watch?v=0oROa772Cf8&t=126s)

## 31차 수면과 잔머리 분리

인물 컷과 바다 자체가 주제인 풍경 컷을 구분한다.

1. 인물 컷은 머리카락 안쪽만 작은 브러시로 고른다. 뒤쪽 물결과 하늘은 제외한다.
2. 마스크의 선명도를 조금 높이고 흐린 배경과 겹치는 가는 털은 그대로 둔다.
3. 풍경 컷은 등대나 능선의 선택을 별도로 만든다. 수면 반짝임을 선택에서 뺀다.
4. 세부 패널 마스킹은 강한 물결도 통과시킬 수 있다. 위치 마스크를 함께 확인한다.
5. 하늘의 입자, 수면의 흰 점, 머리카락의 밝은 테가 늘면 강도를 낮춘다.

**강의 관찰과 해석** 04:28–04:45 영어 자동 자막 마스킹을 높이면 평탄한 영역의 선명화가 줄어든다. 이 슬라이더가 주인공을 식별하거나 아웃포커싱을 구분하지는 않는다.

**원문 대조** 직접 그린 마스크로 위치를 제한하고 페더로 경계 폭을 다룬다.

**기존 출력 관찰** 풍경 표본의 가로 밝기 차이는 끔 5.20, 낮음 6.55, 표준 7.49였다.

[Adobe](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/masking.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/darkroom/masking-and-blending/masks/drawn.md) · [YouTube](https://www.youtube.com/watch?v=R0n5eOAajJ0&t=268s)

## 32차 피부 결과 노이즈

볼의 입자와 눈썹의 실제 결을 동시에 확인한다.

1. 같은 배율의 볼과 눈썹을 정하고 색 얼룩과 밝기 입자를 구분한다.
2. TIFF 편집본은 세부 패널에서 수동 색상 노이즈 감소부터 비교한다.
3. 밝기 노이즈 감소는 조금씩 올린다. 눈썹이 뭉치면 이전 값으로 돌아간다.
4. 한 얼굴만 거칠면 전역 강화를 멈추고 피부 마스크의 노이즈 조절을 비교한다.
5. 속눈썹, 피부 결, 주름을 보존한다. 작은 출력에서도 피부가 밀랍처럼 보이면 되돌린다.

**강의 관찰과 해석** 05:16–05:52 영어 자동 자막 AI 처리와 수동 조절을 구분하고 밝기 슬라이더를 설명한다. 밝은 픽셀만 처리한다는 설명은 부정확하다. Adobe 기준은 휘도 성분의 잡음이다.

**원문 대조** 센서별 잡음 특성이 달라 다른 카메라의 값을 일괄 복사하지 않는다.

**기존 출력 관찰** 실내 인물의 출력 강도를 높이면 눈매와 함께 볼 입자도 강조됐다.

[Adobe](https://helpx.adobe.com/ie/lightroom-classic/desktop/process-and-develop-photos/retouch-photos.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/processing-modules/denoise-profiled.md) · [YouTube](https://www.youtube.com/watch?v=R0n5eOAajJ0&t=316s)

## 33차 사진별 강도 판별

자동 비교는 검수 순서를 정하는 데 사용한다.

1. 주인공을 지정한다. 얼굴이 작거나 가려졌거나 선택이 불확실하면 수동 검수로 보낸다.
2. 같은 조명과 배율의 참조 컷을 고른다. 얼굴과 배경의 측정 영역을 분리한다.
3. 눈 윤곽이 충분하면 유지한다. 약한 흐림은 낮은 강도로 비교하고 심한 흐림은 보류한다.
4. 두 출력의 같은 영역에서 가로 이웃 픽셀의 절대 밝기 차이를 평균해 변화를 기록한다.
5. 수치만 늘고 눈매가 나아지지 않거나 피부 입자가 늘면 채택하지 않는다.

**강의 관찰과 해석** 02:56–03:15 영어 자동 자막 왼쪽은 기준 사진이고 오른쪽은 실제 조정하는 사진이다. 참조 보기는 자동 판정기가 아니다. 비교 규칙은 이번 과정의 제안이다.

**원문 대조** 밝기와 채널별 잘림을 구분한다. 밝기 차이 평균은 별도 보조 지표다.

**기존 출력 관찰** 6개 영역에서 표준의 수치가 모두 증가했다. 증가만으로 채택하면 심한 흐림도 통과한다.

[Adobe](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/develop-module-tools.html) · [GitHub](https://github.com/darktable-org/dtdocs/blob/3db66272dbed9e540514b0a8fdf117df12d749a8/content/module-reference/utility-modules/darkroom/clipping.md) · [YouTube](https://www.youtube.com/watch?v=-JaOmo9bq-A&t=176s)

## 검증 범위

기존 Lightroom sRGB JPEG 긴 변 2500px, 품질 0.91의 6장 × 3조건을 다시 열었다. 동일 위치 300×184 픽셀을 1:1로 대조했다. 아래는 회색조에서 행 경계를 제외한 가로 인접 픽셀 밝기 차의 절댓값 평균이다. 서로 다른 사진 간의 순위나 원본 초점 점수로 사용할 수 없다.

|표본|끔|낮음|표준|
|---|---:|---:|---:|
|역광 단체|9.74|10.58|11.18|
|안경|5.62|6.19|6.60|
|실내|3.22|3.53|3.78|
|수면과 능선|5.20|6.55|7.49|
|직사광|9.91|10.87|11.56|
|심한 흐림|1.18|1.24|1.29|

표준에서 모두 증가했으나 심한 흐림은 여전히 눈매가 분리되지 않았다. 수면과 능선 표본은 약 44% 증가해 반짝임도 강조됐다. 수치 증가만으로 강도를 정하는 규칙은 채택하지 않는다. 이번에는 새 현상·복원·마스크 적용을 하지 않았다. 인물 자동 분리와 강도 자동 판별 정확도는 미검증이다.
