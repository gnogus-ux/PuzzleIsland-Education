# 제6원칙 · 가속과 감속
- [Alan Becker 합본 6강](https://www.youtube.com/watch?v=uDqjIdI4bF4&t=677s)을 에고 브라우저로 11분20초~12분53초 사이 16개 시점에서 확인했다. 11분32초 자동차 비교, 11분50초 직선과 12분02초 S자 그래프, 12분53초의 위치 간격을 보았다. 세로축은 속도가 아닌 위치다. 기울기로 속도를 읽는다.
- [Animation Mentor](https://www.animationmentor.com/blog/slow-in-and-slow-out-the-12-basic-principles-of-animation/)의 출발 간격 설명과 [OpenToonz 376c65e9](https://github.com/opentoonz/opentoonz/blob/376c65e9994f3dcc5792e60306c773d391ffe76a/toonz/sources/toonz/inbetweencommand.cpp)의 II_EaseInOut 분기를 대조했다. 진행률 t를 0~1로 두고 t²(3−2t)를 쓰면 양 끝의 기울기가 0이다. 강좌 예시가 이 식을 썼다는 뜻은 아니다.
- 평지 실습에서 720px를 2초에 이동한다. A는 0.2초마다 72px, B는 첫 구간 20.16px, 0.8~1초 106.56px, 마지막 구간 20.16px다. 시간과 거리는 같고 간격이 다르다. 반지름 36px 공 표식은 이동량에 맞춰 회전한다.
- 제자리에서 출발하고 멈출 때 적용한다. 탄도 운동의 정점에서 수평 속도까지 강제로 줄이거나 바닥 충돌 직전에 부드럽게 정지시키지 않는다.
- Pillow로 저장한 무음 GIF 202프레임, 양쪽 정지 포함 5.2초. 1초와 2초에 두 공의 수평 위치 일치를 재검사했다. 강좌 음향과 음악은 미청취, 실제 기기 재생은 미확인이다. 효과음이 필요하면 가속 중 반복음보다 도착 한 번을 먼저 시험한다.
