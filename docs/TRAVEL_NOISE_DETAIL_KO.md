# 여행사진의 노이즈 감소와 질감 보존

2026-12-30 · [교육 목록](https://github.com/gnogus-ux/PuzzleIsland-Education/blob/main/README.md)

## 1. 버전과 형식

설치된 Lightroom Classic 15.4.1과 기존 편집용 TIFF를 기준으로 한다. 세부 사항 패널의 수동 노이즈 감소를 먼저 쓴다. 일반 TIFF의 AI 노이즈 제거는 16.1부터 지원된다.

최신 도움말의 파일 형식 목록을 이전 버전에 그대로 적용하지 않는다.

## 2. 진단할 세 곳

보정된 노출에서 볼의 그늘과 검은 옷, 머리카락 경계를 각각 100%로 살핀다. 색이 튀는 작은 점과 밝기가 다른 입자를 구분한다. 한 방향으로 끌린 윤곽은 흔들림으로 따로 판단한다.

축소 화면에서 매끈해 보이는 것만으로 노이즈 감소를 끝내지 않는다.

## 3. 색 얼룩 줄이기

같은 색이어야 하는 그림자에서 보라색이나 녹색 점이 흩어져 있는지 확인한다. 색상 노이즈 감소를 조금씩 높인다. 가느다란 색 경계가 번지면 색상 세부 사항을 다시 조절한다.

입술 선과 안경테의 색이 주변 피부로 번지면 직전 값으로 돌아간다.

## 4. 밝기 입자 줄이기

볼의 그늘에서 밝고 어두운 입자가 거슬릴 때만 광도를 올린다. 광도 세부 사항을 높여 미세한 무늬가 돌아오는지 비교한다. 약간의 입자는 남겨도 된다.

머리카락이 뭉치거나 옷감의 결이 사라지면 광도부터 낮춘다.

## 5. 선명 효과 제한

Windows에서 Alt를 누르고 선명 효과의 마스킹을 움직인다. 흰 영역에 효과가 남고 검은 영역은 보호된다. 볼처럼 평평한 곳은 어둡게, 눈썹과 안경테는 밝게 보이는 지점을 찾는다. 키를 놓고 실제 사진을 확인한다.

피부의 잡티까지 또렷해지거나 안경테에 흰 선이 생기면 강도를 낮춘다.

## 6. 국소 보완

특정 그늘만 거칠면 얼굴 전체를 부드럽게 만들지 말고 그 부분만 선택한다. Photoshop 27.8에서는 복구 가능한 레이어에서 노이즈 감소 필터의 강도와 세부 묘사 유지를 비교한다.

고급 모드의 채널별 조정은 문제가 있는 채널을 관찰한 뒤에만 사용한다.

## 7. 기존 보정 확인

기존 선명도와 노이즈 감소 값을 먼저 읽는다. 과거 작업에 쓰인 플러그인을 그대로 재실행하지 않는다. 실내·역광·맑은 날 사진을 한 장씩 고르고 각 사진의 현재 상태를 기준으로 한 항목씩 비교한다.

한 장에서 잘 맞는 설정도 다른 카메라나 다른 노출의 사진에는 다시 시험한다.

## 8. 검수와 기록

원본 배율에서 피부와 머리카락을 보고 전체 보기에서 얼굴이 배경과 자연스럽게 이어지는지 확인한다. 기존 편집용에 누적한다. 적용 전 설정을 보존하고 변화가 없으면 불필요한 보정을 생략한다.

이번 학습은 문서와 자막, 설치 환경과 기존 현상값 확인까지다. 새 보정은 적용하지 않았다.

## 확인 근거와 한계

- [Adobe · 지원 형식](https://helpx.adobe.com/lightroom-classic/desktop/process-and-develop-photos/enhance-details.html)
- [Adobe · 세부 사항](https://helpx.adobe.com/lightroom-classic/help/retouch-photos.html)
- [Adobe · 포토샵 필터](https://helpx.adobe.com/photoshop/desktop/effects-filters/artistic-stylize-filters/reduce-image-noise-and-jpeg-artifacts.html)
- [GitHub · 광도와 색 분리](https://raw.githubusercontent.com/darktable-org/dtdocs/master/content/module-reference/processing-modules/denoise-profiled.md)
- [Adobe Research · 16.1](https://research.adobe.com/news/lightroom-expands-ai-powered-denoise-to-support-every-photo/)
- [YouTube · 03:55](https://www.youtube.com/watch?v=R0n5eOAajJ0&t=235s)
- [YouTube · 05:45](https://www.youtube.com/watch?v=R0n5eOAajJ0&t=345s)

Mastering Sharpen and Denoise in Lightroom Classic! 영어 자동 자막 중 03:55~04:45 및 05:45~06:47의 관련 문장을 발췌했다. 03:55의 radius masking 표현은 별도 슬라이더 이름으로 해석하지 않았다. Adobe 문서에서 Radius와 Masking은 다른 항목이다. 04:42의 흰색과 갈색은 건물의 색이며 마스크 표시색이 아니다. 06:02~06:18에 광도를 올린 뒤 질감이 줄어든다는 설명을 확인했다. 화면과 전체 영상은 검토하지 않았다.

Adobe Research의 버전 공지와 현재 지원 목록을 대조했다. darktable의 광도와 색 분리 방식은 진단 원칙만 참고했다. 위 단계는 설치 환경에 맞춘 적용 제안이며 새 필터의 실기 검증은 하지 않았다.
