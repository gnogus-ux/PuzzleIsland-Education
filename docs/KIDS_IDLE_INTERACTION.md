# 아동 게임에서 대기 동작과 입력 반응 분리하기
2026-12-30 · 정답을 알려 주지 않으면서 캐릭터에 생동감을 주는 실험

## 관찰 범위
기존 영상에서 각 6초 구간의 첫 장과 끝 장을 다시 비교했다. 조작 표시가 없다는 이유로 자동 재생이라고 판단하지 않는다. 시작 원인이나 실제 대기 시간은 미확인이다. 초별 수치는 기존 혼합 신호 RMS 중앙값(dBFS)이다. 직접 청취나 음악·효과 분리는 하지 않았다.

앱 표본(초) | 화면 차이 | 제안 | 혼합음
---|---|---|---
[코코비 Baby Care 2 50–56](https://www.youtube.com/watch?v=wuvH6h5q5KQ&t=50s) | 같은 자리에 있는 여러 얼굴의 표정 변화 | 한 장면에서 주연 하나만 | -29 / -20 / -25 / -30 / -23 / -21
[BabyBus 45–51](https://www.youtube.com/watch?v=DyV4TPPhpfY&t=45s) | 칸은 고정되고 도구 위치가 달라짐 | 버튼 좌표는 고정 | -28 / -28 / -24 / -23 / -28 / -21
[Sago Mini World 22–28](https://www.youtube.com/watch?v=ZoXssejuMx0&t=22s) | 풍선 크기와 토끼 표정이 함께 변함 | 아이의 행동 뒤에 큰 반응 | -25 / -21 / -20 / -27 / -22 / -18
[Pok Pok 95–101](https://www.youtube.com/watch?v=-Sdb_ohErJA&t=95s) | 거리 화면의 구도가 이동 | 선택 대기 중 배경 고정 | -69 / -45 / -56 / -58 / -58 / -60
[Petting Zoo 12–18](https://www.youtube.com/watch?v=L96Yj4xH6YI&t=12s) | 토끼가 기울어진 자세에서 중앙으로 복귀 | 접지점과 복귀 자세 지정 | -28 / -29 / -25 / -32 / -33 / -32
[Bimi Boo 90–96](https://www.youtube.com/watch?v=2VzBgrZzdSU&t=90s) | 배경이 어두워지고 풍선 바구니 등장 | 보상 동작은 대기에서 제외 | -26 / -25 / -26 / -21 / -22 / -19
[Duolingo ABC 125–131](https://www.youtube.com/watch?v=X4oMcWgaHDc&t=125s) | 책이 흩어지며 화면 밝기가 변함 | 대기 중 밝기 유지 | -35 / -31 / -28 / -21 / -19 / -18
[Khan Academy Kids 50–56](https://www.youtube.com/watch?v=e70gilryUik&t=50s) | 꽃이 화분 가까이 이동 | 시선이 정답을 미리 가리키지 않게 | -22 / -25 / -36 / -32 / -23 / -23

## 강좌와 원문
- [호흡 작화](https://www.youtube.com/watch?v=Dr4I1Xbm-8Q&t=4s) 4·11·18초. 어깨와 머리를 따로 표시한 화살표를 확인했다. 통그림의 이동을 관절 호흡으로 설명하지 않는다.
- [Cascadeur 정적 포즈](https://www.youtube.com/watch?v=Yc_7od-07vE&t=11s) 11·29·45초. 전신과 제어점, 상체 확대를 확인했다. 발 고정과 상체 이동의 분리를 검토할 수 있다. 해당 도구로 실습하지 않았다.
- [Pixel Art Class](https://www.youtube.com/watch?v=vs-ierVdE7I&t=226s) 226·559·872초. 캐릭터 두 버전, 얼굴과 몸 확대, 프레임 열을 확인했다. 축소한 실제 크기에서도 움직임이 읽히는지 확인한다. 강좌 버전과 정확한 키 간격은 미확인이다.
- MDN 예제 저장소 [입력 시작·취소](https://github.com/mdn/dom-examples/blob/482bdd4e805ba5f683d3817af531b8250d179e3f/pointerevents/Using_Pointer_Events.html), [키프레임](https://github.com/mdn/dom-examples/blob/482bdd4e805ba5f683d3817af531b8250d179e3f/web-animations-api/implicit-keyframes.html), [교체와 제거](https://github.com/mdn/dom-examples/blob/482bdd4e805ba5f683d3817af531b8250d179e3f/web-animations-api/replace-indefinite-animations.html)를 검토했다. [페이지 가시성](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API), [pointerdown](https://developer.mozilla.org/en-US/docs/Web/API/Element/pointerdown_event), [취소](https://developer.mozilla.org/en-US/docs/Web/API/Animation/cancel)를 적용했다. 대기 시간은 예제의 규정값이 아니다.

## 설계와 시험
- 자유 놀이에서는 중앙 자세에서 한 번 깜빡이고 터치한 쪽으로 눈을 돌렸다가 복귀한다. 별도 SVG에서 2.5초 후 720ms 동작을 예약했다. 오른쪽 터치로 이전 동작을 교체해 420ms 시선 반응을 시작했다. 가상의 중간 시각에서 눈 축소율 0.09와 가로 이동 2단위, 종료 처리 후 남은 동작 0개를 확인했다. 눈이 납작해지는 근사 방식이다.
- 그림 퀴즈에서는 얼굴이 분리되지 않아 두 선택지 그림을 동시에 3 CSS px 위로 움직였다 되돌린다. 터치 영역은 고정한다. 대기 중 새 소리나 음악 변화는 추가하지 않는다. 발음 재생 중에는 예약을 취소한다. 다른 유형에서는 동작을 생략한다.
- PC Chrome 800×360 터치 모의 시험에서 질문 종료 1466ms, 두 동작 시작 5967ms, 완료 6876ms였다. 다른 회차에 동작 도중 정답을 터치하자 두 건 모두 취소되고 판정이 성공했다. 처음부터 동작 축소를 설정하거나 다시 듣기를 먼저 누르면 관찰 시간 내 실행되지 않았다. 입력 후 해당 문제에서 재예약하지 않는다.
- 화면 숨김과 문제 교체 시 정리하도록 작성했다. 기기 전환 실측, 장기 반복, 아동의 집중·정답 편향, 실제 청취와 음악 균형은 미검증이다. 두 동작을 같은 화면에 겹치지 않는다.

- [공놀이 실험](KIDS_BALL_PLAY.md)
