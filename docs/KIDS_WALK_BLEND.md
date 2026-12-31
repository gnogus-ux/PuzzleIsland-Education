# 걷기와 뛰기, 감속과 물건 집기

## 원문과 관찰
- [Foot Planting](https://www.youtube.com/watch?v=A10MgLh0PH0&t=485s) 485·1202·1873초. 나란히 놓인 전신과 뼈대, 노드 연결, 발 주변 제어선을 확인했다. 화면에 표시된 가이드는 접지 오차 측정값이 아니다.
- [Walking/Running Transition](https://www.youtube.com/watch?v=ncuL5ggzPAY&t=3s) 3·7·12초. 상체가 낮은 자세, 팔이 벌어지고 보폭이 커진 자세, 다시 발이 가까워진 자세를 비교했다. 제작법 설명이 없는 동작 예시로 분류했다.
- [Krita 보행 작화](https://www.youtube.com/watch?v=oVQ6k7iTDPk&t=128s) 128·318·495초. 자세 표와 고양이 전신, 다리와 발의 겹친 선을 확인했다. 강좌별 프로그램 빌드는 미확인이다.
- Godot 4.4 공식 [AnimationTree](https://docs.godotengine.org/en/4.4/tutorials/animation/animation_tree.html), [상태 전환](https://docs.godotengine.org/en/4.4/classes/class_animationnodestatemachinetransition.html), [1차원 혼합](https://docs.godotengine.org/en/4.4/classes/class_animationnodeblendspace1d.html)과 같은 버전 [전환 시간 원문](https://github.com/godotengine/godot/blob/4c311cbee68c0b66ff8ebb8b0defdd9979dd2a41/scene/animation/animation_node_state_machine.cpp), [혼합 위치와 동기화](https://github.com/godotengine/godot/blob/4c311cbee68c0b66ff8ebb8b0defdd9979dd2a41/scene/animation/animation_blend_space_1d.cpp)를 대조했다. 프로젝트 시험은 독자적인 SVG 시간 함수와 [두 마디 IK](KIDS_TWO_BONE_IK.md)를 사용했다.

## 재현 절차
1. 편도 16걸음, 첫걸음 540ms에서 중간 230ms까지 단축하고 마지막 550ms로 감속한다. 5.60초에 정지, 6.38초에 물건 접촉, 7.02초부터 방향 전환, 8초부터 돌아와 14.05초에 종료한다. 정면 캐릭터가 옆으로 이동하며 고개와 이동 방향을 바꾸는 방식이다. 완전한 측면 보행과 180도 몸통 회전은 포함하지 않는다.
2. 몸통의 이동과 발의 착지점을 분리한다. 양발이 끝에 함께 도달하도록 마지막 착지 위치를 정한다. 지지 발은 놀이 좌표에 고정하고 반대 발은 완만한 곡선으로 들어 옮긴다. 달리기는 걸음 경계에서 양발을 들어 실제 공중 구간을 만든다.
3. 발 위치를 먼저 정하고 몸통 기울기와 높이를 섞은 뒤 IK로 다리를 푼다. 공의 중심에 날개를 접으면 관절 방향이 급변할 수 있어 공 외곽을 따라 목표를 이동하고 양쪽이 잡는 시간을 겹친다.
4. 첫 검사에서 발이 22단위 밀리고 한 관절이 1ms에 82.24단위 급변했다. 수정 후 0~14050ms 정수 표본에서 연속 접지 발목 이동과 목표 오차는 0, 관절점 최대 이동은 1ms에 0.624단위였다. 집은 뒤 가장 가까운 날개 끝과 목표 거리의 최대 편차는 약 0.021단위였다. 렌더링 성능 실측과 구분한다.
5. 착지음은 걸음 경계에서 실제 공중 구간이 끝날 때까지 기다린다. 시각 탐색 중에는 소리를 내지 않고 재생 프레임이 여러 소리를 건너뛰면 마지막 음만 재생한다. Chrome PC에서 일시정지와 재개 포함 완주 시 발소리 32회, 공 집기 1회였다. 30·60·120Hz 가상 구간별 이벤트 합계는 각각 33건이었다.
6. 합성음 48kHz 표본을 두 발소리와 집기 순서로 청취했다. 낮은 짧은 두 음 뒤 높은 상승음으로 구분됐다. 피크 0.071. 음악은 추가하지 않았다. 음악과 단어가 있는 장면에서는 발소리를 낮추고 재검수한다. 실제 단말, 반복 피로도, 아동 이해도는 미확인이다.

## 기존 앱 영상 표본 재분류
이전 6초 화면 관찰과 초별 혼합 RMS 중앙값(dBFS)이다. 앱의 실제 보행 알고리즘이나 개별 음향은 판별할 수 없다.

영상 | 관찰 | 적용 가설 | 혼합음
---|---|---|---
[코코비 Baby Care 2 50–56](https://www.youtube.com/watch?v=wuvH6h5q5KQ&t=50s) | 같은 자리에 있는 여러 얼굴의 표정 변화 | 표정과 발 접촉 주기를 분리 | -29 / -20 / -25 / -30 / -23 / -21
[BabyBus 45–51](https://www.youtube.com/watch?v=DyV4TPPhpfY&t=45s) | 칸은 고정되고 도구 위치가 달라짐 | 소품을 잡는 순간만 접촉음 | -28 / -28 / -24 / -23 / -28 / -21
[Sago Mini World 22–28](https://www.youtube.com/watch?v=ZoXssejuMx0&t=22s) | 풍선 크기와 토끼 표정이 함께 변함 | 보상 뒤 정지 자세를 유지 | -25 / -21 / -20 / -27 / -22 / -18
[Pok Pok 95–101](https://www.youtube.com/watch?v=-Sdb_ohErJA&t=95s) | 거리 화면의 구도가 이동 | 배경 이동과 발 이동 좌표 분리 | -69 / -45 / -56 / -58 / -58 / -60
[Petting Zoo 12–18](https://www.youtube.com/watch?v=L96Yj4xH6YI&t=12s) | 토끼가 기울어진 자세에서 중앙으로 복귀 | 기울기 뒤 접지 위치 점검 | -28 / -29 / -25 / -32 / -33 / -32
[Bimi Boo 90–96](https://www.youtube.com/watch?v=2VzBgrZzdSU&t=90s) | 배경이 어두워지고 풍선 바구니 등장 | 보상과 이동 중복 방지 | -26 / -25 / -26 / -21 / -22 / -19
[Duolingo ABC 125–131](https://www.youtube.com/watch?v=X4oMcWgaHDc&t=125s) | 책이 흩어지며 화면 밝기가 변함 | 소품 효과음 개수 제한 | -35 / -31 / -28 / -21 / -19 / -18
[Khan Academy Kids 50–56](https://www.youtube.com/watch?v=e70gilryUik&t=50s) | 꽃이 화분 가까이 이동 | 집기 직전 감속 | -22 / -25 / -36 / -32 / -23 / -23

- [날개 자세 수정과 회전](KIDS_TURNAROUND.md)
