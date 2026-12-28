# 미국 영어 단어 발음과 캐릭터 연기 검수

2026-12-28. 미국 영어를 이번 비교 기준으로 삼았다. 지역 차이나 자연스러운 약화 자체를 오류로 정하지 않는다. 한국어 음차로 영어 발화를 지시하지 않는다.

## 학습 근거와 범위

- [CMU 발음사전 고정판](https://github.com/cmusphinx/cmudict/blob/74790861f652b15e4ac49015a90074ad62a27690/cmudict.dict)의 16개 단어와 복수 발음 항목을 대조했다. 아래는 교육 검수용으로 정리한 넓은 IPA 예시다. 자동 음소 정렬 결과가 아니다.
- 표의 Cambridge 미국식 표제어 발음을 직접 청취했다. 15개는 대상 단어와 같은 형태다. grapes는 복수형 음성에 접근하지 못해 단수 grape를 듣고 복수형 끝소리는 CMU 표기로 확인했다. 사전 음원을 저장·재배포하거나 모델 훈련에 사용하지 않았다.
- [British Council의 단어 강세 설명](https://www.teachingenglish.org.uk/professional-development/teachers/knowing-subject/word-stress)을 참고했다. 강세 위치와 약음절을 함께 검수한다. 질문의 끝 억양이 올라가는 것과 단어의 강세가 이동하는 것은 구분한다.

## 단어별 청취표

|단어와 사전 링크|목표 발음 예시|먼저 들을 부분|
|---|---|---|
|[apple](https://dictionary.cambridge.org/pronunciation/english/apple)|/ˈæpəl/|첫 모음에 강세. 뒤는 짧은 약모음과 l 또는 음절을 이루는 l. 두 번째 모음이 독립된 강한 오처럼 길어지지 않게 한다.|
|[banana](https://dictionary.cambridge.org/pronunciation/english/banana)|/bəˈnænə/|가운데 음절에 강세, 양쪽 모음은 약하게.|
|[pear](https://dictionary.cambridge.org/pronunciation/english/pear)|/pɛr/|한 음절. bear와 첫 자음 대조.|
|[strawberry](https://dictionary.cambridge.org/pronunciation/english/strawberry)|/ˈstrɔˌbɛri/|첫 자음군 사이에 모음을 끼우지 않고 첫 부분에 주강세.|
|[grapes](https://dictionary.cambridge.org/pronunciation/english/grape)|/ɡreɪps/|한 음절. 복수의 /s/가 /p/ 뒤에서 끊기지 않는지 확인. 링크는 단수.|
|[peach](https://dictionary.cambridge.org/pronunciation/english/peach)|/pitʃ/|끝 /tʃ/ 뒤 별도 모음 금지.|
|[orange](https://dictionary.cambridge.org/pronunciation/english/orange)|/ˈɔrɪndʒ/|첫 음절 강세, 둘째 모음은 /ə/ 변이도 허용. 끝 /dʒ/ 확인.|
|[melon](https://dictionary.cambridge.org/pronunciation/english/melon)|/ˈmɛlən/|첫 모음과 약한 마지막 음절의 대비.|
|[rabbit](https://dictionary.cambridge.org/pronunciation/english/rabbit)|/ˈræbɪt/|첫 /ɹ/와 /w/ 구분, 첫 모음 강세. 둘째 모음은 /ə/ 변이도 있다. 끝 /t/가 크게 터지지 않아도 된다.|
|[duck](https://dictionary.cambridge.org/pronunciation/english/duck)|/dʌk/|한 음절. dog와 모음 및 끝소리를 함께 비교.|
|[cat](https://dictionary.cambridge.org/pronunciation/english/cat)|/kæt/|apple과 같은 /æ/를 확인하고 끝 자음 뒤 음절 추가 금지.|
|[dog](https://dictionary.cambridge.org/pronunciation/english/dog)|/dɔɡ/|지역에 따라 모음이 다르다. duck과 구별해 듣는다.|
|[pig](https://dictionary.cambridge.org/pronunciation/english/pig)|/pɪɡ/|짧은 /ɪ/와 한 음절 유지.|
|[bear](https://dictionary.cambridge.org/pronunciation/english/bear)|/bɛr/|첫 /b/가 pear의 /p/와 구별되는지 확인.|
|[tiger](https://dictionary.cambridge.org/pronunciation/english/tiger)|/ˈtaɪɡɚ/|첫 이중모음에 강세, 끝은 약한 r 계열 모음.|
|[cow](https://dictionary.cambridge.org/pronunciation/english/cow)|/kaʊ/|이중모음을 한 음절로 이어 말한다.|

## 제작과 탈락 기준

1. 영어 단어만 같은 화자의 영어 발화로 먼저 녹음한다. 한국어 대사와 웃음은 별도 트랙으로 둔다. 질문과 대답은 단어 강세가 유지되는 범위에서 억양만 바꾼다.
2. 대상 언어 검수자가 화면·원고 없이 들은 말을 먼저 적는다. 이후 사전과 대조하고 첫 자음, 강세 모음, 약음절, 끝 자음, 추가 음절 여부를 기록한다. 같은 단어를 알고 다시 듣는 검토는 독립 받아쓰기와 구분한다.
3. 사전 발음의 유효한 변이와 녹음 잘림을 구별한다. 약음절을 빠르게 재생해도 모음 종류가 틀렸다면 재녹음한다. 무성 마찰음과 자음 폐쇄를 무음으로 일괄 삭제하지 않는다.
4. 기본 발음, 캐릭터 연기, 효과음 혼합본 순으로 비교한다. 실패한 첫 단계부터 수정한다. 장난이 재미있어도 단어가 다르게 들리면 해당 학습용 클립은 보류한다.
5. 기록 양식은 언어·단어·역할·원고 미공개 여부·들은 말·의심 구간·허용 변이·판정·재시험으로 한다. 음높이나 파일 길이만으로 합격시키지 않는다.

[상위 스킬](../SKILL.md)
