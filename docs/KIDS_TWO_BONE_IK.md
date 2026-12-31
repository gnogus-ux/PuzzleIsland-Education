# 전신 리깅과 두 마디 역운동학

## 목적
원하는 끝 위치에서 중간 관절을 역으로 계산한다. 골반과 머리는 별도 연기값을 쓰고 양쪽 날개와 양쪽 다리는 각각 두 마디로 푼다. 전신을 한꺼번에 최적화하는 솔버나 보행 모델은 사용하지 않는다.

## 강좌의 실제 화면
- [IK Constraint Basics](https://www.youtube.com/watch?v=9DOzMk0hKWM&t=60s) 60·150·235초. 다리 축, 발 주변 제어점, 다리가 접히는 자세를 확인했다. 발의 고정 여부는 정지 화면으로 확정할 수 없다.
- [Leg and Knee](https://www.youtube.com/watch?v=WAzVsoCLZYY&t=27s) 27·67·105초. 생성 단계와 두 선분, 삼각형 모양으로 배치된 제어선을 확인했다. 선을 모두 실제 뼈로 해석하지 않는다.
- [Spine Inverse Kinematics](https://www.youtube.com/watch?v=sos36zmLFOc&t=49s) 49·123·192초. 나란히 놓인 자세와 굽은 축, 제약 설정 화면을 확인했다. 강좌별 빌드와 전체 음성은 미확인이다.

## 공식 자료와 소스
[Godot 4.4 두 뼈 제약](https://docs.godotengine.org/en/4.4/classes/class_skeletonmodification2dtwoboneik.html)과 [Unity Animation Rigging 1.2의 Target과 Hint](https://docs.unity3d.com/Packages/com.unity.animation.rigging@1.2/manual/constraints/TwoBoneIKConstraint.html)를 대조했다. Godot 4.4-stable의 [두 뼈 계산](https://github.com/godotengine/godot/blob/4c311cbee68c0b66ff8ebb8b0defdd9979dd2a41/scene/resources/2d/skeleton/skeleton_modification_2d_twoboneik.cpp)에서 각도 계산과 굽힘 방향, [CCDIK](https://github.com/godotengine/godot/blob/4c311cbee68c0b66ff8ebb8b0defdd9979dd2a41/scene/resources/2d/skeleton/skeleton_modification_2d_ccdik.cpp)와 [FABRIK](https://github.com/godotengine/godot/blob/4c311cbee68c0b66ff8ebb8b0defdd9979dd2a41/scene/resources/2d/skeleton/skeleton_modification_2d_fabrik.cpp)에서는 끝점과 목표 사이 거리 계산을 확인했다. 외부 엔진은 실행하지 않았다.

## 재사용 절차
1. 원화의 발목·어깨·머리 축을 구분한다. 발은 놀이 좌표에 고정하고 몸통이 움직인 뒤에 관절을 다시 계산한다. 숨은 윤곽을 닫고 가이드와 그림을 분리한다.
2. 시작점에서 목표까지 거리를 두 길이의 차보다 약간 크게, 합 이하로 제한한다. 목표 방향의 단위벡터와 수직벡터로 삼각형을 만든다. 중간점은 길이 A,B와 제한 거리 d에 대해 진행량 q=(A²−B²+d²)/(2d), 옆 거리 ±√max(0,A²−q²)로 구한다. 굽힘 부호를 고정한다.
3. 공 중심으로부터 반지름 23과 날개 끝 16을 더한 39만큼 물러난 곳을 목표로 둔다. 끝이 이 거리에 도달한 경우에만 접촉이다. 공의 장식 테두리는 제외한다. 공은 몸 오른쪽에 한정하고 한 포인터만 받는다.
4. 닿지 않음에서 닿음으로 바뀔 때만 소리를 낸다. 유지 중 반복하지 않는다. 490→180Hz, 약 110ms 시험음을 48kHz로 렌더해 두 번 청취했다. 가볍게 떨어지는 짧은 음이며 피크는 0.085였다. 음악은 넣지 않았다. 발음과 음악이 있는 환경에서의 균형은 미확인이다.

## 검증
PC Chrome 오프라인 SVG 시험. 공 중심 x=250~407, y=32~199 범위 정수 좌표 26544개를 검사했다. 발목 목표점 오차 0, 뼈 길이 최대 오차 8×10⁻¹⁴ 미만, 접촉 14149개였다. 이는 계산 결과이며 화면 픽셀 실측이나 성공률이 아니다. 마우스 드래그로 두 번 진입해 이벤트 두 건, 자동 시연 한 번에 한 건을 추가 확인했다. 360px 폭에서 가로 넘침이 없었다. 실제 기기 터치와 아동 반응은 미검증이다.

## 기존 8개 앱의 관찰과 적용 가설
기존 6초 영상 기록을 재분류했다. 초별 혼합 RMS 중앙값(dBFS)은 타사 충돌음이나 음악을 분리한 값이 아니다. 화면만으로 타사의 IK 사용 여부를 판단하지 않는다.

영상 | 기존 관찰 | 적용 가설 | 혼합음
---|---|---|---
[코코비 Baby Care 2 50–56](https://www.youtube.com/watch?v=wuvH6h5q5KQ&t=50s) | 같은 자리에 있는 여러 얼굴의 표정 변화 | 얼굴 표정과 도달 판정 분리 | -29 / -20 / -25 / -30 / -23 / -21
[BabyBus 45–51](https://www.youtube.com/watch?v=DyV4TPPhpfY&t=45s) | 칸은 고정되고 도구 위치가 달라짐 | 도구 끝을 목표 지점으로 설정 | -28 / -28 / -24 / -23 / -28 / -21
[Sago Mini World 22–28](https://www.youtube.com/watch?v=ZoXssejuMx0&t=22s) | 풍선 크기와 토끼 표정이 함께 변함 | 주변 소품과 손끝 거리 확인 | -25 / -21 / -20 / -27 / -22 / -18
[Pok Pok 95–101](https://www.youtube.com/watch?v=-Sdb_ohErJA&t=95s) | 거리 화면의 구도가 이동 | 카메라 좌표를 놀이 좌표로 변환 | -69 / -45 / -56 / -58 / -58 / -60
[Petting Zoo 12–18](https://www.youtube.com/watch?v=L96Yj4xH6YI&t=12s) | 토끼가 기울어진 자세에서 중앙으로 복귀 | 몸 기울기와 발 고정 분리 | -28 / -29 / -25 / -32 / -33 / -32
[Bimi Boo 90–96](https://www.youtube.com/watch?v=2VzBgrZzdSU&t=90s) | 배경이 어두워지고 풍선 바구니 등장 | 보상 중 중복 입력 방지 | -26 / -25 / -26 / -21 / -22 / -19
[Duolingo ABC 125–131](https://www.youtube.com/watch?v=X4oMcWgaHDc&t=125s) | 책이 흩어지며 화면 밝기가 변함 | 접촉음의 중복 재생 방지 | -35 / -31 / -28 / -21 / -19 / -18
[Khan Academy Kids 50–56](https://www.youtube.com/watch?v=e70gilryUik&t=50s) | 꽃이 화분 가까이 이동 | 목표물 외곽을 기준으로 접촉 | -22 / -25 / -36 / -32 / -23 / -23

- [보행 실험](KIDS_WALK_BLEND.md)
