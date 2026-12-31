# 캐릭터에게 공 보내기 실험

## 관찰과 적용 범위
기존 8개 플레이 영상 기록을 상호작용 관점에서 다시 분류했다. 표본은 각 6초, 수치는 초별 혼합 RMS 중앙값(dBFS)이다. 게임별 마찰계수·입력 원인·음악과 충돌음 종류를 이 자료로 판정할 수 없다. 이번 직접 청취는 새로 합성한 시험음 두 개에 한정했다.

영상 | 관찰 | 적용 가설 | 혼합음
---|---|---|---
[코코비 Baby Care 2 50–56](https://www.youtube.com/watch?v=wuvH6h5q5KQ&t=50s) | 같은 자리에 있는 여러 얼굴의 표정 변화 | 개별 접촉에만 반응 | -29 / -20 / -25 / -30 / -23 / -21
[BabyBus 45–51](https://www.youtube.com/watch?v=DyV4TPPhpfY&t=45s) | 칸은 고정되고 도구 위치가 달라짐 | 잡은 위치와 도구 중심 간격 유지 | -28 / -28 / -24 / -23 / -28 / -21
[Sago Mini World 22–28](https://www.youtube.com/watch?v=ZoXssejuMx0&t=22s) | 풍선 크기와 토끼 표정이 함께 변함 | 터짐과 튕김을 구분 | -25 / -21 / -20 / -27 / -22 / -18
[Pok Pok 95–101](https://www.youtube.com/watch?v=-Sdb_ohErJA&t=95s) | 거리 화면의 구도가 이동 | 드래그와 카메라 이동 분리 | -69 / -45 / -56 / -58 / -58 / -60
[Petting Zoo 12–18](https://www.youtube.com/watch?v=L96Yj4xH6YI&t=12s) | 토끼가 기울어진 자세에서 중앙으로 복귀 | 접지점 고정 후 복귀 | -28 / -29 / -25 / -32 / -33 / -32
[Bimi Boo 90–96](https://www.youtube.com/watch?v=2VzBgrZzdSU&t=90s) | 배경이 어두워지고 풍선 바구니 등장 | 수집 연출 중 중복 판정 차단 | -26 / -25 / -26 / -21 / -22 / -19
[Duolingo ABC 125–131](https://www.youtube.com/watch?v=X4oMcWgaHDc&t=125s) | 책이 흩어지며 화면 밝기가 변함 | 한꺼번에 울리는 소리 수 제한 | -35 / -31 / -28 / -21 / -19 / -18
[Khan Academy Kids 50–56](https://www.youtube.com/watch?v=e70gilryUik&t=50s) | 꽃이 화분 가까이 이동 | 놓는 위치 허용 범위 확대 | -22 / -25 / -36 / -32 / -23 / -23

## 강좌에서 확인한 화면
- [Different Weights](https://www.youtube.com/watch?v=XukpW0HEOHw&t=2s) 2·6·9초. 세 공 중 노란 공의 높이 차이가 크다. 색만으로 질량을 추정할 수 없다.
- [Bouncing ball](https://www.youtube.com/watch?v=oJvGHbUHYWU&t=37s) 37·93·144초. 앞 두 화면에서 포물선과 바닥 접점, 간격이 좁아지는 궤적을 확인했다. 144초 화면에는 궤적이 보이지 않았다.
- [Maya Lesson 14](https://www.youtube.com/watch?v=e9X-KMgPMDY&t=105s) 105·262·408초. 공 세 개와 타임라인, 선택한 공의 확대, 서로 다른 높이가 보였다. 키 설정값과 강좌 프로그램 버전은 미확인이다.

## 구현 원문 대조
[Box2D 3.1.1 충돌 처리](https://github.com/erincatto/box2d/blob/8c661469c9507d3ad6fbd2fea3f1aa71669c2fe3/src/contact_solver.c), [스텝](https://github.com/erincatto/box2d/blob/8c661469c9507d3ad6fbd2fea3f1aa71669c2fe3/src/world.c), [반발 임계값](https://github.com/erincatto/box2d/blob/8c661469c9507d3ad6fbd2fea3f1aa71669c2fe3/src/types.c), [공식 설명](https://box2d.org/documentation/md_simulation.html), [MDN 포인터 캡처](https://developer.mozilla.org/en-US/docs/Web/API/Element/setPointerCapture)를 대조했다. 별도 엔진 도입 없이 Canvas와 Pointer Events로 실험했다.

## 상태와 재현
1. 공을 잡을 때 중심과 손가락의 차이를 보존한다. 이동 중 포인터 하나만 추적한다. 놓으면 마지막 이동 속도를 제한해 던진다. 90ms 넘게 멈춘 후 놓으면 초기 속도는 0이다. 취소하면 초기화한다.
2. 밀기 버튼은 고정 충격량 940을 질량 1 또는 2로 나눈다. 직접 던질 때는 손의 속도를 사용한다. 자유 낙하 가속도는 동일하다. 높이가 달라지는 것은 반발계수 차이다.
3. 900×400 좌표, 1/120초 간격에서 동일한 245단위 낙하로 반발계수 0.22와 0.70의 첫 반등이 각각 약 11과 119였다. 화면상 질량별 색과 음색도 다르므로 순수한 지각 비교 실험은 아니다.
4. 캐릭터 접촉은 한 시도 한 번이다. 옆에서 진입할 때만 검사하던 조건을 위에서 떨어지는 경우까지 확대했다. 사각 영역 판정이라 윤곽과 완전히 일치하지 않는다.
5. 충돌 속도 95 미만과 80ms 이내 재충돌은 음을 생략한다. Web Audio 감쇠음을 360 또는 175Hz에서 86Hz로 내렸다. 48kHz 오프라인 렌더 두 표본을 청취했다. 첫 소리는 높고 짧으며 둘째는 낮고 둔하다. 피크 0.095와 0.071로 동일 음량 비교는 아니다. 배경음악은 넣지 않았다. 음악·발음이 함께 나올 때의 마스킹은 미검증이다.
6. Chrome 159.0.8154.113에서 30·60·120Hz 가상 시각으로 각각 2초 재생했다. 두 질량에서 접촉 각 1회, 최종 x는 각각 278.61과 496.44로 조건별 동일했다. 마우스 던지기와 수직 낙하 반응, 음소거를 확인했다. 실제 터치 기기와 아동 반응은 미검증이다.

- [옆으로 튀는 공의 타이밍](KIDS_BALL_ARCS.md)
