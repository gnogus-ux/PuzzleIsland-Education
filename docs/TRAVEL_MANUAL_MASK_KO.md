# AI 없이 인물 마스크 만들기

2026-12-30 · Windows · Lightroom Classic 15.4.1 · Photoshop 27.8 · [교육 목록](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/README.md)

## 1. 실패 유형

자동 선택이 일부만 틀리면 추가와 빼기로 고친다. 사람을 못 찾거나 연산이 실패하면 새 수동 마스크로 시작한다. 기존 마스크를 삭제하지 않는다. 이전 효과가 겹치지 않도록 적용 상태를 기록하고 시험한다.

AI 기능 없이 작업할 때는 사람 선택이나 배경 자동 선택을 시작 조건으로 두지 않는다.

## 2. 가장 단순한 방법

Lightroom Classic 15.4.1의 마스크에서 브러시를 선택한다. 자동 마스크를 끄고 겹쳐 보기를 켠다. 큰 브러시로 옷과 얼굴 안쪽을 채운 뒤 작은 브러시로 가장자리를 잇는다. 넘친 곳은 빼기 브러시로 지운다.

안경테와 머리카락 주변은 한 번에 넓게 칠하지 않는다.

## 3. 역광 얼굴

어두운 얼굴 위에 방사형 그레이디언트를 놓고 효과가 안쪽에 있는지 확인한다. 마스크와 광도 범위를 교차해 어두운 부분만 남긴다. 머리카락과 배경이 포함되면 브러시로 뺀다.

얼굴 전체에 둥근 빛 테두리가 생기면 범위를 줄이고 전환과 밝기 강도를 확인한다.

## 4. 붉은 볼

피부 위를 브러시로 한정한다. 마스크의 교차 메뉴에서 색상 범위를 골라 볼의 붉은 중간톤을 찍는다. 입술과 코 주변을 확인하고 옆 사람과 붉은 옷을 뺀다. 겹쳐 보기를 끈 뒤 채도를 조금씩 낮춘다.

교차는 두 조건을 동시에 만족하는 부분이다. 추가를 누르면 범위가 넓어질 수 있다.

## 5. 단체와 하늘

빛이 다른 사람은 각자 별도 마스크를 만든다. 하늘은 위에서 아래로 선형 그레이디언트를 놓는다. 푸른 하늘이면 색상 범위와 교차하고 산등성이와 머리카락은 뺀다. 흐린 하늘에는 파랑을 강제로 넣지 않는다.

위치와 색이 모두 겹치면 범위 선택을 고집하지 말고 직접 빼거나 효과를 약하게 한다.

## 6. 포토샵 대안

Photoshop 27.8에서 선택을 해제하고 빠른 마스크를 켠다. 기본 표시에서 검정은 보호, 흰색은 선택이다. 인물 안쪽을 검정으로 칠했다면 일반 모드로 돌아와 현재 선택을 확인한다. 배경이 선택돼 있으면 선택을 반전한다.

표시 옵션에 따라 색 의미가 달라질 수 있다. 선택 경계만 믿지 말고 조정 결과를 확인한다.

## 7. 더 쉬운 대안

빠른 마스크가 헷갈리면 곡선 조정 레이어에 검은 마스크를 만들고 흰 브러시로 원하는 부분만 드러낸다. 잔머리는 약한 흐름으로 여러 번 칠한다. 단단한 안경테는 작은 브러시로 보호한다. 검정으로 잘못 칠한 효과를 숨긴다.

Memento 64의 과거 브러시 획은 당시 사진 전용이다. 다른 사진에 그대로 재사용하지 않는다.

## 8. 마지막 검수

보정 전후를 100%에서 대조한다. 귀와 안경, 손가락 사이, 두 사람 사이에 남은 틈을 확인한다. 전체 보기에서 얼굴만 떠 보이면 밝기를 줄인다. 실패한 영역과 수동으로 수정한 범위를 기록한다.

이번에는 수동 절차를 문서화했다. 실제 사진과 GPU 오류 상황에서의 실행은 미검증이다.

## 근거와 적용 한계

- [Adobe · 마스크 교차](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/masking.html)
- [Adobe · 빠른 마스크](https://helpx.adobe.com/photoshop/desktop/create-masks/layer-masks/create-a-temporary-quick-mask.html)
- [GitHub · 범위 마스크](https://raw.githubusercontent.com/darktable-org/dtdocs/3db66272dbed9e540514b0a8fdf117df12d749a8/content/darkroom/masking-and-blending/masks/parametric.md)
- [강의 · 22:57](https://www.youtube.com/watch?v=xnECvQ0wNBU&t=1377)
- [인물 경계 검수](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/docs/TRAVEL_MASK_EDGES_KO.md)
- [역광 피부 보정](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/docs/TRAVEL_SKIN_LIGHT_KO.md)
- [곡선 마스크](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/docs/PORTRAIT_DODGE_BURN_KO.md)

Everything You Need to Know About Masking in Lightroom Classic 영어 자동 자막 22:57~23:32를 확인했다. 22:57의 추가와 빼기로 할 수 없다는 설명은 기존 붓질 안의 특정 색만 선택하는 예에 한정한다. 23:17의 선택 도구는 색상 범위다. 광도 범위 응용은 별도 제안이다. 강의 화면을 직접 검토하지 않았다. darktable의 매개변수 마스크 문서에서 위치와 픽셀 값 조건의 차이를 확인했다. Lightroom과 동일한 알고리즘이라고 전제하지 않는다. 기존 브러시 기록 코드만 검토했고 새 자동화와 사진 편집은 실행하지 않았다.
