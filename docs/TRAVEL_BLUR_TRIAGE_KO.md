# 흔들림과 초점 흐림 진단

2026-12-30 · Windows · Lightroom Classic 15.4.1 · Photoshop 27.8 · [교육 목록](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/README.md)

## 1. 비교할 세 곳

기존 편집용을 100%로 열고 눈썹이나 안경테, 머리카락, 같은 거리의 정지 물체를 비교한다. 현재 선명 효과와 노이즈 감소를 미리보기에서 잠시 끄고 원래 흐림과 보정 때문에 생긴 손실을 구분한다.

현재 설정을 기록하고 비교 뒤 되돌린다. 축소 미리보기만으로 원인을 단정하지 않는다.

## 2. 방향성 흔들림

서로 다른 방향의 윤곽 여러 곳에 같은 방향의 꼬리나 이중선이 보이는지 살핀다. 정지 물체도 비슷하게 끌렸다면 카메라 흔들림을 의심한다. 한 사람만 번졌다면 피사체 움직임을 먼저 살핀다.

각도가 불분명하거나 흔들림이 여러 방향이면 단일 각도를 추측하지 않는다.

## 3. 초점 이탈

한 방향 잔상 없이 윤곽이 고르게 퍼졌다면 앞뒤에 더 선명한 물체가 있는지 확인한다. 눈보다 배경에 초점이 맞은 사진은 눈에 남아 있는 경계만 다듬는다. 배경은 추가로 선명하게 하지 않는다.

안경테가 선명하다고 눈동자의 세부까지 남아 있다는 뜻은 아니다.

## 4. 질감 손실

얼굴 외곽은 또렷한데 볼과 머리카락 안쪽만 매끈하면 기존 광도 노이즈 감소부터 비교한다. Lightroom Classic 15.4.1에서 이전 설정을 보존하고 광도를 낮춘 시험 상태와 비교한다.

입자만 늘고 피부 결이 돌아오지 않으면 이전 값으로 복귀한다.

## 5. 스마트 선명 효과

Photoshop 27.8에서 복구 가능한 스마트 오브젝트에 Smart Sharpen을 시험한다. 방향이 분명한 약한 잔상에는 Motion Blur를 쓴다. Lens Blur는 경계 선명화 비교용으로만 본다.

Lens Blur를 초점 복구나 손떨림 자동 감지로 해석하지 않는다.

## 6. 작은 영역부터

한 번에 한 항목만 바꾼다. 경계 폭에 맞는 작은 반경부터 시작하고 강도를 비교한다. 스마트 필터 마스크로 눈썹과 옷감 등 남아 있는 질감에만 적용한다. 피부 전체와 흐린 배경은 보호한다.

안경테 이중선, 밝은 띠, 거친 모공 중 하나라도 생기면 강도를 줄이거나 취소한다.

## 7. 복원 한계

PC에서 CodeFormer와 RealESRGAN 가중치 파일을 확인했다. 파일 존재와 실행 검증은 구분한다. 눈매와 머리카락을 새로 추정한 결과는 별도 후보로 분류한다. 생성 복원은 요청과 인물 보존 조건을 확인한다.

사라진 세부를 실제 모습으로 확정하지 않는다. 가족사진의 표정과 특징을 최우선으로 보호한다.

## 8. 채택 기준

같은 위치와 배율에서 효과를 켜고 끈다. 전체 보기에서 인물과 배경의 균형을 재확인한다. 개선이 불분명하면 저장하지 않는다. 적용 시 입력과 설정, 수정 영역, 보류 이유를 기록한다.

이번 학습은 자료와 설치 상태 확인까지다. 새 필터와 모델을 실행하지 않았다.

## 근거와 적용 한계

- [Adobe · Smart Sharpen](https://helpx.adobe.com/id_en/photoshop/desktop/effects-filters/smart-filters/sharpen-controls-with-smart-sharpen.html)
- [GitHub · Restormer](https://raw.githubusercontent.com/swz30/Restormer/main/README.md)
- [강의 · 03:15](https://www.youtube.com/watch?v=ejaqdJYggSE&t=195s)
- [흔들림 매뉴얼](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/docs/PHOTOSHOP_MOTION_BLUR_REDUCTION.md)
- [질감 복원 기준](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/docs/PHOTO_TEXTURE_RESTORATION_KO.md)
- [노이즈와 선명도](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/docs/TRAVEL_NOISE_DETAIL_KO.md)
- [GitHub · CodeFormer](https://github.com/sczhou/CodeFormer)

PHOTOSHOP | Smart Sharpen 영어 자동 자막 03:15~03:53을 검토했다. 03:39~03:42의 Lens Blur와 약한 흔들림을 연결하는 표현은 Adobe의 제거 유형 설명과 다르다. 카메라나 피사체 움직임은 Motion Blur에 대응한다. Restormer의 동작 흐림과 초점 흐림 과제 구분은 진단에만 참고했다. 강의 화면은 검토하지 않았다. 기존 공용 기록에서 포토샵 미리보기 시험은 개선이 불분명해 취소됐다. 이번에 재시험한 결과가 아니다.
