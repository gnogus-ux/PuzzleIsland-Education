# 잘게 부서지는 복셀과 하중 붕괴 만들기 (Unity)

작성: 2026-12-13 · 작성자: Claude
상태: **자료 학습 + 시제품 실기.** 벽 하나와 시험용 집 한 채에서 직접 만들어 쟀다. 제작자 자체 확인이며 독립 검수 전이다. 완성 게임에서 검증한 것은 아니다.

대상: 복셀로 된 벽과 건물을 쏘면 잘게 부서지고, 받치는 곳이 사라지면 무너지는 게임.
환경: Unity 6000.6.12f1, URP 17.6.0, Burst 2.0.0, Collections 6.6.0.

## 1. 실제로 읽은 범위

| # | 자료 | 읽은 범위 |
|---|---|---|
| A | Teardown 개발자 Dennis Gustafsson 인터뷰 원문 (Software Engineering Daily, SED1772) | 복셀·물리·연결 찾기·렌더링을 말한 단락 |
| B | 0fps "Meshing in a Minecraft Game" (Mikola Lysenko, 2012) | 본문 대부분. 도입부 일부와 댓글은 읽지 않음 |
| C | NVIDIA Blast "Stress Solver" 문서와 `NvBlastExtStressSolver.h` | 문서 앞부분(기능·조절·사용법)과 헤더의 설정 설명. 계산 소스는 읽지 않음 |
| D | Unity 공식 문서 4쪽: `Mesh.AllocateWritableMeshData`, Mesh collider 소개, Compound collider 소개, `Rigidbody.maxDepenetrationVelocity` | 해당 쪽 본문. 첫 번째는 6000.7판, 나머지는 6000.6판 |
| G | NVIDIA Blast `ext_authoring.rst`, Unity 6000.6 `Collision.impulse`·`OnCollisionEnter` | Blast는 FractureTool 소개 단락만, Unity는 해당 쪽 본문 |
| E | Player Assist "7 Days to Die: How Structural Support Works" | 본문. 2차 안내 글이며 공식 문서가 아님 |
| F | 80 Level "This Real-Time Voxel Building Demolition Is So Satisfying" (2026-09-01) | 본문. 영상은 보지 않음 |

Unity 포럼·Steam·Roblox 포럼 글은 검색 결과 요약만 보았으므로 근거로 쓰지 않았다.

## 2. 관찰 (자료에 직접 있던 내용)

- Teardown의 복셀 한 칸은 10cm다. 물체마다 자기 격자를 갖고 자유롭게 움직인다. (A)
- 출시판 Teardown은 무게를 따지지 않는다. 복셀 하나로만 이어져 있어도 건물이 서 있다. (A) 이후 개발자가 하중 시제품을 공개했다. (F)
- 끊어진 부분 찾기는 장면 전체를 뒤질 수 있어 어려웠다. (A)
- 모든 것이 부서지면 플레이어를 막을 수단이 없어 게임 설계가 어렵다. (A)
- 메시는 작을수록 좋지만, 바뀐 뒤 한두 프레임 안에 갱신돼야 한다. 속면만 빼도 크게 줄고, 면 합치기(그리디)는 더 줄인다. 모양이 울퉁불퉁할수록 합치기의 이득은 작아진다. (B)
- Blast는 조각을 점, 이음새를 선으로 둔 그래프에서 힘을 반복해 퍼뜨린다. 압축·인장·전단 한계를 파스칼로 따로 정한다. 땅 역할의 고정점이 없으면 전체가 자유 낙하하는 것으로 풀려 내부 힘이 생기지 않는다. 회전력도 함께 퍼뜨린다. (C)
- Blast의 파쇄 도구는 보로노이 분할과 자르기를 지원하고, 자르는 면에 노이즈를 넣어 들쭉날쭉하게 만들 수 있다. (G)
- `Collision.impulse`는 그 충돌 쌍의 모든 접점에 준 충격의 합이다. (G)
- 7 Days to Die는 블록마다 무게와 가로 지지력을 두고, 넘으면 무너지게 한다. (E)
- 오목한 Mesh Collider는 고정 물체나 키네마틱에만 쓸 수 있다. 움직이는 물체에는 여러 충돌체를 묶은 compound collider를 권한다. (D)

## 3. 만드는 순서

1. **덩어리마다 격자를 따로 둔다.** 벽·차·가구가 각각 하나의 덩어리다. 칸마다 1바이트로, 0은 빈 칸, 나머지는 색 번호다. 색은 256×1 팔레트 그림 한 장을 UV로 가리키면 기본 Lit 셰이더를 그대로 쓸 수 있다.
2. **32칸 청크로 나눠 겉면만 메시로 만든다.** 바뀐 범위를 한 칸 넓혀서 걸리는 청크만 다시 만든다. 넓히지 않으면 청크 경계의 구멍에 면이 빠진다.
3. **구 모양으로 지운다.** 칸마다 반지름을 조금씩 다르게 하면 가장자리가 자연스럽게 거칠다.
4. **이어진 덩어리를 찾는다(flood fill).** 고정된 덩어리는 맨 아래 층에 닿은 부분만 남긴다. 떨어진 조각은 가장 큰 부분을 남긴다.
5. **끊긴 부분을 새 덩어리로 옮긴다.** 아주 작은 것은 파티클로 바꾼다. 큰 것은 Rigidbody와 상자 충돌체 묶음을 붙인다.
6. **하중을 계산한다.** 부서졌을 때만, 0.1초 간격으로 한 단계씩 한다. 4절을 본다.
7. **파편은 파티클로 처리한다.** 한 번에 나오는 수와 전체 수를 제한한다.

### 움직이는 조각의 충돌체

- 칸을 큰 상자로 욕심껏 합친다. 48개를 넘으면 2·4·8칸 격자로 어림한다.
- 상자를 1cm 줄인다. 막 끊긴 조각은 벽과 톱니처럼 맞물려 있어 처음부터 겹치면 튕겨 나갈 수 있다.
- `maxDepenetrationVelocity`를 낮춰 겹침이 천천히 풀리게 한다.

### 부딪혀 깨지기

1. 충돌마다 `impulse ÷ 질량`, 곧 속도가 바뀐 양을 구한다.
2. **짧은 시간 동안 더한다.** 한 번의 충돌이 바닥 청크 여러 개와 물리 단계 여러 번으로 나뉘어 들어온다. 하나씩만 보면 초속 4~5m로 떨어져도 기준을 넘지 못했다. 시제품은 물리 단계마다 0.7을 곱해 줄이면서 더하고, 합이 1.8m/s를 넘으면 깬다.
3. **`OnCollisionStay`도 본다.** 밑동이 이미 바닥에 닿은 채 넘어지는 벽은 윗부분이 부딪힐 때 Enter가 다시 오지 않는다.
4. 중심점 2~8개를 복셀 중에서 무작위로 고르고, 복셀마다 가장 가까운 중심점에 붙인다(보로노이). 거리에 노이즈를 섞어 금이 반듯하지 않게 하고, 중심점 셋 중 둘은 맞은 곳 쪽으로 쏠리게 한다.
5. 이어진 덩어리 찾기에서 **중심점이 다르면 끊긴 것으로 본다.** 나머지는 위 5번(새 덩어리로 옮기기)을 그대로 다시 쓴다.
6. **한 프레임에 하나만 깨고, 갓 나온 조각은 0.15초 동안 깨지지 않게 한다.** 이 제한이 없을 때는 조각끼리 눌려 한순간에 줄줄이 깨지면서 50~80ms 끊겼다.
7. 조각 수가 한계(40개)를 넘으면 **가장 작은 것부터** 파편으로 바꾼다. 오래된 것부터 없앴더니 집의 큰 부분이 눈앞에서 사라졌다.

## 4. 하중 계산 (묶음 근사)

복셀 전부를 풀지 않고 **5×5×5칸(50cm)을 한 점**으로 묶는다.

1. 묶음마다 무게를 센다. 벽돌 1800kg/m³이면 10cm 복셀 하나가 1.8kg이다.
2. 이웃 묶음 사이 이음새의 넓이를 잰다. 경계면만 보지 말고 **두 묶음 가운데 사이에서 가장 가는 단면**을 쓴다. 그래야 묶음 안쪽이 잘록해진 것을 놓치지 않는다.
3. 이음새를 스프링으로 보고 각 묶음이 처지는 정도를 켤레기울기법으로 푼다. 땅에 닿은 묶음은 고정점에 이어 둔다.
4. 힘 ÷ 넓이가 한계를 넘는 이음새를 찾는다. 눌리는 한계는 높게, 매달리거나 옆으로 내민 쪽은 낮게 둔다.
5. 가장 심한 곳(최댓값의 80% 이상)만 부수고 다시 계산한다. 한꺼번에 부수면 전체가 가루가 된다.

시제품 값은 압축 250kPa, 인장·전단 70kPa다. **실제 벽돌 강도가 아니라 눈에 보이게 무너지도록 정한 게임용 값이다.** 3m 벽의 바닥이 받는 압력은 1800 × 9.81 × 3 ≈ 53kPa이므로, 바닥 단면이 대략 5분의 1로 줄면 무너지기 시작한다. 건물이 높아지면 한계도 다시 정해야 한다.

## 5. 실측

조건: Ryzen 5 3600, RTX 3060, Windows 빌드 실행, 1280×720 창, 수직동기 끔. 횟수를 적지 않은 줄은 한 번 잰 값이다.

| 상황 | 평균 프레임 | 가장 느린 프레임 | 16.7ms 초과 |
|---|---|---|---|
| 6m×3m 벽에 3초간 60발(3번) | 1.2~1.3ms | 5.2~6.8ms | 0장 |
| 벽 아래를 파서 무너뜨림 | 1.2ms | 58ms | 2장 |
| 10m×10m×3m 집 앞벽에 폭발 24번 | 1.3ms | 10.8ms | 0장 |
| 같은 집 안팎에 폭발 40번 추가 | 1.4ms | 34ms | 6장 |
| 같은 집의 벽을 모두 끊음 | 1.6ms | 21ms | 1장 |
| 끊긴 집이 떨어져 깨짐(5번) | 2.5~3.0ms | 15~39ms | 0~3장 |
| 그 뒤 잔해 40개가 자리 잡음(5번) | 2.1~2.4ms | 7.7~13ms | 0장 |

- 하중 계산: 벽 약 0.1ms, 집 약 1.4ms(측정 중 최대 3.4ms).
- 부수기 한 번(지우기·연결 찾기·메시·충돌): 벽 1.3~4ms, 집은 대체로 10ms 이하, 최대 18.5ms.
- 58ms는 실행 후 첫 파괴에서 나왔다. 첫 사용 준비 비용으로 보이지만 원인을 분석하지는 않았다. 34ms의 원인도 미확인이다.
- 10m 집 덩어리를 한 번 쪼개는 데 약 15ms였고, 그중 약 10ms가 새 조각의 메시와 충돌 상자 만들기였다(1회 측정).
- **집 크기에서 무거운 것은 하중 계산이 아니라 부수기 쪽이었다.** 줄인다면 집을 벽 단위 덩어리로 나누거나, 바뀐 곳 주변만 연결을 찾거나, 충돌 굽기를 다른 스레드로 옮기는 것부터 시도한다(제안, 미검증).

## 6. 검수 기준

자동 검사로 확인할 것:
- 꽉 찬 덩어리의 면 수가 겉넓이와 같고, 모든 삼각형이 바깥을 본다.
- 청크 경계의 칸을 지우면 옆 청크에도 면이 생긴다.
- 구멍으로 레이가 지나가고, 덩어리를 전부 지워도 오류가 없다.
- 온전한 벽의 최대 압력이 손 계산(밀도 × 중력 × 높이)과 맞는다.
- 깨진 조각들의 무게를 더하면 원래 무게와 거의 같다(작은 부스러기만큼만 준다).
- 가는 기둥 하나면 무너지고, 넓은 기둥 둘이면 선다.

눈으로 확인할 것: 무너지는 순서가 보이는지, 조각이 튕기거나 바닥을 뚫지 않는지, 공중에 뜬 부분이 없는지.

속도는 편집기가 아니라 빌드에서 잰다. 평균만 보지 말고 가장 느린 프레임과 16.7ms를 넘은 수를 함께 적는다.

## 7. 한계와 미검증

- **휘는 힘을 계산하지 않는다.** 한쪽으로 치우친 무게 때문에 넘어가는 것은 옆 이음새 한계로 어림할 뿐이다. 필요하면 Blast처럼 회전력까지 풀어야 한다.
- 넘어진 벽이 다섯 번 중 한 번은 깨지지 않고 통째로 누웠다. 넘어지는 벽은 밑동이 받쳐 충격이 나뉘기 때문으로 보인다(추론).
- 맞은 고정 벽은 떨어진 조각에 부딪혀도 부서지지 않는다.
- 큰 건물이 무너지면 조각 한계 때문에 잔해 양이 실제 부피보다 적다.
- 떨어진 조각에는 하중을 계산하지 않는다. 조각이 벽 위에 얹혀도 벽은 그 무게를 느끼지 않는다.
- 큰 조각의 충돌체는 어림이라 창이나 문 같은 구멍이 막힐 수 있다.
- 집 여러 채, 좀비와 함께 돌릴 때, 다른 PC, 장시간 실행은 재지 않았다.

## 출처

- A: https://softwareengineeringdaily.com/wp-content/uploads/2024/12/SED1772-Teardown.txt
- B: https://0fps.net/2012/06/30/meshing-in-a-minecraft-game/
- C: https://github.com/NVIDIAGameWorks/Blast/blob/master/docs/api/extensions/ext_stress.rst · https://github.com/NVIDIA-Omniverse/PhysX/blob/main/blast/include/extensions/stress/NvBlastExtStressSolver.h
- D: https://docs.unity3d.com/ScriptReference/Mesh.AllocateWritableMeshData.html · https://docs.unity3d.com/6000.6/Documentation/Manual/mesh-colliders-introduction.html · https://docs.unity3d.com/6000.6/Documentation/Manual/compound-colliders-introduction.html · https://docs.unity3d.com/6000.6/Documentation/ScriptReference/Rigidbody-maxDepenetrationVelocity.html
- G: https://github.com/NVIDIAGameWorks/Blast/blob/master/docs/api/extensions/ext_authoring.rst · https://docs.unity3d.com/6000.6/Documentation/ScriptReference/Collision-impulse.html · https://docs.unity3d.com/6000.6/Documentation/ScriptReference/MonoBehaviour.OnCollisionEnter.html
- E: https://playerassist.com/?p=438726
- F: https://80.lv/articles/this-real-time-voxel-building-demolition-is-so-satisfying/

[교육 목록](../README.md) · [공통 작업 규칙](COMMON_WORK_RULES.md)
