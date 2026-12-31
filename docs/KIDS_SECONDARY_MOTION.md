# 네발 캐릭터의 무게감과 탄성

## 영상에서 관찰한 차이
- [뒤따르는 동작](https://www.youtube.com/watch?v=4OxphYV8W3E) 31.75 / 32 / 32.25초. 바닥에 닿은 몸통 위의 가는 부속이 위쪽에서 왼쪽으로 기운다. 양끝 표본은 비슷하다. 79초의 선 두 개와 123초의 웅크린 자세도 확인했다.
- [꼬리 작화](https://www.youtube.com/watch?v=3SQqa1Jfo-Q) 47초와 117초에는 색으로 구분한 꼬리와 구체가 보인다. 182.75~183.25초의 세 표본은 같은 궤적 도해다. 잔상을 실제 여러 꼬리나 프레임별 속도로 해석하지 않는다.
- [눌림과 늘어남](https://www.youtube.com/watch?v=haa7n3UGyDc) 32초의 타원과 원, 80초의 크기 비교, 124.75 / 125 / 125.25초의 탄도 도해를 봤다. 흰 타원의 방향이 달라진다. 마지막 세 장은 실제 접촉 순간의 연속 기록이 아니므로 눌리는 시간을 추정하지 않는다.
- 3편에서 서로 다른 15개 시점을 무음 확인했다. 자동 자막과 음악 박자는 근거에서 제외했다. 실제 동물의 조직 물성 측정 자료가 아니다.

## 공식 문서와 코드
- Blender 5.3 [연체 모서리](https://docs.blender.org/manual/en/latest/physics/soft_body/settings/edges.html)는 당김과 압축 저항을 나눈다. [털 역학](https://docs.blender.org/manual/en/latest/physics/particles/hair/dynamics.html)은 목표 위치, 굽힘 강성과 감쇠를 구별한다. 문서만 확인했다.
- Godot [SpringBoneSimulator3D](https://docs.godotengine.org/en/stable/classes/class_springbonesimulator3d.html)에는 관절별 강성과 저항이 있다. Godot 4.5 stable, MIT, 876b290의 [관절 체인](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/3d/spring_bone_simulator_3d.cpp)에서 곡선으로 위치별 강성을 바꾸는 부분, [2D 스프링](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/2d/physics/joints/damped_spring_joint_2d.cpp)에서 감쇠 설정 전달, [구 충돌](https://github.com/godotengine/godot/blob/876b290332ec6f2e6d173d08162a02aa7e6ca46d/scene/3d/spring_bone_collision_sphere_3d.cpp)에서 뼈 길이와 반경을 넘기는 부분을 확인했다. Canvas에 외부 코드를 이식하지 않았다.

## 연출 비교 절차
1. 무게감은 먼저 발과 가슴으로 잡는다. 지지 발을 고정하고 가슴이 뒤늦게 가장 낮은 지점에 닿은 다음 올라오게 한다. 같은 이동 경로에서 변형을 끈 판과 비교한다.
2. 몸통의 세로 배율을 0.96, 0.92, 0.88로 바꾸면 가로를 각각 약 1.042, 1.087, 1.136으로 잡아 2D 면적을 유지할 수 있다. 단일 축척의 수학적 예시다. 실제 체적이나 부분 메시의 면적을 보장하지 않는다. 얼굴과 발은 축척 대상에서 뺀다.
3. 살집은 배 아래와 볼 바깥선만 몸의 방향 전환을 뒤따르게 한다. 털은 가닥 대신 큰 털 뭉치의 끝만 굽힌다. 귀 뿌리는 두개골에 두고 듣는 방향을 향하는 연기를 잔동작보다 우선한다.
4. 꼬리 뿌리는 골반에 둔다. 중간과 끝을 따라가며 호가 꺾이거나 길이가 갑자기 늘지 않는지 본다. 몸통과 겹치면 끝의 진폭부터 줄인다.
5. 효과음은 첫 접지에 한 번만 시험한다. 털과 귀의 작은 움직임에는 소리를 붙이지 않는다. 발화 중에는 효과음을 생략한 버전과 비교한다. 배경 음악 박자 때문에 접지를 늦추지 않는다. 직접 청취와 신호 측정은 미실시다.

## 계산 검수와 한계
Python에서 매 갱신마다 잔여 진폭에 2^(-경과시간/반감기)를 곱했다. 초당 30·60·120회 각각 0.5초 누적 후 반감기 60·120·180ms에서 세 조건 모두 0.310%, 5.568%, 14.582%가 남았다. 감쇠 크기만 검산했다. 진동 주기, 지연, 실제 렌더링 성능은 이 식으로 검증되지 않는다.

다음 검수는 착지, 급정지, 반대쪽으로 고개 돌리기, 재입력, 일시정지 복귀다. 발 밀림, 귀가 눈을 가림, 꼬리 관통, 변형 누적, 효과음 중복을 따로 기록한다. 기기와 아동 반응은 미검증이다.

- [2.5D 캐릭터 리깅부터 모바일 검수까지](KIDS_RIG_TO_MOBILE.md)
