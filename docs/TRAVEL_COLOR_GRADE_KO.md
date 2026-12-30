# 가족 여행사진의 영화적 색감과 피부색 보호

2026-12-30 · [교육 목록](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/README.md)

## 1. 기준 컷

촬영 장소와 광원이 같은 사진 중 피부와 흰 옷의 색이 자연스러운 한 장을 고른다. Lightroom Classic 15.4.1의 참조 보기에서 노출과 흰색 균형을 먼저 맞추고 현재 설정을 스냅샷으로 남긴다.

흰 구름이 이미 날아갔다면 색을 더해도 사라진 질감은 돌아오지 않는다.

## 2. 두 가지 빛

현상 모듈의 색상 등급 패널에서 그림자에는 차가운 색, 밝은 영역에는 따뜻한 색을 약하게 넣는다. 연습 예시로 그림자 H 205° · S 5, 밝은 영역 H 40° · S 4에서 시작한다. 중간톤과 광도는 우선 그대로 둔다.

수치는 새 연습용 제안이다. 기존 색보정이 있다면 덮어쓰지 말고 현재 값에서 비교한다.

## 3. 혼합과 균형

혼합은 명암 구간의 겹침을 조절한다. 왼쪽은 색이 더 분리되고 오른쪽은 전환이 부드러워진다. 균형은 음수에서 그림자색, 양수에서 밝은 영역의 색이 강조된다. 한 번에 하나만 바꾸며 얼굴을 확인한다.

얼굴이 주황색이면 밝은 영역의 채도를 낮춰 본다. 그림자색이 번지면 혼합과 균형을 다시 맞춘다.

## 4. 맑은 해변

바다의 청록과 햇빛을 받은 피부의 온도 차이를 살린다. 흰 파도와 구름을 기준으로 과한 색을 찾는다. 물만 더 푸르게 하고 싶으면 바다를 따로 마스킹하고 흰 포말과 인물을 뺀다.

안경테와 턱 아래까지 청록색이 돌면 전체 그림자색부터 줄인다.

## 5. 노을과 실내

노을은 원래 빛이 충분히 따뜻하면 밝은 영역의 색을 추가하지 않는다. 창가와 실내등이 섞인 사진은 얼굴에 드리운 색을 국소 보정한 뒤 전체 분위기를 정한다.

서로 다른 조명 아래에 있는 사람들의 피부를 같은 색으로 맞추지 않는다.

## 6. 포토샵 보완

Photoshop 27.8에서 색상 균형 조정 레이어를 만든다. 광도 유지를 켜고 원하는 명암 구간만 조절한다. 레이어 마스크로 피부와 흰 옷을 보호한다. 레이어를 껐다 켜며 색과 밝기 변화를 따로 살핀다.

라이트룸과 포토샵의 슬라이더 수치는 직접 대응하지 않는다. 같은 효과를 두 번 더하지 않는다.

## 7. 앨범 매칭

같은 광원에서 찍은 사진끼리만 색상 등급 설정을 공유한다. 기존 피부 마스크와 구도는 유지한다. 밝은 컷과 어두운 컷에서 같은 색이 다르게 보이면 개별 균형을 조절한다.

자동 동기화 전에 대상과 선택 항목을 확인한다. 노출과 자르기까지 복사하지 않는다.

## 8. 최종 비교

기준 컷과 나란히 보고 전체 분위기, 피부와 목의 연결, 흰색의 변화 순으로 점검한다. 100%에서 머리카락과 하늘 경계, 안경 반사, 그림자의 색 얼룩을 확인한다. 효과가 과하면 채도를 낮춘다.

기존 편집용과 원본을 보존한다. 이번에 제안한 색 조합은 사진에 적용해 검증하지 않았다.

## 근거와 적용 한계

- [Adobe · 색상 등급](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/image-tone-color.html)
- [Adobe · 색상 균형](https://helpx.adobe.com/photoshop/desktop/adjust-color/color-corrections/apply-color-balance-and-photo-filter-adjustments.html)
- [GitHub · 명암과 색](https://raw.githubusercontent.com/darktable-org/dtdocs/master/content/module-reference/processing-modules/color-balance-rgb.md)
- [Colin Smith · 02:37](https://www.youtube.com/watch?v=lkB0iAX4-r8&t=157s)
- [Colin Smith · 04:34](https://www.youtube.com/watch?v=lkB0iAX4-r8&t=274s)
- [앨범 색감 맞추기](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/docs/LIGHTROOM_COLOR_MATCH_KO.md)
- [역광 피부 보정](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/docs/TRAVEL_SKIN_LIGHT_KO.md)

Colin Smith의 Complete guide lightroom color grading tool 영어 자동 자막 02:37~03:05와 04:34~04:59를 발췌했다. 02:52의 변화가 없다는 표현은 앞뒤의 균형 조절 시연에 한정한다. Adobe 문서에서 균형의 방향과 혼합의 역할을 대조했다. 강의 화면을 직접 확인하지 않았다. 별도 Cinematic Look Preset 영상은 영어 자막을 확보하지 못해 근거에서 제외했다.

GitHub darktable color balance RGB 문서에서 명암 구간에 따른 선택 범위를 참고했다. 모듈의 구현이나 수치를 Lightroom으로 옮기지 않았다. 색상 각도와 채도는 자료의 인용값이 아닌 연습 제안이다.

PC 설치 버전과 기존 카탈로그의 색상 등급 관련 설정을 읽기 전용으로 확인했다. 기존 플러그인의 이전 작업은 재실행하지 않았다. 이번에는 색상 등급 동기화나 Photoshop 마스크의 자동화, 실제 사진의 결과를 검증하지 않았다.
