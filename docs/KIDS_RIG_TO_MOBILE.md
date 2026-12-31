# 2.5D 네발 캐릭터 제작 전 심화 검수 5종

각 절의 설계는 Canvas 적용 제안이다. 공식 자료는 Godot 4.5, Chrome DevTools, MDN이며 GitHub는 Godot 4.5 stable, MIT, 876b290의 C++ 선언과 관련 처리 일부다. 마지막 절의 인스턴스와 프레임 신호는 비교 개념이며 브라우저 성능 개선의 증거로 쓰지 않는다. 코드 복제나 엔진 교체는 없다.

영상 14편의 서로 다른 시점 42개를 무음 화면으로 확인했다. 첫 강좌는 1·2절 공통이다. 얼굴 회전과 성능 탭 영상의 최초 흰 화면은 같은 시점을 다시 열어 교정했다. 작은 글씨, 자동 자막, 프레임 사이의 속도는 추정하지 않았다. 대사·음악·환경음·효과음·전환음은 직접 청취와 신호 측정을 하지 않았다.

### 1. 원화 분리와 리깅
기준 자세에서 가까운 다리·먼 다리·흉곽·골반·머리·얼굴·귀·꼬리의 겹침을 표시한다. 각 부품에 부모, 부모 기준 회전축, 그림의 오프셋, 가려진 면, 그리기 순서를 기록한다. 원본에 없는 면은 새 원화 필요로 표시한다.

흉곽에서 목과 견갑골을 따로 분기하고 골반에서 뒷다리와 꼬리를 분기한다. 고개만 좌우로 돌릴 때 흉곽 좌표에서 어깨 위치가 일정한지 본다. 보행 때는 견갑골의 별도 회전을 허용한다. 계산 예시로 목 축에서 40단위 떨어진 어깨를 머리에 종속시키면 35도 회전에 2×40×sin(17.5°) ≈ 24.06단위 움직인다. 흉곽 고정 시험에서는 0이다. 실제 캐릭터 실측값은 아니다.

- 공식 문서 — 상대 기준 자세와 초기화, 뼈 계층, 그림 오프셋 · [bone2d](https://docs.godotengine.org/en/4.5/classes/class_bone2d.html) · [skeleton2d](https://docs.godotengine.org/en/4.5/classes/class_skeleton2d.html) · [sprite2d](https://docs.godotengine.org/en/4.5/classes/class_sprite2d.html)
- 소스 — set_rest, set_position, set_offset · [skeleton_2d.cpp](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/2d/skeleton_2d.cpp) · [node_2d.cpp](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/2d/node_2d.cpp) · [sprite_2d.cpp](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/2d/sprite_2d.cpp)
- [강좌 1 / 229·569·886초](https://www.youtube.com/watch?v=EINSFrcznYs&t=229s) — 외곽 점과 전신, 몸통·다리 제어 표시
- [강좌 2 / 146·363·566초](https://www.youtube.com/watch?v=hqG8otr3Flk&t=146s) — 팔과 손, 전신, 뼈대 선만 보이는 화면
- [강좌 3 / 143·355·553초](https://www.youtube.com/watch?v=CKzwMW2ECqM&t=143s) — 투명 배경 위 다리, 어깨 조절점, 팔을 뻗은 자세

### 2. 메시와 가중치
단단한 눈·코·발을 먼저 분리한다. 팔꿈치 바깥에는 늘어날 공간, 안쪽에는 접힘을 제어할 점을 둔다. 같은 관절에서 곧게 편 자세, 중간, 가장 접힌 자세를 대조한다. 정점마다 음수와 가중치 합을 확인한다. 삼각형의 부호 있는 면적을 기준 자세와 비교해 0에 가깝거나 부호가 바뀌는 구간을 찾는다. 전체 좌우 반전은 먼저 제거한다.

두 회전 행렬을 균일하게 절반씩 섞은 단순 모델의 면적비는 cos²(상대각/2)다. 90도에서 50%, 120도에서 25%, 160도에서 약 3%, 180도에서 0이 된다. 가중치 합이 1이어도 찌그러질 수 있다. 변형 범위 축소, 보정 자세, 부품 분리 순으로 시험한다. 이 계산은 정점별 가중치가 다른 실제 메시의 예측값이 아니다.

- 공식 문서 — 뼈별 가중치, 배열로 표면 추가, 가중치 설정 · [polygon2d](https://docs.godotengine.org/en/4.5/classes/class_polygon2d.html) · [arraymesh](https://docs.godotengine.org/en/4.5/classes/class_arraymesh.html) · [surfacetool](https://docs.godotengine.org/en/4.5/classes/class_surfacetool.html)
- 소스 — bone_weights, ARRAY_WEIGHTS, set_weights · [polygon_2d.cpp](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/2d/polygon_2d.cpp) · [mesh.cpp](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/resources/mesh.cpp) · [surface_tool.cpp](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/resources/surface_tool.cpp)
- [강좌 1 / 229·569·886초](https://www.youtube.com/watch?v=EINSFrcznYs&t=229s) — 외곽 점과 전신, 몸통·다리 제어 표시
- [강좌 4 / 83·206·322초](https://www.youtube.com/watch?v=FI3w7_kunG0&t=83s) — 정강이 메시, 다리 축, 무릎을 굽힌 자세
- [강좌 5 / 126·312·486초](https://www.youtube.com/watch?v=4UhBmlvb52w&t=126s) — 보석과 불꽃, 손과 사과 예제. 관절 가중치 근거에서는 제외

### 3. 2.5D 회전
정면·좌우 사선·측면의 코끝, 양 눈 안쪽 끝, 귀 밑, 턱, 발 접촉점을 맞춘다. 얼굴 중심선을 따라 코가 돌아갈 때 먼 눈과 귀를 마스크로 가리고 가까운 볼을 앞으로 둔다. 카메라 오프셋은 전체 장면에만 적용한다. 그림 영역 선택과 앞뒤 순서를 따로 기록한다.

정면 → 사선 → 정면의 왕복에서 특징점이 제자리로 돌아오고 안쪽 무늬가 미끄러지지 않아야 한다. 측면에서 새로 보이는 부위는 원화가 준비된 각도까지만 허용한다. 사선 전체를 단순 좌우 반전하면 비대칭 무늬가 바뀔 수 있다.

- 공식 문서 — 앞뒤 정렬, 카메라 오프셋, 아틀라스 영역 · [canvasitem](https://docs.godotengine.org/en/4.5/classes/class_canvasitem.html) · [camera2d](https://docs.godotengine.org/en/4.5/classes/class_camera2d.html) · [atlastexture](https://docs.godotengine.org/en/4.5/classes/class_atlastexture.html)
- 소스 — set_z_index, screen_offset, region · [canvas_item.cpp](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/main/canvas_item.cpp) · [camera_2d.cpp](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/2d/camera_2d.cpp) · [atlas_texture.cpp](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/resources/atlas_texture.cpp)
- [강좌 6 / 455·1128·1758초](https://www.youtube.com/watch?v=aX3a1ar6CXg&t=455s) — 코 주변 조절점과 볼 외곽점
- [강좌 7 / 256·634·988초](https://www.youtube.com/watch?v=g9Hj56lnNw0&t=256s) — 얼굴 확대와 측면 각도, 눈꺼풀 부근 선
- [강좌 8 / 747·1852·2885초](https://www.youtube.com/watch?v=RFuoAXKo8ZI&t=747s) — 눈 구멍과 코, 눈을 감은 상태의 제어점

### 4. 동작 연결
대기 → 걷기는 첫 지지 발을 정하고 시작한다. 걷기 → 달리기는 같은 발의 접지 위상끼리 맞추고, 점프 → 착지는 첫 접촉을 기준으로 나눈다. 입력 취소 때는 현재 보이는 자세에서 새 목표로 잇는다. 이전 상태가 예약한 음성과 효과음은 상태 번호로 무효화한다. 이미 시작한 단어를 중간에 끊을지는 별도 판단한다.

혼합량 3t²−2t³은 t가 0, 0.5, 1일 때 0, 0.5, 1이고 양끝 기울기가 0이다. 움직이는 두 자세의 속도 일치까지 보장하지 않는다. 같은 발이 지지 중이면 월드 좌표에서 고정하고 루프 경계에서 접촉음 중복을 센다.

- 공식 문서 — 전환 추가, 교차 전환 시간, 단발 동작 종료 요청 · [animationnodestatemachine](https://docs.godotengine.org/en/4.5/classes/class_animationnodestatemachine.html) · [animationnodestatemachinetransition](https://docs.godotengine.org/en/4.5/classes/class_animationnodestatemachinetransition.html) · [animationnodeoneshot](https://docs.godotengine.org/en/4.5/classes/class_animationnodeoneshot.html)
- 소스 — add_transition, set_xfade_time, set_parameter · [animation_node_state_machine.cpp](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/animation/animation_node_state_machine.cpp) · [animation_blend_tree.cpp](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/animation/animation_blend_tree.cpp) · [animation_tree.cpp](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/animation/animation_tree.cpp)
- [강좌 9 / 74·184·286초](https://www.youtube.com/watch?v=dPzHkK1Egns&t=74s) — 캐릭터와 연결 그래프, 스크립트와 그래프 병치
- [강좌 10 / 204·506·789초](https://www.youtube.com/watch?v=WrMORzl3g1U&t=204s) — 편집기에서 코드 변경. 조건 값은 판독 보류
- [강좌 11 / 218·540·841초](https://www.youtube.com/watch?v=E6ajmQhOeo4&t=218s) — 노드 그래프와 3D 캐릭터, 코드 화면

### 5. 모바일 성능
30·60·90·120Hz의 화면 갱신 간격은 각각 약 33.33·16.67·11.11·8.33ms다. 이 전체를 스크립트에 쓸 수 없다. requestAnimationFrame의 시간값으로 진행량을 계산하고 복귀 직후 누적 시간을 초기화한다. 반복 배경은 캐시 사용 전후를 비교한다. 1920×1080 RGBA8 화면 세 장의 픽셀만 약 23.73MiB이므로 캐시 크기를 먼저 정한다.

동일 기기에서 같은 문제 순서로 최초 실행과 반복 실행을 나눈다. 프레임 간격의 중앙값·95백분위·최대와 최장 구간의 입력, 디코딩, 스크립트, 그리기, 영상 표시를 대조한다. 영상 시작 요청과 실제 첫 화면은 다르다. 배경 음악·단어·효과음도 요청과 실제 출력을 분리한다. 효과 하나씩 끄고 동일 조건으로 반복한다. 성능 개선은 실측 전까지 미확인이다.

- 공식 문서 — FPS 검사, 반복 그림을 별도 캔버스에 저장, 콜백 시간값 · [Chrome](https://developer.chrome.com/docs/devtools/performance/reference) · [Canvas](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas) · [rAF](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)
- 소스 — set_multimesh, instance_count, process_frame 신호 · [multimesh_instance_2d.cpp](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/2d/multimesh_instance_2d.cpp) · [multimesh.cpp](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/resources/multimesh.cpp) · [scene_tree.cpp](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/main/scene_tree.cpp)
- [강좌 12 / 78·193·301초](https://www.youtube.com/watch?v=7A70hBrPL4I&t=78s) — 기록 트랙과 발표자, 선택한 이벤트 상세
- [강좌 13 / 137·340·530초](https://www.youtube.com/watch?v=BHqxD9qr6Gw&t=137s) — 모바일 화면 옆 검사 창, 실행 구간별 색 막대
- [강좌 14 / 166·413·643초](https://www.youtube.com/watch?v=ChB1VvrhEfM&t=166s) — 시간 트랙, 처리 블록 도식, 작업 상세

## 확인한 범위
Python으로 축 이동, 단순 면적비, 혼합량과 기울기, 갱신 간격 및 메모리 산술을 검산했다. 개별 원화의 좌표, 리그 실행, 모바일 성능과 아동 반응은 미검증이다. 기존 [회전 검수](KIDS_UV_TURN.md)와 [접지 실험](KIDS_WALK_BLEND.md)의 결과도 새 캐릭터 측정값으로 사용하지 않는다.

- [손그림 동물 연기와 타이밍](KIDS_HAND_DRAWN_ACTING.md)
