# 제4원칙 · 순차 작화와 주요 포즈 작화
## 관찰
- [Alan Becker 합본 4강](https://www.youtube.com/watch?v=uDqjIdI4bF4&t=393s)을 에고 브라우저로 6분38초~9분07초 사이 14개 시점에서 확인했다. 6분53초에는 연속된 자세가 겹치며 7분01초에는 점프 자세가 보인다. 7분35초와 7분47초에는 불꽃 같은 형태와 튀는 효과를 순차 방식으로 설명하고, 8분43초 이후에는 주요 자세와 중간 자세를 구분한다. 전체 프레임이나 강좌 음성·음악은 검토하지 않았다.
- [Animation Mentor](https://www.animationmentor.com/blog/straight-ahead-action-and-pose-to-pose-the-12-basic-principles-of-animation/)와 대조했다. 이 원칙은 동작을 만들어 가는 순서에 관한 것이다. 완성된 동작만으로 제작 순서를 단정할 수 없다.
- [OpenToonz 376c65e9](https://github.com/opentoonz/opentoonz/blob/376c65e9994f3dcc5792e60306c773d391ffe76a/toonz/sources/toonz/inbetweencommand.cpp)의 MyInbetweener::tween(double t) 원문에서 벡터 중간 그림 처리 함수를 확인했다. 이번 실습은 Pillow를 썼다.
## 실습
몸통과 발의 점프 시간표를 양쪽에 공유하고 목 뒤 스카프를 바꿔 본다. A는 직전 두 시점의 위치를 이용해 다음 모양을 갱신하고 길이를 제한한다. B는 준비와 이륙, 정점, 하강과 착지 등 12개 시점의 방향을 지정해 사이를 보간한다. 전통 손그림의 발상을 코드로 비교한 예시다. 두 방식의 결과가 반드시 이렇게 달라지는 것은 아니다.
화면 아래 13칸은 제작 순서를 읽는 별도 예시이며 실제 키 개수와 다르다. 먼저 화면의 위치와 착지가 중요한 몸체를 포즈로 잡고, 천 끝은 직전 움직임을 참고하며 이어 그린 후 몸통과 겹치는 구간을 보정한다. 무음 50Hz 185틱. 실기기와 아동 반응 미검증.
