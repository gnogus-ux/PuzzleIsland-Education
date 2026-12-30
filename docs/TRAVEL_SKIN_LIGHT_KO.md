# 역광 단체사진의 피부 붉은기 보정

2026-12-30 · [교육 목록](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/README.md)

## 1. 설치 환경

Lightroom Classic 15.4.1에서 기존 편집용을 연다. 복구용 스냅샷을 남긴다. Photoshop 2026 27.8은 안경이나 입술 주변의 경계를 더 정밀하게 다듬어야 할 때 사용한다.

설치 버전 확인과 새 보정 절차의 실기 검증은 구분한다.

## 2. 빛부터 맞추기

같은 빛 아래에서 볼, 목, 회색 옷을 비교한다. 전체가 붉으면 흰색 균형부터 확인한다. 역광에서 얼굴 한쪽만 어두우면 사람 마스크와 선형 그레이디언트를 교차해 그늘만 밝힌다.

검은 옷이나 이미 밝은 얼굴까지 뜨면 범위를 줄인다.

## 3. 피부만 고르기

단체 사진은 한 사람씩 얼굴 피부를 고른다. 겹쳐 보기로 누락과 번짐을 확인한다. 입술과 안경테를 브러시로 뺀다. 자동 선택이 실패하면 좁은 브러시로 피부만 지정한다.

붉은 겹쳐 보기를 끈 뒤 실제 피부색을 판단한다.

## 4. 포인트 색상

마스크 안의 포인트 색상에서 반사광을 피해 붉은 볼의 중간톤을 찍는다. 채도를 조금 낮춘다. Range로 대상 색의 경계를 정하고 Variance로 유사색에 미치는 폭을 살핀다.

입술이 창백해지거나 볼에 얼룩이 생기면 표본과 범위를 다시 잡는다.

## 5. 사람별 비교

밝기 조정만 켠 상태와 피부색 조정까지 켠 상태를 같은 배율에서 비교한다. 원래의 혈색과 사람별 피부색 차이는 남긴다. 옆 사람, 붉은 옷, 배경 간판이 변하는지 확인한다.

한 사람의 보정값을 일행 전체에 복사하지 않는다.

## 6. 포토샵 보완

기존 편집용의 현상 결과를 유지한 채 복구 가능한 작업 레이어에서 시작한다. 색조·채도 조정 레이어의 마스크를 피부로 제한한다. 빨강 계열의 조정 구간과 전환 폭을 다듬는다.

100%에서 코 옆과 안경 가장자리에 색 경계가 보이면 전환 폭을 재조정한다.

## 7. 자동화 경계

설치된 Memento 64의 이전 기록에서 사진별 현상값 적용과 검수용 렌더링을 확인했다. 기존 실행 파일은 과거 작업 대상에 묶여 있다. 새 작업에서는 대상과 현재 설정을 다시 확인한다.

사람별 피부 선택과 포인트 색상 자동 적용은 미검증이다. 기존 작업을 그대로 재실행하지 않는다.

## 8. 검수와 기록

실내와 야외, 역광에서 한 장씩 시험한다. 얼굴과 목의 연결, 입술과 안경테, 옆 사람을 확인한다. 같은 크기의 앨범 보기와 100% 확대를 모두 확인한다. 원본과 기존 완성본은 보존한다.

이번 학습은 자료 검토와 설치 확인까지다. 사진을 변경하지 않았다.

## 근거와 해석

- [Adobe · 포인트 색상](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/color-mixer.html)
- [Adobe · 마스크 교차](https://helpx.adobe.com/lightroom-classic/help/masking.html)
- [Adobe · 색조와 채도](https://helpx.adobe.com/photoshop/using/adjusting-hue-saturation.html)
- [GitHub · 색상 전환](https://raw.githubusercontent.com/darktable-org/dtdocs/master/content/module-reference/processing-modules/color-zones.md)
- [Nancy Smiley · 00:20](https://www.youtube.com/watch?v=FoLPib_c0YU&t=20s)
- [Park Cameras · 06:04](https://www.youtube.com/watch?v=0oROa772Cf8&t=364s)
- [기본 실전 가이드](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/docs/TRAVEL_RETOUCH_FIELD_KO.md)

Nancy Smiley 강의 영어 자동 자막 00:01~01:32를 검토했다. 00:20~00:45는 피사체 마스크와 채도 감소, 00:48~01:04는 유사색 조절이다. 01:16~01:23 전후 비교는 화면에 접근할 수 없어 효과를 판정하지 않았다. 강의의 색을 섞는다는 표현을 일괄 평탄화로 해석하지 않는다. Adobe 설명에 따라 Variance와 Range를 구분한다.

Park Cameras 영어 자동 자막 06:04~06:09에서 피사체와 선형 그레이디언트 교차를 대조했다. 한 사람의 얼굴 피부로 좁히는 절차는 단체 사진용 응용 제안이다. darktable color zones의 색 전환 경고는 검수 기준으로만 사용한다. Lightroom과 같은 알고리즘이라고 가정하지 않는다.

설치 파일과 플러그인 선언, 과거 렌더 기록을 확인했다. 이번에 새로 실행한 보정은 없다. 메뉴 구성이 다르면 확인된 마스크와 국소 채도부터 시험한다.
