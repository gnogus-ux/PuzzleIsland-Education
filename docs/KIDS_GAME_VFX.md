# 유아 게임의 정답 효과와 시선 이동

2026-12-30 · 목표는 아이가 무엇을 맞혔는지 먼저 볼 수 있게 하는 것이다. 아래 숫자는 시험 설정으로 연령별 최적값은 확인하지 않았다.

## 화면과 소리 대조

영상별 시작부터 6초 동안 약 2초 간격으로 화면을 확인했다. 5개는 기존 표본을 재검토했고 Petting Zoo, Bimi Boo, Duolingo ABC는 새로 표집했다. 브라우저 분석기의 약 50ms 간격 RMS 표본을 초별 중앙값으로 표시했다. 단위는 dBFS이며 바닥값은 -100이다. 내레이션·음악·효과가 섞인 영상으로 직접 청취나 음원 분리는 하지 않았다. 앱 자체 음량, 터치 시점, 효과음 종류, 인기도 원인을 추정하지 않는다.

영상 및 구간(초) | 화면 관찰 | 1초별 혼합음 | 설계 제안
---|---|---|---
[코코비 Baby Care 2 50–56](https://www.youtube.com/watch?v=wuvH6h5q5KQ&t=50s) | 여러 얼굴 중 일부 표정과 거품 변화 | -29 / -20 / -25 / -30 / -23 / -21 | 선택한 동물만 반응
[BabyBus 45–51](https://www.youtube.com/watch?v=DyV4TPPhpfY&t=45s) | 칸막이 위에서 도구가 이동 | -28 / -28 / -24 / -23 / -28 / -21 | 목적지 한 칸만 강조
[Sago Mini World 22–28](https://www.youtube.com/watch?v=ZoXssejuMx0&t=22s) | 빨간 풍선이 사라지고 주황 풍선이 커짐 | -25 / -21 / -20 / -27 / -22 / -18 | 한 번에 한 물체만 확대
[Pok Pok 95–101](https://www.youtube.com/watch?v=-Sdb_ohErJA&t=95s) | 거리의 건물 구도가 옆으로 이동 | -69 / -45 / -56 / -58 / -58 / -60 | 탐색 중에만 배경 이동
[Petting Zoo 12–18](https://www.youtube.com/watch?v=L96Yj4xH6YI&t=12s) | 토끼 귀가 휘고 길어짐 | -28 / -29 / -25 / -32 / -33 / -32 | 분리된 귀가 있을 때만 변형
[Bimi Boo 90–96](https://www.youtube.com/watch?v=2VzBgrZzdSU&t=90s) | 배경이 어두워지고 풍선과 바구니 등장 | -26 / -25 / -26 / -21 / -22 / -19 | 첫 수집만 크게 축하
[Duolingo ABC 125–131](https://www.youtube.com/watch?v=X4oMcWgaHDc&t=125s) | 책 더미가 흩어지고 화면이 밝아짐 | -35 / -31 / -28 / -21 / -19 / -18 | 섬광 없이 가장자리로 분산
[Khan Academy Kids 50–56](https://www.youtube.com/watch?v=e70gilryUik&t=50s) | 꽃과 화분의 간격이 좁아짐 | -22 / -25 / -36 / -32 / -23 / -23 | 도감 도착점 고정

Bimi Boo는 배경을 낮춰 보상을 드러낸 반면 Petting Zoo는 흰 공간에서 귀 자체를 변화시켰다. 이미 정답 안내 캐릭터가 있는 화면은 외곽에만 움직임을 더하는 편을 먼저 시험한다. Pok Pok의 낮은 수치를 무음으로, ABC의 음량 상승을 보상음으로 판정할 수 없다.

## 구현과 검수 제안

1. 파티클 · 정답 카드 바깥에 점 10개와 링 하나를 440ms 표시한다.
2. 물리 · 초기 방향을 나누고 시간의 제곱에 비례해 아래로 떨어뜨린다.
3. 마법 · 희귀 발견은 테두리 색 한 번으로 구분한다. 전체 화면 섬광은 피한다.
4. 터치 · 누르면 테두리를 바꾸고 취소하면 되돌린다. 정답 판정 후에만 방출한다.
5. 발견 · 풀숲이 열린 틈에만 빛을 두고 동물 실루엣을 비운다.
6. 정답 · 얼굴과 O 표시를 피한다. 오답에서는 파티클 없이 다시 고르게 한다.
7. 카드 획득 · 최초 획득만 도감으로 이동한다. 저장 성공 후 연출하며 중복 저장하지 않는다.
8. 카메라 · 문제는 고정한다. 영상 이동 중에는 추가 줌과 흔들림을 끈다.
9. 소리 · 판정 이벤트 하나로 기존 정답음과 효과를 시작한다. 발음 중에는 음악을 낮춘다.
10. 모바일 · 경과 시간으로 계산하고 재시작 시 이전 효과를 취소한다. 동작 줄이기에서는 정적 표시를 유지한다.

## 강좌와 원문 대조

- [GSAP confetti](https://www.youtube.com/watch?v=T36DnsGYG98&t=212s) 212·526·819초 화면에서 배치, 요소 추가, 회전값 설정을 확인했다. DOM 요소를 계속 만들지 않고 Canvas 반복문으로 시험했다.
- [Krita 물방울](https://www.youtube.com/watch?v=Kt9Hnuoi2Ic&t=254s) 254·629·981초의 낙하선, 접점, 퍼지는 윤곽을 검토했다. 작화 간격을 기기 프레임 수로 해석하지 않는다.
- [CSS 카드](https://www.youtube.com/watch?v=OV8MVmtgmoY&t=78s) 78·195·303초 앞뒷면과 3D 설정 설명을 확인했다. 평면 카드 뒤집기는 입체 캐릭터 제작 근거가 아니다.
- [canvas-confetti 1.9.4 원문](https://github.com/catdad/canvas-confetti/blob/20eebad51dde793070c373d594099a7ed8d96e22/src/confetti.js) 및 같은 커밋 package.json, LICENSE(ISC) 확인. 입자 수, reset, disableForReducedMotion을 대조했다. 동작 줄이기 기본값은 false여서 명시적 처리가 필요하다. 코드는 가져오지 않았다.
- MDN 웹 문서 확인일은 위와 같다. [경과 시간](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame), [반복 그림 캐싱](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas), [동작 줄이기](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion). 단순 원에는 캐시를 추가하지 않았다.

## 시험 결과

오프라인 데스크톱 Chrome 800×360 터치 모의 시험. 중앙 쪽에서 시작하니 안내 캐릭터 얼굴을 가렸다. 좌측 정답 카드의 왼쪽 안쪽 12px로 옮긴 뒤 얼굴과 분리됐다. 탭 한 번에 효과 한 번, 170ms 뒤 픽셀 존재, 영상 재생 중 잔여 픽셀 없음. 20회씩 재시작 후 30/60/120Hz 가상 시각 입력에서 각각 467/450/442ms에 비워졌다. 동작 축소 인수로 실행 시 예약과 픽셀이 없었다. 가상 시각은 실측 FPS가 아니다. 우측 카드와 다중 선택지, 실제 단말 지연·음향 동기·아동 반응은 후속 검수 대상이다.

- [유아 게임 캐릭터 감정 연기와 표정](KIDS_CHARACTER_ACTING.md)
