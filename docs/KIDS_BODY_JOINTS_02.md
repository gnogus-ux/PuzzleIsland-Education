# 인체 구조 02 · 골격과 관절 위치
- [Proko 유튜브](https://www.youtube.com/watch?v=Qwt_wggUFHg&t=169s) 에고 브라우저 13초부터 455초까지 26초 간격 18개 화면. 39초 앞뒤 골격, 169~221초 어깨와 흉곽, 247~299초 견갑골과 골반 뒤쪽, 351초 무릎, 403초 큰돌기 대조. 13초 제목과 455초 종료 화면 제외. 음소거로 강의 원음·음악 미청취.
- [Proko 원문](https://www.proko.com/course-lesson/landmarks-of-the-human-body/)에서 견봉은 어깨 기울기를 읽는 표식이다. [OpenStax Anatomy and Physiology 2e §9.6](https://openstax.org/books/anatomy-and-physiology-2e/pages/9-6-anatomy-of-selected-synovial-joints)의 어깨뼈 관절오목과 위팔뼈 머리, 골반의 절구와 넙다리뼈 머리 연결을 대조했다. 체표 돌기를 바로 회전 중심으로 해석하면 어깨축이 높아지거나 다리축이 벌어질 수 있다.
- [MediaPipe 970ce830](https://github.com/google-ai-edge/mediapipe/blob/970ce83054012091b4844729142d1be3a55a5614/mediapipe/tasks/python/vision/pose_landmarker.py) 왼쪽 어깨·팔꿈치·손목 11·13·15, 고관절·무릎·발목 23·25·27을 소스에서 확인했다. 추적용 번호로 내부 관절 좌표를 확정할 수 없다.
- 실습은 정면 중립 자세에 흉곽·골반, 견봉·큰돌기, 팔다리 중심 순으로 표시한다. 관절을 잇고 마지막에 외곽을 덧그린다. 팔을 올릴 때는 쇄골과 견갑골도 움직이므로 몸통에 고정한 점만으로 설명하지 않는다.
- Pillow 1200×800 정면 도식에서 손목과 겹친 고관절 안내선을 옮기고 어깨 연결을 보완했다. 색과 표식 위치를 재검토했다. 정밀 해부 도판이 아니며 측면·동작·추적 실기는 미검증이다.
