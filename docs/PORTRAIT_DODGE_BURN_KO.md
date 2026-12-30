# 포토샵 인물 리터칭과 피부 질감 보존

2026-12-30 · Windows Photoshop 2026 27.8 · [교육 목록](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/README.md)

## 1. 보존할 부분

같은 사진을 전체 보기와 100%로 비교한다. 한쪽 볼의 작은 잡티와 넓은 그림자를 구분한다. 요청된 일시적 잡티만 대상으로 삼는다. 점과 흉터, 주름, 눈매와 표정은 그대로 둔다.

평소 특징인지 판단하기 어려우면 제거하지 않는다.

## 2. 레이어 순서

아래부터 기존 편집용의 현상 결과, 빈 복구 레이어, 밝게·어둡게 곡선 두 장, 흑백 확인 레이어를 둔다. 흑백은 명암을 잠깐 살피는 용도다. 색 얼룩은 컬러 상태에서 따로 판단한다.

기존 편집용의 누적 보정과 복구 가능한 이전 상태를 보존한다.

## 3. 복구 브러시

빈 레이어에서 일반 복구 브러시를 선택한다. 샘플은 현재 및 이하로 설정한다. Alt를 누르고 같은 볼의 결이 비슷한 곳을 찍는다. 잡티보다 조금 큰 브러시로 짧게 작업하고 표본을 바꾼다.

흑백 확인 레이어를 끈 뒤 회색 자국이나 반복된 모공이 없는지 살핀다.

## 4. 두 개의 곡선

밝게 곡선은 중간톤을 조금 올리고 어둡게 곡선은 내린다. 두 레이어의 마스크를 각각 검게 만든다. Windows에서 흰 마스크 썸네일을 선택한 뒤 Ctrl+I로 반전한다. 흰색 브러시로 칠한 부분에만 효과가 나타난다.

칠하기 전에 사진이 달라지면 마스크와 선택된 썸네일을 확인한다.

## 5. 작은 명암 차이

부드러운 흰색 브러시로 어두운 얼룩은 밝게 마스크에, 밝은 반점은 어둡게 마스크에 칠한다. 강의의 흐름 1~2%는 연습용 출발점이다. 짧게 칠한 뒤 물러나서 확인하고 과하면 검은색으로 덜어낸다.

콧등과 볼의 자연스러운 빛이 사라지면 중단한다.

## 6. 경계 보호

눈꺼풀과 안경테, 입술 선을 가로질러 표본을 복사하지 않는다. 경계 양쪽은 따로 확인한다. 색 번짐이 생기면 해당 획을 취소하고 같은 쪽에서 다시 찍는다. 명암 차이만 남으면 곡선으로 조절한다.

질감이 남아 있는 부위에 넓은 흐림 효과를 적용하지 않는다.

## 7. 질감과 색 분리

피부 결은 정상이고 색만 다르면 피부 마스크의 색상 조정부터 검토한다. 복구 브러시와 곡선으로 해결되지 않을 때만 주파수 분리를 검토한다. 원래 정보가 사라진 곳은 별도로 표시한다.

다른 프로그램의 웨이블릿 단계나 흐림 반경을 그대로 옮기지 않는다.

## 8. 전후 비교

흑백 확인 레이어를 끄고 복구와 곡선 그룹을 번갈아 켠다. 100%에서 모공, 안경테, 색 경계를 본다. 화면에 맞춰 표정과 입체감을 비교한다. 저장했다면 같은 파일을 다시 열어 확인 레이어가 꺼져 있는지 본다.

설치 확인과 강의 검토를 마쳤다. 실제 인물 사진에 적용한 결과는 아직 검증하지 않았다.

## 근거와 검증 범위

- [Adobe · 복구 브러시](https://helpx.adobe.com/photoshop/using/tool-techniques/healing-brush-tool.html)
- [Adobe · 레이어 마스크](https://helpx.adobe.com/photoshop/desktop/create-manage-layers/color-adjustment-fill-layers/use-layer-masks-to-target-adjustment-or-fill-layers.html)
- [GitHub · 복제와 복구](https://raw.githubusercontent.com/darktable-org/dtdocs/master/content/module-reference/processing-modules/retouch.md)
- [Adobe · 곡선](https://helpx.adobe.com/photoshop/using/curves-adjustment.html)
- [YouTube · 02:48](https://www.youtube.com/watch?v=0d_OSi_790I&t=168s)
- [YouTube · 07:28](https://www.youtube.com/watch?v=0d_OSi_790I&t=448s)
- [YouTube · 08:29](https://www.youtube.com/watch?v=0d_OSi_790I&t=509s)

High-End Skin Retouch with Dodge & Burn in Photoshop 영어 자동 자막 02:48~03:05, 07:28~07:51, 08:28~08:37을 발췌 대조했다. 07:34와 07:37을 끊어 읽으면 마스크 효과가 반대로 해석된다. 두 구간을 이어 읽고 Adobe 마스크 안내와 대조해 검정은 숨김, 흰색은 표시로 정리했다. 흐름과 불투명도는 다른 조절값이다. 강의 화면과 전체 영상은 검토하지 않았다.

GitHub darktable의 복제와 복구 사례는 표본 위치와 대상 경계의 중요성을 이해하는 데 활용했다. 포토샵과 동일한 구현이라는 뜻은 아니다. 이 절차는 설치된 Photoshop 27.8의 기본 도구를 활용하는 제안이다. 실행 파일 버전만 확인했다. 새 자동화나 플러그인 설치, 개인 사진 적용은 수행하지 않았다.
