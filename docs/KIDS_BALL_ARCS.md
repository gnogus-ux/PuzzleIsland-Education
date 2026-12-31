# 옆으로 튀는 공의 손그림 타이밍

## 관찰
Disney Animation의 애니메이션 원칙과 손그림 제작 설명에서 타이밍, 압축과 늘이기, 강한 포즈를 먼저 잡는 순서를 확인했다. Animation Mentor의 Dan 강좌 요약은 충돌 전후에 늘이고 충돌 순간에 눌러 주는 방식과 끝의 구르기를 제시한다.
에고 브라우저에서 1. Squash & Stretch 강좌 8~22초를 2초 간격으로 보고 22.2~23.6초를 0.2초 간격으로 재확인했다. 여러 궤적 가운데 진하게 표시된 공은 꼭대기에서 둥글고, 비스듬히 떨어질 때 길어지고, 바닥에서는 가로로 퍼진다. 흐린 공은 여러 물체가 아니라 위치 설명용 잔상이다. 탐색 표본으로 원화 장수나 노출 시간을 역산하지 않았다. OpenToonz 376c65e9 TXsheet::getCell(row,col)에서 노출표의 행과 열을 확인했다. 해당 프로그램으로 렌더한 것은 아니다.

## 적용 예시
1. 바닥선과 착지 위치부터 정한다. 비행 중 가로 속도를 유지한다. 한 구간의 길이가 N틱이면 높이 0.79 k(N−k)로 꼭대기에서 수직 간격만 좁힌다. 비행 길이를 32, 22, 14, 8틱으로 줄이면 정점은 약 202, 96, 39, 13px가 된다. 이는 실습값이다.
2. 속도 방향으로 긴 축을 놓고 반대 축을 역수로 줄여 투영 면적을 유지한다. 충돌 때만 축을 세워 가로로 넓힌다. 기울어진 타원의 수직 반경을 구해 바닥을 뚫지 않게 둔다. 흰 반사광은 광원 쪽에 남기고 공 표식만 회전한다.
3. 마지막엔 이동 거리 / 반지름만큼 라디안 회전시켜 구른다. 접촉 앞뒤 다섯 장과 반복 경계를 확인한다. 그림자를 공으로 오인하지 않도록 색을 분리한다.

## 실기
Python과 Pillow 12.3.0으로 만든 무음 GIF를 40ms 단위 113칸으로 다시 읽었다. 공 윤곽이 검출된 103칸의 가로 중심은 후퇴하지 않았고, 0부터 센 15·47·69·83·91번의 하단은 모두 y=348px였다. 최초 녹색 채널 임계값 150은 그림자까지 검출해 118로 낮추고 접지 화면과 대조했다. 강좌 원음과 음악은 듣지 않았다. 청취·실기기 재생은 미검증이다.

## 출처
- [Disney Animation](https://www.disneyanimation.com/process/animation/)
- [손그림 제작](https://www.disneyanimation.com/process/hand-drawn-animation/)
- [Animation Mentor](https://www.animationmentor.com/blog/tutorial-animating-bouncing-ball-with-personality/)
- [OpenToonz 노출표](https://github.com/opentoonz/opentoonz/blob/376c65e9994f3dcc5792e60306c773d391ffe76a/toonz/sources/toonzlib/txsheet.cpp)
- [압축과 늘이기 강좌](https://www.youtube.com/watch?v=haa7n3UGyDc)
