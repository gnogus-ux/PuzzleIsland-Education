# 제9원칙 · 타이밍
- [Alan Becker 합본 9강](https://www.youtube.com/watch?v=uDqjIdI4bF4&t=971s)에서 에고 브라우저로 16분14초~18분19초의 19개 화면을 검토했다. 16분34초에 이동 그림 개수와 속도 비교, 16분41초~17분23초에 고개 자세와 중간 표시 개수 변화, 17분51초~18분05초에 그림 노출 단위 비교가 보인다. 중간 그림 수만으로 재생 시간이 결정된다고 단정하지 않는다.
- [Animation Mentor](https://www.animationmentor.com/blog/timing-the-12-basic-principles-of-animation/)의 타이밍 설명과 [OpenToonz 376c65e9 노출표](https://github.com/opentoonz/opentoonz/blob/376c65e9994f3dcc5792e60306c773d391ffe76a/toonz/sources/toonzlib/txsheet.cpp)의 getCell과 increaseStepCells를 확인했다. 실제 비교는 Python과 Pillow로 제작했다.
- 공통 조건은 인형의 어깨를 축으로 공을 들어 올리고 같은 진행률 곡선을 적용하는 것이다. 실습 1은 50Hz에서 편도 18·36·72구간으로 나누어 0.36·0.72·1.44초로 비교했다. 빠른 쪽이 먼저 도착해 기다린다. 물체의 질량을 바꾼 실험은 아니다.
- 실습 2는 24fps 기준 36구간을 1.5초로 고정했다. 1·2·3프레임씩 같은 자세를 유지하므로 1초에 24·12·8번 갱신한다. 끝 자세는 동시에 도착한다. GIF 시간 단위에 맞춰 각 프레임을 40 또는 50ms로 배분했다.
- 왕복과 양 끝 휴지 시간을 포함해 144프레임 3.98초와 72프레임 4.10초로 재확인했다. 상승 구간에서 붉은 공이 패널 상하단과 접촉하지 않음을 검사했다. 무음 비교이며 강좌 음악과 원음 직접 청취, 기기 재생은 미확인이다. 향후 소리를 붙이면 인형별 도착 시간에 별도로 맞춘다.
