# 2D 캐릭터의 관절과 날개 변형 비교

## 기존 관찰을 부위별로 다시 읽기
아래는 기존 6초 영상 표본과 혼합 RMS 초별 중앙값(dBFS)이다. 영상으로 타사 리깅 기술을 식별할 수 없다. 이번에 직접 청취한 소리는 자체 합성 착지음이다.

영상 | 관찰 | 구현 가설 | 혼합음
---|---|---|---
[코코비 Baby Care 2 50–56](https://www.youtube.com/watch?v=wuvH6h5q5KQ&t=50s) | 같은 자리에 있는 여러 얼굴의 표정 변화 | 얼굴과 몸을 각각 제어 | -29 / -20 / -25 / -30 / -23 / -21
[BabyBus 45–51](https://www.youtube.com/watch?v=DyV4TPPhpfY&t=45s) | 칸은 고정되고 도구 위치가 달라짐 | 손잡이 쪽에 회전축 배치 | -28 / -28 / -24 / -23 / -28 / -21
[Sago Mini World 22–28](https://www.youtube.com/watch?v=ZoXssejuMx0&t=22s) | 풍선 크기와 토끼 표정이 함께 변함 | 눈과 입을 머리의 자식으로 묶기 | -25 / -21 / -20 / -27 / -22 / -18
[Pok Pok 95–101](https://www.youtube.com/watch?v=-Sdb_ohErJA&t=95s) | 거리 화면의 구도가 이동 | 원경에서는 뼈대 생략 | -69 / -45 / -56 / -58 / -58 / -60
[Petting Zoo 12–18](https://www.youtube.com/watch?v=L96Yj4xH6YI&t=12s) | 토끼가 기울어진 자세에서 중앙으로 복귀 | 긴 귀와 날개에만 분산 가중치 적용 | -28 / -29 / -25 / -32 / -33 / -32
[Bimi Boo 90–96](https://www.youtube.com/watch?v=2VzBgrZzdSU&t=90s) | 배경이 어두워지고 풍선 바구니 등장 | 몸과 소품 가림 순서 점검 | -26 / -25 / -26 / -21 / -22 / -19
[Duolingo ABC 125–131](https://www.youtube.com/watch?v=X4oMcWgaHDc&t=125s) | 책이 흩어지며 화면 밝기가 변함 | 흩어지는 소품과 몸 동작 분리 | -35 / -31 / -28 / -21 / -19 / -18
[Khan Academy Kids 50–56](https://www.youtube.com/watch?v=e70gilryUik&t=50s) | 꽃이 화분 가까이 이동 | 목표에 닿을 때 부모 좌표 확인 | -22 / -25 / -36 / -32 / -23 / -23

## 제작 강좌 화면
- [Spine Weights](https://www.youtube.com/watch?v=d-YeActEi38&t=131s) 131·325·507초. 팔과 손에 겹친 색상, 격자 정점과 Direct 모드, 머리카락의 정점과 뼈를 확인했다. 색상만으로 정확한 가중치 수치는 알 수 없다.
- [Part 3 Bones](https://www.youtube.com/watch?v=hqG8otr3Flk&t=146s) 146·363·566초. 팔의 축, 전신, 연결선과 계층 설명을 살폈다. 위치만 맞추면 부모 회전도 자동으로 전달된다고 가정하지 않는다.
- [Leg meshes](https://www.youtube.com/watch?v=FI3w7_kunG0&t=83s) 83·206·322초. 부츠 경계의 삼각형, 다리 뼈 배치와 구부린 자세를 확인했다. 강좌 빌드 번호는 확인하지 못했다.

## 구현 대조
[Godot 4.4 기준 자세](https://docs.godotengine.org/en/4.4/tutorials/animation/2d_skeletons.html), [Skeleton2D와 Bone2D 원문](https://github.com/godotengine/godot/blob/4c311cbee68c0b66ff8ebb8b0defdd9979dd2a41/scene/2d/skeleton_2d.cpp), [Polygon2D 원문](https://github.com/godotengine/godot/blob/4c311cbee68c0b66ff8ebb8b0defdd9979dd2a41/scene/2d/polygon_2d.cpp), [Spine 가중치](https://esotericsoftware.com/spine-weights)와 [메시](https://esotericsoftware.com/spine-meshes)를 대조했다. 외부 런타임을 도입하지 않았다.

1. 접지 그림자는 루트 밖에 둔다. 점프 루트 밑에 발 두 개, 날개 두 개와 몸통을 두고 머리 아래 눈과 부리를 묶는다. 원화에 없는 다리 관절은 만들지 않는다.
2. 한쪽 날개에 9열×3점, 32개 삼각형을 둔다. 어깨 회전을 공통 적용하고 휘기 모드에서만 안쪽과 끝뼈의 변환을 (1−w)와 w로 섞는다. w는 길이의 25%에서 80%까지 0에서 1로 증가한다.
3. 렌더링은 외곽 정점을 통과하도록 근사한 SVG 곡선이다. 내부 삼각형은 형상 검사용이다. 텍스처를 삼각형에 매핑하지 않았다. 머리 뒤로 날개가 사라지는 첫 자세를 바깥쪽으로 수정했다.
4. 1200ms 동작을 10ms 간격으로 121번 검사했다. 두 방식과 양쪽 날개에서 삼각형 방향 반전 0건, 날개 끝 중앙점 최대 거리 21.38 설계 단위였다. 표본 사이의 변형과 실기 성능은 미확인이다.
5. 착지 775ms에 240→85Hz 감쇠음 한 번을 예약한다. 기본 꺼짐이며 슬라이더 검토 중에는 재생하지 않는다. Chrome 159.0.8154.113에서 재생 완료와 AudioContext 실행을 확인했다. 48kHz 오프라인 표본 피크 0.074, 반복 청취에서 짧은 저음으로 들렸다. 음악은 넣지 않았고 실제 스피커 동기와 발음·음악 혼합은 미검증이다.
6. 사용 권고는 작은 표시에서는 단순 관절, 크게 보여주는 인사에서는 날개 끝만 변형하는 방식이다. 아동 선호도 검증은 별도다.

- [텍스처 메시 실험](KIDS_UV_TURN.md)
