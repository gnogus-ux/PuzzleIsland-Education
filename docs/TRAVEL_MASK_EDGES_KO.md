# 복잡한 배경에서 인물 마스크 다듬기

2026-12-30 · [교육 목록](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/README.md)

## 1. 보정 대상 구분

인물만 밝힐지, 배경만 어둡게 할지 먼저 정한다. 배경 교체나 사람 삭제로 범위를 넓히지 않는다. 확실한 인물과 배경, 판정이 어려운 경계를 나눈다. 어깨 안쪽과 바깥쪽에서 각각 기준점을 찾는다.

머리카락 사이와 투명한 렌즈는 한 덩어리로 칠하지 않는다.

## 2. 단체 사진

Lightroom Classic 15.4.1의 마스크에서 사람을 선택하고 원하는 한 명의 겹쳐 보기를 확인한다. 옆 사람의 얼굴이나 손이 섞이면 빼기 브러시로 지운다. 누락된 옷과 손은 추가 브러시로 보완한다.

자동 선택이 실패하면 확인 가능한 영역부터 수동으로 선택한다.

## 3. 배경과 틈새

배경 선택 후 팔과 몸 사이, 두 사람의 어깨 사이, 난간과 나뭇가지 주변을 확대한다. 배경 마스크에서 잘못 포함된 인물을 뺀다. 빠진 배경만 추가한다. 그늘에만 효과가 필요하면 광도 범위와 교차한다.

배경 효과를 껐다 켰을 때 얼굴과 옷의 밝기가 함께 바뀌면 선택 범위를 줄인다.

## 4. 잔머리

Photoshop 27.8에서 피사체를 선택하고 선택 및 마스크의 머리카락 다듬기를 시험한다. 가장자리 다듬기 브러시는 배경과 머리카락이 섞인 좁은 부분만 지나간다. 결과를 레이어 마스크로 남긴다.

머리카락이 뭉치거나 귀가 깎이면 전체 가장자리 이동을 되돌리고 해당 부분만 수정한다.

## 5. 안경과 렌즈

안경테와 다리, 렌즈 뒤의 눈과 피부, 렌즈를 통해 보이는 배경을 각각 구분한다. 단단한 테는 작은 브러시로 보호한다. 배경이 실제로 비친 부분에만 효과를 약하게 적용하고 반사는 남긴다.

렌즈 너머가 불확실하면 그대로 둔다. 반사 제거와 눈 수정은 별도 요청이 필요하다.

## 6. 색 번짐 진단

흰 바탕과 검은 바탕을 번갈아 보고 마지막에는 실제 배경 위에서 확인한다. 윤곽 밖의 띠와 머리카락 안쪽에 남은 배경색을 구별한다. 마스크를 줄여도 색만 남으면 윤곽 수정은 멈춘다.

경계를 안쪽으로 계속 밀어 색을 없애면 잔머리와 실루엣을 잃는다.

## 7. 기존 도구 활용

Memento 64의 과거 작업은 외부에서 구한 인물 영역을 브러시 획으로 기록했다. Lightroom의 사람 선택과 구분한다. 현재 마스크의 방향과 위치를 확인한다. 회전·자르기가 달라졌다면 예전 획을 다른 사진에 복사하지 않는다.

새 자동 선택은 미검증이다. 기존 플러그인 작업을 그대로 다시 실행하지 않는다.

## 8. 최종 검수

겹쳐 보기를 끄고 같은 배율에서 전후를 비교한다. 100%로 잔머리, 안경, 손가락, 인접 인물을 살핀다. 전체 화면에서 인물이 오려 붙인 듯 떠 보이면 경계와 보정 강도를 따로 점검한다. 기존 편집용의 이전 설정을 보존한다.

이번 학습에서 개인 사진은 수정하지 않았다. 새 마스크의 정확도는 실제 사진에서 별도로 확인해야 한다.

## 자료 대조와 적용 한계

- [Adobe · 라이트룸 마스크](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/masking.html)
- [Adobe · 머리카락 다듬기](https://helpx.adobe.com/uk/photoshop/desktop/make-selections/automatic-color-based-selections/make-improved-hair-selections.html)
- [GitHub · PyMatting](https://github.com/pymatting/pymatting/blob/6d5c4a6bed0e5672abac0bad078e594423ffe4fd/pymatting/util/util.py)
- [YouTube · 03:22](https://www.youtube.com/watch?v=sP1YR8ryzYk&t=202s)
- [YouTube · 04:01](https://www.youtube.com/watch?v=sP1YR8ryzYk&t=241s)
- [피부색 보호](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/docs/TRAVEL_SKIN_LIGHT_KO.md)
- [레이어 검수](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/docs/PORTRAIT_DODGE_BURN_KO.md)

How to Select Subjects and Refine Edges in Photoshop의 영어 자동 자막 03:22~03:38과 04:01~04:32를 발췌했다. 03:29의 경계 개선 발언은 뒤의 과도한 이동 경고와 함께 해석했다. 04:14~04:19에는 자동 다듬기의 오류와 수동 보완이 언급된다. 자막의 red를 피부 홍조 또는 특정 마스크 표시라고 단정하지 않았다. 화면과 영상 전체는 검토하지 않았다.

Adobe에서 Lightroom의 마스크 빼기와 Photoshop의 Refine Hair 진입 경로를 확인했다. PyMatting의 split_trimap은 전경과 배경에 해당하지 않는 영역을 미확정으로 분류한다. 이 개념을 검수 절차에 응용했다. Adobe의 내부 알고리즘을 설명하는 근거는 아니다. 안경과 단체 사진 절차는 적용 제안이다.

PC 설치 파일과 기존 브러시 생성 코드를 확인했다. 새 패키지 설치, 플러그인 실행, Photoshop 자동 선택 실기는 수행하지 않았다.
