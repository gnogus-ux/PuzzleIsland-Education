# 유아 게임 사운드와 음악 · 재사용 검수 지침

2026-12-30 · 배포용 원음, 영상, 타사 코드 없이 확인 절차와 관찰만 기록한다.

## 매번 기록할 범위

화면을 조사할 때 소리와 음악도 검토한다. 영상·구간·실제 청취·신호 측정·자막·제약을 구분한다. 소리가 없는 파일, 볼륨이 작은 장면, 측정 실패, 청취하지 않은 구간을 구별한다. 직접 듣지 않은 악기·음색·대사·템포는 미확인이다. 사용자 음량과 음소거 상태를 변경하지 않는다.

## 10개 항목

- **배경음악** — 단어와 경쟁하지 않는 짧은 음색과 쉼을 비교한다. 원곡을 복제하지 않고 저작권을 확인한 오리지널 자료만 쓴다.

- **터치** — 입력이 확정될 때 한 번만 낸다. 취소·빈칸·연속 입력은 별도로 검사한다.

- **정답** — 첫 반응이 즉시 시작되는지, 마지막 잔향이 다음 말에 걸리지 않는지 확인한다.

- **오답** — 짧고 구별되는 낮은 단일 반응을 시험한다. 큰 소리로 놀라게 하지 않는다.

- **목소리** — 한영을 따로 검사한다. 첫 자음과 끝소리, 숨, 같은 말 반복 피로를 기록한다.

- **환경음** — 실사 원음과 추가한 분위기 소리를 구분한다. 실제 울음이 없는 종에는 대체 울음을 붙이지 않는다.

- **전환음** — 한 동작에 한 번 재생한다. 실제 객체가 움직이는 시각과 시작·종료를 맞춘다.

- **믹싱** — 말소리와 동물 단서를 우선한다. gain 자동화의 시정수는 완전히 낮아지는 시간이 아니다.

- **공간감** — 동작의 이동 방향을 따르되 모노 합산 후에도 단서를 들을 수 있어야 한다.

- **모바일** — 첫 동작으로 오디오를 활성화하고 홈·잠금·복귀와 빠른 재입력에서 중복과 잔음을 검사한다.

## 앱 영상 8편 · 에고 브라우저

각 시작점에서 0·2·4·6초의 화면을 검토했다. 영상 소리를 직접 청취하지 않고 화면과 혼합 신호만 비교했다. 유튜브 음원 파일을 받거나 소리를 복제하지 않았다. 자막 전체와 말소리·음악·효과음 분리는 미검토다. 재생 중 약 50ms마다 1024개 표본 RMS를 dBFS로 환산하고 초 단위로 모아 정렬한 가운데 값(짝수는 위쪽)을 적었다. 시작 시각에 멈춘 값은 제외했다. −100은 계산 하한이다. 기기 음압·LUFS·앱별 원래 볼륨 비교에 쓸 수 없다.

- [코코비](https://www.youtube.com/watch?v=wuvH6h5q5KQ&t=50s) · 50~56초 아기들의 눈과 표정이 바뀌고 작은 장식이 나타난다. 초별 dBFS -29 / -20 / -25 / -30 / -23 / -21. 시험안 — 여러 반응이 겹쳐도 선택한 한 곳에만 효과음을 준다.

- [BabyBus](https://www.youtube.com/watch?v=DyV4TPPhpfY&t=45s) · 45~51초 파란 도구가 재료 위와 병 쪽을 오간다. 초별 dBFS -28 / -28 / -24 / -23 / -28 / -21. 시험안 — 드래그 도중보다 도구가 닿을 때 한 번만 소리를 낸다.

- [Sago Mini World](https://www.youtube.com/watch?v=ZoXssejuMx0&t=22s) · 22~28초 풍선이 나타났다 사라지고 두 친구의 표정이 달라진다. 초별 dBFS -25 / -21 / -20 / -27 / -22 / -18. 시험안 — 사건 하나에 대표음 하나를 두고 친구는 표정으로 반응한다.

- [Pok Pok](https://www.youtube.com/watch?v=-Sdb_ohErJA&t=95s) · 95~101초 거리의 구도가 바뀐다. 작은 레벨의 구간이 이어진다. 초별 dBFS -69 / -45 / -56 / -58 / -58 / -60. 시험안 — 탐색 중 소리가 비어 있는 안도 비교한다. 원래 앱 음량은 미상이다.

- [Lingokids](https://www.youtube.com/watch?v=opOenXjygnI&t=20s) · 20~26초 판다가 수조 앞에 있고 도구 줄이 사라진다. 초별 dBFS -19 / -20 / -27 / -18 / -18 / -18. 시험안 — 말할 때 배경음을 낮춘 뒤 발음 끝에서 천천히 복원한다.

- [Bimi Boo](https://www.youtube.com/watch?v=2VzBgrZzdSU&t=54s) · 54~60초 두 동물 옆에 선글라스가 보인다. 초별 dBFS -19 / -23 / -26 / -22 / -22 / -27. 시험안 — 착용 완료와 동시에 짧은 재질음을 주는 안을 시험한다.

- [My Talking Tom](https://www.youtube.com/watch?v=ovn_WM6PSWo&t=30s) · 30~36초 식탁에서 다른 방으로 바뀐다. 33~34초 표본은 측정 하한이다. 초별 dBFS -26 / -26 / -99 / -100 / -100 / -35. 시험안 — 전환 전에 한 번 쉬어 본다. 무음이 게임 연출인지 편집인지는 불명이다.

- [Khan Academy Kids](https://www.youtube.com/watch?v=e70gilryUik&t=50s) · 50~56초 보라색 물건이 같은 색 표식 아래로 모인다. 52초 레벨이 내려간다. 초별 dBFS -22 / -25 / -36 / -32 / -23 / -23. 시험안 — 울음이나 단어가 들릴 동안 부가 효과를 보류한다.

## 제작 강좌 6편

화면 3장씩과 보이는 일부 자막을 대조했다. 직접 청취와 전체 해설 검토는 하지 않았다. 아래 적용안은 강의의 수치나 설정을 재현한 결과가 아니다.

- [Web Audio 합성](https://www.youtube.com/watch?v=yfscQFZcGIc&t=372s) · 372·923·1438초. 코드 편집과 프로젝트 화면. 짧은 반응음의 발생·감쇠·종료를 각각 검사한다.

- [WIRED 폴리](https://www.youtube.com/watch?v=0GPGfDCZ1EE&t=34s) · 34·84·132초. 손에 든 재료와 바닥 상자를 바꾼다. 직접 녹음할 때 재질·거리·세기를 따로 바꾼다.

- [대사 덕킹](https://www.youtube.com/watch?v=qh-WBF7AV8s&t=11s) · 11·29·45초. 편집 타임라인과 음량 조정 화면. 대사 시작과 끝을 기준으로 배경 레벨을 기록한다.

- [반복 경계](https://www.youtube.com/watch?v=ffsQM6_axdI&t=72s) · 72·179·279초. 파형과 선택 영역이 바뀐다. 끝과 처음을 이어 들어 끊김과 박자 간격을 구분한다.

- [GameSynth 변주](https://www.youtube.com/watch?v=zeHqLyKdndE&t=56s) · 56·140·218초. 곡선과 연결 노드가 보인다. 재질은 유지하고 길이 또는 세기 한 가지만 바꾼다.

- [공간 음향](https://www.youtube.com/watch?v=JYCQCLwbmHM&t=74s) · 74·185·288초. 코드와 통화 화면이 보인다. 정답 단서는 중앙을 유지하고 장식에만 좌우 이동을 쓴다.

## 구현 근거

- MDN [사용자 입력과 오디오 활성화](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Best_practices) · [음량 시간 제어](https://developer.mozilla.org/en-US/docs/Web/API/AudioParam/setTargetAtTime) · [좌우 배치](https://developer.mozilla.org/en-US/docs/Web/API/StereoPannerNode) · [반복 재생](https://developer.mozilla.org/en-US/docs/Web/API/AudioBufferSourceNode/loop). 반복 옵션만 켜서는 경계의 이음이 보장되지 않는다.

- [Tone.js 15.5.115](https://github.com/Tonejs/Tone.js/blob/1c08fdaf778c36cdacca45cbabd145a36750bc72/package.json) dev 고정 커밋, [MIT 표기](https://github.com/Tonejs/Tone.js/blob/1c08fdaf778c36cdacca45cbabd145a36750bc72/LICENSE.md). [Panner](https://github.com/Tonejs/Tone.js/blob/1c08fdaf778c36cdacca45cbabd145a36750bc72/Tone/component/channel/Panner.ts)에서 StereoPannerNode 연결, [Param](https://github.com/Tonejs/Tone.js/blob/1c08fdaf778c36cdacca45cbabd145a36750bc72/Tone/core/context/Param.ts)에서 자동화 이벤트, [Player](https://github.com/Tonejs/Tone.js/blob/1c08fdaf778c36cdacca45cbabd145a36750bc72/Tone/source/buffer/Player.ts)에서 반복 구간 필드를 확인했다. 구현 일부의 정적 대조이며 라이브러리 도입·실행은 하지 않았다.

## 오리지널 제작과 검증

직접 폴리를 제작하면 같은 재료의 가벼운 접촉·강한 접촉·방 소리를 따로 녹음한다. 충격과 마찰의 앞부분을 보존하고 꼬리의 잡음만 정리한다. 합성 효과는 짧은 어택과 감쇠를 분리하고 피크·중첩을 확인한다. 음악은 장면의 목적과 쉬는 구간을 먼저 정하고 직접 만든 리듬과 음색으로 별도 시안을 만든다. 기존 곡·음원·캐릭터 음성을 복제하지 않는다. 루프 2회, 모노, 작은 스피커, 말과 동시 재생 조건에서 반복 경계를 대조한다. 조건별로 변수를 하나씩 바꾼다.

PC Chrome 159.0.8154.113의 오프라인 재생 이벤트, FFmpeg 9.1의 로컬 파일 디코딩, Python 3.10.6 수치 검사와 로컬 표본 청취를 구분했다. 실제 휴대폰·아동 피로도·직접 폴리 녹음·새 음악 제작은 미검증이다.

## 2027-01-01 · 강아지 울음 단서와 이름 사이의 간격

- [ButtonBass](https://www.buttonbass.com/animal-soundboard.html) 웹판 Dog Bark 두 번 클릭. 단독 클립 직접 청취에서 짧은 한 번의 짖음. 파일 디코딩 길이 0.27초, 브라우저 재생 버퍼 약 0.22초. 함께 관측된 1.74초 버퍼는 출처 미확인으로 제외.
- [Kishu Play](https://www.kishuplay.com/animal-sounds.html) 웹판 Dog 두 번 클릭. 합성 요청을 가로채 두 번의 의성어와 자기소개 문장을 확인했다. 실제 개 녹음으로 오인하지 않는다. 음색과 배경음악은 미확인.
- [Sound Touch](https://apps.apple.com/us/app/sound-touch/id348094440) 사진·소리·다국어 음성, [Dog Sounds](https://play.google.com/store/apps/details?id=com.dogsounds.kuce) 품종별 여러 녹음과 사진은 스토어 설명만 검토. 앱 직접 청취와 교육 효과는 미검증.
- [유튜브 동물 퀴즈](https://www.youtube.com/watch?v=M_MQVGGSQ10&t=772s) 12분52~56초 강아지 두 마리, 57초 돼지 장면. 초당 한 장 화면 기준. 자동 자막에 동물명이 없어 화면으로 확인. 배경음악·울음은 미청취. [Audacity 강좌](https://www.youtube.com/watch?v=yzJ2VyYkmaA&t=1209s) 20분09~15초 영어 자막에서 음악을 끄고 음성을 분리 청취하는 절차를 확인. 해당 강좌가 울음 간격을 제시한 것은 아니다.
- [Mixkit](https://mixkit.co/free-sound-effects/dog/) Dog barking twice 편집본 직접 청취·측정. 16kHz 모노, 10ms RMS가 최대 구간보다 20dB 이내인 구간을 모으고 80ms 미만 틈은 합친다. 총 1.76초 중 0.10~0.29초와 0.91~1.12초가 두드러진다. 사이 0.62초, 뒤 0.64초는 잔향과 낮은 신호를 포함해 완전 무음으로 단정하지 않는다.
- 시험 제안. 짧은 두 번의 멍멍을 하나의 단서로 묶고 간격 0.18~0.25초, 끝 여유 0.12~0.18초부터 비교한다. 이름은 울음 뒤에만 붙이고 문제에서는 이름을 숨긴다. 음악을 끈 상태와 실제 믹스에서 구분감·잘림·연타 중첩을 확인한다. 한 번 짖기와 두 번 짖기를 같은 음량·그림으로 비교해 첫 선택과 다시 듣기를 별도로 기록한다. 아동 선호나 정답률 우위는 미확인. 타사 녹음은 재사용하지 않는다.
