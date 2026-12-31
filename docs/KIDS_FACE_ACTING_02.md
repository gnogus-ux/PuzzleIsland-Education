# 데포르메 표정 02 · 시선과 눈 깜빡임
- [Bloop Animation 강의](https://www.youtube.com/watch?v=5SitzwA2xwg&t=37s) 에고 브라우저 12·37·62·87·112·137·162·187·211·236·261·286·311·336·361·386·411·436초 화면 확인. 37초 고개 움직임과 생각의 전환, 87~162초 정면 얼굴, 187~411초 돌아간 얼굴과 타임라인을 대조했다. 436초는 종료 화면이다. 강의 음소거로 음성과 음악은 미청취다.
- [제작자 글](https://www.bloopanimation.com/blinking-animation/)의 짧은 시선 이동 예와 [MediaPipe 970ce830](https://github.com/google-ai-edge/mediapipe/blob/970ce83054012091b4844729142d1be3a55a5614/mediapipe/tasks/python/vision/face_landmarker.py) EYE_BLINK_LEFT 9, EYE_BLINK_RIGHT 10, EYE_LOOK_UP_LEFT 17, EYE_WIDE_LEFT 21을 대조했다. 제어 항목을 참고했으며 자동 추적은 쓰지 않았다.
- 별이 나타나면 눈을 뜬 채 눈동자부터 옮기고 고개가 따라가며 미소를 짓는다. 고개가 돌아간 뒤 눈동자 이동량을 줄인다. 정면으로 돌아올 때 눈을 감고 시선을 복귀한다. 25fps 기준 별 16틱, 시선 24~27틱, 고개 29~46틱, 깜빡임 90~97틱. 시작 시차 200ms는 직접 정한 연출이며 강의에서 측정한 값이 아니다.
- Pillow 900×600 무음 GIF 120프레임 4.8초. 먼 귀가 튀는 문제와 턱 아래 빈틈을 수정했다. 0·27·61·92·95·119번 그림과 GIF 크기·길이 확인. 정면과 부분 회전을 그린 2D 모형이며 실제 주시점과 아동 반응은 미검증이다.
