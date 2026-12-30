# 퀴즈 진행 캐릭터의 눈과 입 연기
2026-12-30 · 단일 그림 위에서 얼굴 전체를 늘리지 않는다. 눈과 입이 별도 요소인 SVG에만 시험한다. 정답은 함께 기뻐하고 오답은 다음 시도를 기다리는 자세를 목표로 한다. 아이의 해석은 미검증이다.

## 기존 영상 재검토
각 시작 시점부터 2초 간격 4장과 1초 단위 혼합음 RMS 중앙값(dBFS)을 대조했다. 직접 청취나 음악·효과음 분리 없이 표정과 소리의 인과, 무음 여부, 프레임 단위 순서를 단정하지 않는다.

표본(초) | 관찰 | 적용 가설 | 혼합음
---|---|---|---
[코코비 Baby Care 2 50–56](https://www.youtube.com/watch?v=wuvH6h5q5KQ&t=50s) | 여러 얼굴에서 눈 모양이 달라짐 | 선택한 얼굴만 변화 | -29 / -20 / -25 / -30 / -23 / -21
[BabyBus 45–51](https://www.youtube.com/watch?v=DyV4TPPhpfY&t=45s) | 도구가 이동해 얼굴이 계속 보이지 않음 | 도구와 얼굴을 분리 | -28 / -28 / -24 / -23 / -28 / -21
[Sago Mini World 22–28](https://www.youtube.com/watch?v=ZoXssejuMx0&t=22s) | 풍선 변화 전후 두 얼굴의 눈과 입이 바뀜 | 눈이 먼저 웃고 부리가 뒤따름 | -25 / -21 / -20 / -27 / -22 / -18
[Pok Pok 95–101](https://www.youtube.com/watch?v=-Sdb_ohErJA&t=95s) | 거리 전경이라 눈을 구별하기 어려움 | 작은 화면은 자세로 전달 | -69 / -45 / -56 / -58 / -58 / -60
[Petting Zoo 12–18](https://www.youtube.com/watch?v=L96Yj4xH6YI&t=12s) | 토끼 귀와 몸의 윤곽 변화가 두드러짐 | 귀 대신 날개로 보조 | -28 / -29 / -25 / -32 / -33 / -32
[Bimi Boo 90–96](https://www.youtube.com/watch?v=2VzBgrZzdSU&t=90s) | 어두워진 배경과 풍선으로 초점 이동 | 얼굴과 수집 연출을 순차 표시 | -26 / -25 / -26 / -21 / -22 / -19
[Duolingo ABC 125–131](https://www.youtube.com/watch?v=X4oMcWgaHDc&t=125s) | 책과 밝기 변화로 얼굴 추적이 어려움 | 밝기 전환 전에 표정 유지 | -35 / -31 / -28 / -21 / -19 / -18
[Khan Academy Kids 50–56](https://www.youtube.com/watch?v=e70gilryUik&t=50s) | 꽃과 화분이 중심이며 표정 판독 불가 | 목표물에 시선을 남김 | -22 / -25 / -36 / -32 / -23 / -23

## 제작 강좌와 교차 검토
- [How to animate expressive eyes!](https://www.youtube.com/watch?v=YU8J3Yes-HU&t=22s) 22·54·85초. 눈썹과 눈 곡선, 눈 크기 대비, 옆얼굴의 눈 위치를 확인했다. 감은 눈도 곡선으로 웃음을 읽게 할 수 있다는 설계 가설이다.
- [Two Ways to Animate a Blink](https://www.youtube.com/watch?v=lgqQFz9sA48&t=119s) 119·296·462초. 얼굴 축과 양눈 스케치, 겹쳐진 작화선과 채색 단계를 확인했다. 눈의 세로 축소는 손으로 그린 중간 자세를 근사하는 수준이다.
- [Animate CC 얼굴 연기](https://www.youtube.com/watch?v=2AEtnkOgN4o&t=167s) 167·413·644초. 타임라인과 눈 확대 편집, 양눈을 포함한 얼굴을 확인했다. 강좌의 정확한 키 간격과 프로그램 빌드는 미확인이다.
- [GSAP 3.15.1 소스](https://github.com/greensock/GSAP/blob/5e6c35ff8eedea12d4f229129def635277d8b0f2/src/gsap-core.js)에서 타임라인 위치 지정과 대상별 취소를 검토했다. 라이브러리 도입 없이 브라우저 [animate](https://developer.mozilla.org/en-US/docs/Web/API/Element/animate), [cancel](https://developer.mozilla.org/en-US/docs/Web/API/Animation/cancel), [transform-box](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/transform-box) 기준으로 구현했다.

## 시험과 재사용
1. 몸의 이동과 팻말을 유지한다. 눈은 180ms, 입은 100ms 늦게 시작해 260ms 동안 움직인다. 정답은 웃는 눈이 펴지고 입이 열린다. 오답은 눈을 한 번 깜빡이고 입 변화는 작게 한다. 이 시간은 시험값이다.
2. 판정음은 기존 이벤트에서 한 번만 낸다. 눈·입 키마다 소리를 추가하지 않는다. 음악은 단어 발음 중 낮추고, 음소거에서도 기호와 표정으로 구분한다. 청취 비교는 동일 음량에서 음악 켬과 끔을 나눠 진행한다.
3. 동작 줄이기는 정적 표정과 기호를 유지한다. 판정 화면 제거 시 애니메이션을 취소한다. 오답의 처진 눈썹이 질책처럼 보이는지 다음 시험에서 중립 눈썹과 비교한다.
4. PC Chrome 800×360 오프라인 터치 모의 시험에서 일반 정오답 각 2개, 동작 축소 오답 0개 애니메이션을 확인했다. 오답은 약 1.34초 뒤 선택지로, 정답은 한 차례 약 2.25초 뒤 영상으로 넘어갔다. 판정창 전체 시간과 얼굴 동작 시간은 다르다. 실기 성능, 음향 지연, 아동 감정 해석은 검증하지 않았다.

- [유아 게임 대기 동작과 터치 반응](KIDS_IDLE_INTERACTION.md)

- [날개 리깅 실험](KIDS_WING_RIG.md)
