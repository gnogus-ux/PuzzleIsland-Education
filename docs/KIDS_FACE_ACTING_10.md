# 데포르메 표정 10 · 바나나 한입 종합 연기
- [실사 시범](https://www.youtube.com/watch?v=297N5PcMZXk&t=19s) 에고 브라우저에서 무음으로 1.46~51.22초 사이 18개 화면을 확인했다. 19.02초에 한 손이 받치고 30.73~36.58초에 세운 과일의 껍질을 옆으로 당긴다. 도구로 자르는 과정은 제외했다. 한입 먹는 동작과 소리는 별도 연출이다.
- [Animation Mentor](https://www.animationmentor.com/blog/how-to-animate-your-character-when-hes-holding-a-prop/)의 손과 소품 고정 원칙을 적용했다. [MediaPipe 소스](https://github.com/google-ai-edge/mediapipe/blob/970ce83054012091b4844729142d1be3a55a5614/mediapipe/tasks/python/vision/face_landmarker.py)의 CHEEK_PUFF와 JAW_OPEN은 서로 다른 표정 항목이다. 번호는 강도가 아니다. 모델은 실행하지 않았다.
- 50fps 첫 프레임을 0으로 두고 162부터 손과 꼭지 좌표를 일치시킨 뒤 170부터 들어 올린다. 한영 이름을 먼저 들려주고 326부터 껍질을 당긴다. 첫 시안에서 벗기기와 먹기가 겹쳐 보여 손을 화면 오른쪽으로 52px 옮겼다. 389에서 입과 과육 끝 좌표를 일치시키고 과육을 줄인다.
- 수정 후 346·389·412 화면과 좌표 단언을 확인했다. MP4 500프레임, GIF 250프레임 모두 10초다. 첫 렌더 발걸음, 한영 시험 음성, 껍질과 한입 소리를 추출 청취했다. 수정은 위치만 변경했다. 음성은 내부용이며 관절 길이와 아동 반응은 미검증이다.
