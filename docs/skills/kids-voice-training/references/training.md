# 음성 모델 실습과 근거

2026-12-28. 공용 교육 목록과 아동 게임 언어·목소리 지침을 먼저 검토했다. 음향 보정 학습과 화자 훈련을 분리해 보완했다.

## 원본 대조

1. [Supertone Supertonic 2 모델](https://huggingface.co/Supertone/supertonic-2/tree/75e6727618a02f323c720cba9478152d4bc16ca4)과 [사용 조건](https://huggingface.co/Supertone/supertonic-2/blob/75e6727618a02f323c720cba9478152d4bc16ca4/LICENSE). ONNX 구성과 기본 스타일을 확인했다. 출력 활용과 모델 재배포 조건을 구분한다. 원본과 파생물 사용 제한을 확인하며 아동 대상 유해 이용을 배제한다.
2. [공식 Python 구현](https://github.com/supertone-inc/supertonic/blob/1e9799e964ea4c0dad7cde993b65c3c813a7b373/py/helper.py)의 문자 정규화, 언어 태그, 길이 예측, 잠재 표현과 보코더 입력을 대조했다. 추론 과정만으로는 훈련이 되지 않는다.
3. [PyWORLD](https://github.com/JeremyCCHsu/Python-Wrapper-for-World-Vocoder)의 기본주파수 추정 방식을 참고해 DIO와 StoneMask를 실행했다. 짧은 단어는 검출 실패와 음높이 추정 오류가 가능하다.
4. [Ridge 회귀 목적함수](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Ridge.html)를 참고했다. 실습에서는 NumPy 선형방정식으로 두 출력의 계수를 계산하고 절편은 규제하지 않았다.
5. [Piper 학습 안내](https://github.com/rhasspy/piper/blob/master/TRAINING.md)는 대본·음성 대응과 전처리 비교 자료다. 해당 엔진과 화자 적응은 실행하지 않았다.

## 실습에서 확인한 것

Windows CPU에서 고정 TTS를 한국어와 영어로 실행하고 합성 단어·감탄 54건을 이용해 7개 입력과 2개 출력의 운율 보정기를 학습했다. 목표는 설계자가 정한 역할별 음높이와 발화 파일 길이다. 17건은 조정에 사용했다. 의미 두 개의 별도 한영 4건에서 목표 대비 중앙 기본주파수 평균 절대오차는 53.39에서 17.78Hz로, 전체 길이 오차는 0.276에서 0.038초로 줄었다. 한 단어는 목표 음높이를 넘었다.

초기 출력에서 거의 무음인 단어를 직접 청취로 발견했다. 유성 프레임 수만으로 통과시키지 않고 활성 신호 비율과 최대 진폭을 검사한 뒤 제한된 시드에서 다시 합성했다. 단어에 따라 음색 변화가 남았다. 같은 음원을 두고 원음과 보정음을 교대로 청취했다. 실험 설계상 목표와 가까워져도 발음 교정, 화자 일치, 아동 선호를 입증하지 않는다. 음원·개인 데이터·프로젝트 가중치는 공개하지 않았다.

[훈련 절차](../SKILL.md)
