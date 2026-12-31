# 제10원칙 · 과장
- [Alan Becker 합본 10강](https://www.youtube.com/watch?v=uDqjIdI4bF4&t=1102s)에서 에고 브라우저로 18분24초~19분53초 중 19개 시점을 검토했다. 18분54초와 18분59초에 눈과 입이 크게 달라진 얼굴, 19분04초에 양팔을 올린 자세, 19분34초와 19분39초에 여러 자세를 포개 보인 장면이 있다. 붉은 표시선은 설명용이다. 표본 수를 원화 장수로 해석하지 않았다.
- [Animation Mentor의 연기 조언](https://www.animationmentor.com/blog/10-advanced-acting-performance-tips-for-animators/)은 큰 자세를 정상 속도에서 다시 보도록 권한다. [OpenToonz 376c65e9](https://github.com/opentoonz/opentoonz/blob/376c65e9994f3dcc5792e60306c773d391ffe76a/toonz/sources/toonzlib/onionskinmask.cpp)의 OnionSkinMask::getAll은 기준 행에서 비교할 그림을 찾는 함수다. 이번 실습은 Python과 Pillow로 그린 동일 시점의 세 자세를 나란히 검토했다.
- 별이 튀어나오는 시각과 방향을 고정한다. 놀람의 크기만 작은 반응, 중간 반응, 큰 반응으로 나누어 눈과 입, 몸의 기울기, 팔을 비교한다. 내부 배율 0.20, 0.59, 1.00은 예시값이다. 눈, 몸통, 팔 순으로 각 40ms 간격을 세 안에 공통 적용했다.
- 첫 렌더의 큰 눈과 입이 맞닿는 문제와 뚜껑 축을 보정했다. 1.04초 표본과 무음 GIF 총 3초, 20ms 단위 150칸, 반복 시작과 끝 픽셀 일치를 확인했다. B를 일반 반응, C를 큰 사건에 시험할 수 있다. 아동 선호와 실제 기기 재생은 미검증이다. 강좌 원음과 음악은 청취하지 않았다. 청각 단서 없이 인상을 비교한다.
