# 2.5D 고개 회전과 텍스처 메시

## 언제 쓰는가
정면 일러스트의 표정과 색을 유지하면서 좁은 범위에서 시선을 돌릴 때 사용한다. 측면에 새로 드러날 면과 가려진 귀는 원화가 필요하다. 부위별 관절 연기는 [날개 실험](KIDS_WING_RIG.md)을 함께 참고한다.

## 제작 강좌 화면과 오독 방지
- [Spine Face Rig](https://www.youtube.com/watch?v=aX3a1ar6CXg&t=455s) 455·1128·1758초. 모자를 쓴 얼굴에서 코 주변 조절점과 볼 외곽의 점을 확인했다. 점의 수와 깊이값은 가져오지 않았다.
- [Ratjesty](https://www.youtube.com/watch?v=bKXUkGjBSiM&t=79s) 79·196·306초. 제약 항목, 머리 회전 제어 이름과 손 부근 설정을 확인했다. 마지막 화면은 얼굴 변형 전후를 확인하기에 부족하다.
- [DragonBones Head Turn](https://www.youtube.com/watch?v=9uqgxSpwcQs&t=12s) 12·31·48초. 고양이 정면, 귀의 점, 눈과 얼굴의 여러 점을 대조했다. 화면만으로 실제 3D 모델이나 사용된 보간식을 추정하지 않는다. 강좌별 프로그램 빌드는 미확인이다.

## 공식 설명과 코드 대조
three.js r180 원문의 [격자 인덱스와 UV](https://github.com/mrdoob/three.js/blob/0af9729d0c143a86a1d725d6e2c3ad83301f3f34/src/geometries/PlaneGeometry.js), [투영 행렬](https://github.com/mrdoob/three.js/blob/0af9729d0c143a86a1d725d6e2c3ad83301f3f34/src/cameras/PerspectiveCamera.js), [정점 UV 전달](https://github.com/mrdoob/three.js/blob/0af9729d0c143a86a1d725d6e2c3ad83301f3f34/src/renderers/shaders/ShaderChunk/uv_vertex.glsl.js)을 [평면 분할](https://threejs.org/docs/pages/PlaneGeometry.html), [원근 카메라](https://threejs.org/docs/pages/PerspectiveCamera.html), [MDN WebGL 텍스처](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Tutorial/Using_textures_in_WebGL)와 대조했다. 웹 문서의 최신판과 태그 원문을 구별한다. 별도 라이브러리 없이 WebGL로 시험했다.

## 재현과 검수
1. 원화를 몸과 얼굴 두 장의 투명 텍스처로 나눈다. 두 방식 모두 얼굴에 24×20칸, 정점 525개와 삼각형 960개를 사용한다. 그림 위치를 읽을 UV는 정점의 기준 좌표로 고정한다.
2. 평면은 깊이 0, 곡면은 얼굴 중앙의 완만한 높이와 부리 주변의 좁은 높이를 더한다. 가상 초점거리 370, 깊이 항의 진폭 38과 7은 이 시험의 설계 단위다. 실제 해부학적 치수는 아니다.
3. 정면에서 깊이 때문에 UV 보간이 달라졌다. 정점별 기준 거리 계수 k=1−Z/370으로 투영 좌표와 w를 함께 정규화해 정면 w를 1로 맞춘다. 정면 그림을 보존하는 2.5D 근사다. 삼각형 경계의 벌어짐, 부리 늘어짐과 모자 잘림을 검사한다.
4. PC Chrome의 WebGL 소프트웨어 렌더링에서 정면 600×540 RGBA 두 버퍼의 다른 채널값 수는 보정 전 15010개, 보정 후 0개였다. 곡면에서 −28도부터 +28도까지 정수 57각도, 총 54720개 삼각형 검사에서 방향 반전 0건이었다. 360px 화면 폭과 드래그, 정면 복귀도 확인했다. 1도 미만 구간 전체와 실제 휴대폰 성능은 미확인이다.
5. 회전 자체에 효과음과 배경음악을 추가하지 않았다. 게임 적용 시 발음 시점과 시선 이동을 분리하고, 반복 터치마다 소리가 중첩되지 않도록 한다. 이번에는 새 음원 청취나 음악 혼합 검사를 하지 않았다.

## 기존 표본을 원근 관점에서 다시 분류
기존 6초 구간의 화면 관찰과 초별 혼합 신호 RMS 중앙값(dBFS)이다. 타사 구현 방식과 음원별 특성은 미확인이다.

영상 | 관찰 | 적용 가설 | 혼합음
---|---|---|---
[코코비 Baby Care 2 50–56](https://www.youtube.com/watch?v=wuvH6h5q5KQ&t=50s) | 같은 자리에 있는 여러 얼굴의 표정 변화 | 표정과 방향을 따로 제어 | -29 / -20 / -25 / -30 / -23 / -21
[BabyBus 45–51](https://www.youtube.com/watch?v=DyV4TPPhpfY&t=45s) | 칸은 고정되고 도구 위치가 달라짐 | 도구 가림 순서 유지 | -28 / -28 / -24 / -23 / -28 / -21
[Sago Mini World 22–28](https://www.youtube.com/watch?v=ZoXssejuMx0&t=22s) | 풍선 크기와 토끼 표정이 함께 변함 | 눈과 입을 같은 UV에 고정 | -25 / -21 / -20 / -27 / -22 / -18
[Pok Pok 95–101](https://www.youtube.com/watch?v=-Sdb_ohErJA&t=95s) | 거리 화면의 구도가 이동 | 배경 이동과 얼굴 회전 분리 | -69 / -45 / -56 / -58 / -58 / -60
[Petting Zoo 12–18](https://www.youtube.com/watch?v=L96Yj4xH6YI&t=12s) | 토끼가 기울어진 자세에서 중앙으로 복귀 | 귀 끝은 별도 뼈대 유지 | -28 / -29 / -25 / -32 / -33 / -32
[Bimi Boo 90–96](https://www.youtube.com/watch?v=2VzBgrZzdSU&t=90s) | 배경이 어두워지고 풍선 바구니 등장 | 보상과 얼굴의 앞뒤 순서 지정 | -26 / -25 / -26 / -21 / -22 / -19
[Duolingo ABC 125–131](https://www.youtube.com/watch?v=X4oMcWgaHDc&t=125s) | 책이 흩어지며 화면 밝기가 변함 | 밝기와 깊이 효과를 따로 비교 | -35 / -31 / -28 / -21 / -19 / -18
[Khan Academy Kids 50–56](https://www.youtube.com/watch?v=e70gilryUik&t=50s) | 꽃이 화분 가까이 이동 | 접촉 위치는 화면으로 재투영 | -22 / -25 / -36 / -32 / -23 / -23

- [역운동학 실험](KIDS_TWO_BONE_IK.md)
