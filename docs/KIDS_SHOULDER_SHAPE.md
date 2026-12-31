# 둥근 캐릭터의 어깨와 실루엣 검수

## 관찰과 적용
- [Shape Language](https://www.youtube.com/watch?v=v6n9OYtaWZs&t=177s) 177·439·684초. 원·삼각형과 덩어리 조합을 확인했다. 원은 무조건 친근하다는 심리 법칙으로 해석하지 않는다. 이 시험에서는 둥근 머리와 작은 몸통을 주형으로, 날개는 끝을 둥글게 처리한 보조형으로 정했다.
- [Character Design Tips](https://www.youtube.com/watch?v=8wm9ti-gzLM&t=256s) 256·634·988초. 같은 계열 인물 두 실루엣과 사람·새의 자세 비교를 확인했다. 988초는 발표자 화면이어서 어깨 비율 근거에서 제외했다. 큰 모자와 목도리가 만나는 곳에서 날개 시작점이 가려지는지 검사했다.
- [Cartoon Anatomy](https://www.youtube.com/watch?v=3rYZLkW8Z78&t=147s) 147·364·567초. 도형, 서로 다른 상체 폭과 다리 길이의 인체 스케치를 확인했다. 사람의 신체 치수를 새에 대입하지 않았다. 강좌 빌드와 전체 자막은 미확인이다.
- [Godot 4.4 뼈대](https://docs.godotengine.org/en/4.4/tutorials/animation/2d_skeletons.html), [Bone2D](https://docs.godotengine.org/en/4.4/classes/class_bone2d.html), [Polygon2D](https://docs.godotengine.org/en/4.4/classes/class_polygon2d.html)와 4.4-stable 원문 [기준 자세](https://github.com/godotengine/godot/blob/4c311cbee68c0b66ff8ebb8b0defdd9979dd2a41/scene/2d/skeleton_2d.cpp), [위치](https://github.com/godotengine/godot/blob/4c311cbee68c0b66ff8ebb8b0defdd9979dd2a41/scene/2d/node_2d.cpp), [외곽선](https://github.com/godotengine/godot/blob/4c311cbee68c0b66ff8ebb8b0defdd9979dd2a41/scene/2d/polygon_2d.cpp)을 대조했다. 기준축 좌표와 실제 그림에서 보이는 경계를 나눠 검수한다. 구현은 SVG다.

## 반복되는 처짐을 찾는 순서
1. 머리와 바닥 위치를 고정한다. 정면의 턱·어깨·배 최대 폭·발을 표시한다. 축을 내릴 때 얼굴과 멀어지더라도 몸통에서 너무 늦게 나타나는지 본다.
2. 어깨 관절 폭, 가슴 윤곽 폭, 말단 높이, 중간 곡률을 개별 변수로 기록한다. 두껍고 넓은 몸통에 날개가 가려지면 축만 바꿔도 그림에서는 차이가 작다.
3. 시험한 회전판은 정면 양쪽 어깨축 간격 76→60, y 132→120으로 조정했다. 상체를 위로 좁히고 목도리 폭도 줄였다. 보행판은 자유 자세 축 간격 82→62, y 131→120이다. 머리 크기는 직전 안과 같다. 이 값은 개별 디자인 시험값이다.
4. 기본 자세는 가슴에서 양옆으로 열고, 걷기에서는 엇갈리게, 뛰기에서는 높게, 집기에서는 반대 날개만 올린다. 손끝만 올려도 중간 곡선이 늘어지면 가슴 아래에서 나온 듯 보인다. 곡선 제어점과 뼈대 표시가 다를 수 있다.
5. 정면과 사선은 턱과 날개 사이의 빈 공간, 측면은 앞뒤 겹침, 뒤는 목도리 매듭을 비교한다. 45도 간격 8방향과 360px 폭, PC Chrome 한 바퀴를 시험했다. 기본 자세 정수 361각도 문자열에 비정상 숫자가 없었다. 모든 프레임의 시각적 품질을 보증하는 검사는 아니다.
6. 별도 보행판 14.05초, 1ms 간격의 발 고정 위치 변화 0, 공 접촉 거리 오차 0.001단위 미만이다. 빠른 달리기 953개 표본 모두 양쪽 끝점이 어깨보다 높았다. 기존 발소리 32회와 집기음 1회가 발생했다. 회전판은 무음이다. 새 음악은 없으며 기기 스피커와 아동 반응은 미검증이다.

- [캐릭터 구상과 선별](KIDS_CHARACTER_DESIGN.md)
