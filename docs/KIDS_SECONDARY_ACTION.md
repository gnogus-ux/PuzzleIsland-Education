# 제8원칙 · 보조 동작
- [Alan Becker 합본 8강](https://www.youtube.com/watch?v=uDqjIdI4bF4&t=878s)을 에고 브라우저로 14분40초~16분06초 중 18개 시점에서 확인했다. 14분45초에는 겹치는 동작과의 구분, 15분05~20초에는 문 앞에서 한 손을 올리고 다른 팔의 자세를 달리하는 모습, 15분55초와 16분에는 음식을 든 인물이 보인다. 15분10초 붉은 원은 강의용 표시다.
- [Animation Mentor](https://www.animationmentor.com/blog/secondary-action-the-12-basic-principles-of-animation/)의 행동과 물리적 반응 구분을 대조했다. 머리를 돌릴 때 머리카락이 따라오는 현상은 관성으로 설명된다. 걸으면서 나비에게 손을 내미는 행동은 관심을 드러내는 선택이다.
- [OpenToonz 376c65e9](https://github.com/opentoonz/opentoonz/blob/376c65e9994f3dcc5792e60306c773d391ffe76a/toonz/sources/toonzlib/txsheet.cpp)에서 TXsheet::getCell의 행과 열 인자를 확인했다. 연습에서는 같은 시간축에 보행과 반응을 나누어 구성하고 Python과 Pillow로 그렸다.
- 나비와 걸음은 양쪽에 동일하게 넣고 한쪽만 33틱부터 시선, 41틱부터 고개와 미소, 55틱부터 손의 반응을 시작했다. 147틱에 손 동작을 끝내 원래 팔 스윙으로 돌렸다. 자체 실습값이다. 보조 행동을 지워도 주동작이 읽히는지 확인한다.
- 50Hz, 무음 GIF 208프레임 4.16초. 렌더 전 매 시점 패널 내부 y=258~379의 양쪽 하단 픽셀을 대조했다. 완성 파일은 다시 열어 길이와 세 자세를 확인했다. 강좌 음향과 음악은 직접 듣지 않았다. 향후 효과음은 보조 동작이 중심 행동을 가리지 않는지 점검한다. 기기와 아동 반응 미확인.
