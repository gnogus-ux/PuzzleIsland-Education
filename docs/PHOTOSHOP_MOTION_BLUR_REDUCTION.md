# Photoshop에서 약한 카메라 흔들림 줄이기

이 절차는 한 방향으로 번진 가장자리의 인상을 약하게 만드는 제한적 보정입니다. 초점이 크게 나갔거나 여러 방향으로 흔들린 사진에서 사라진 디테일을 되살리지는 못합니다. 결과는 반드시 새 파일로 저장합니다.

## 적용 범위와 준비

Adobe Photoshop 2026 버전 27.8.0.13에서 `Filter > Sharpen > Smart Sharpen`과 `Remove: Motion Blur` 선택 항목을 UI에서 확인했습니다. 이 기능이 보인다는 사실은 모든 사진에서 흔들림이 복구된다는 뜻이 아닙니다. 이 문서는 약한 방향성 흔들림을 별도 사본에서 조심스럽게 평가하는 절차입니다.

1. 원본을 복사한 새 파일이나 별도 저장 사본으로 엽니다. 원본 파일을 덮어쓰지 않습니다.
2. 레이어를 복제한 뒤 `Convert to Smart Object`를 사용합니다. 필터 결과를 다시 조정하거나 끌 수 있도록 작업을 비파괴로 유지합니다.
3. 확대율을 100%로 두고 사진의 얼굴, 글자, 가는 선, 잎과 가지, 매끈한 영역을 확인합니다. 화면 맞춤 보기만으로 선명도를 판단하지 않습니다.
4. 서로 다른 고대비 가장자리에 같은 방향의 잔상이나 꼬리가 있는지 봅니다. 흔들림 방향이 분명하지 않으면 임의의 각도를 지정하지 않습니다.

## Smart Sharpen 평가 순서

1. `Filter > Sharpen > Smart Sharpen`을 엽니다.
2. `Remove`에서 `Motion Blur`를 고릅니다. 현재 버전 UI에서 각도 입력이 보이면 원본 가장자리의 번짐 방향을 근거로만 설정합니다. 자동으로 맞는다고 가정하지 않습니다.
3. Amount와 Radius를 낮은 쪽에서 시작해 조금씩 조정합니다. 사진 크기, 번짐 폭, 노이즈, 기존 선명화 정도에 따라 적절한 값이 다르므로 정해진 숫자를 복사하지 않습니다.
4. Reduce Noise는 노이즈가 도드라질 때만 필요한 만큼 적용합니다. 과하게 올리면 작은 무늬와 피부 질감까지 뭉개질 수 있습니다.
5. 미리보기를 켰다 끄며 동일한 100% 영역을 비교합니다. 가장자리가 또렷해졌는지뿐 아니라 새 윤곽선, 후광, 거친 노이즈, 두 겹으로 보이는 선, 인공적인 피부·잎 질감이 생겼는지도 확인합니다.
6. 얼굴과 가는 디테일이 부자연스러워지거나 뚜렷한 개선이 없으면 취소합니다. 화면 맞춤 보기에서도 전체 사진의 자연스러움과 주변부 아티팩트를 다시 봅니다.
7. 개선이 분명하고 자연스러울 때만 Smart Object의 Smart Filter로 유지하고, 새 이름으로 JPEG를 내보냅니다. 가능하면 레이어가 남은 PSD도 별도 보존합니다.

## 조정 항목을 읽는 법

| 항목 | 확인할 점 |
|---|---|
| Amount | 가장자리 대비를 얼마나 강조할지 정합니다. 너무 높이면 테두리와 노이즈가 튑니다. |
| Radius | 강조가 퍼지는 폭을 정합니다. 너무 크면 넓은 후광과 두꺼운 윤곽이 보입니다. |
| Reduce Noise | 작은 명암 변화를 억제합니다. 노이즈는 줄어도 미세 질감이 사라질 수 있습니다. |
| Motion Blur angle | 방향성 흔들림을 모델링하는 방향입니다. 사진 속 잔상 방향을 근거로 결정하고, 근거가 없으면 각도를 추측하지 않습니다. |

수치는 입력 시작점이 아니라 비교를 위한 조절값입니다. Amount를 키우는 것이 정보를 복원하는 것은 아니며, Radius나 노이즈 억제가 과하면 사진의 실제 결을 해칠 수 있습니다.

## 중단 기준과 한계

- 얼굴·건물·배경마다 흐림 방향이 크게 다르면 전역 한 번의 필터가 잘 맞지 않을 수 있습니다.
- 초점 이탈, 강한 흔들림, 압축 블록, 이미 과도하게 매끈해진 표면은 Smart Sharpen만으로 복구할 수 없습니다.
- 미세한 글자나 모발이 실제로 새로 생긴 것처럼 보이면 보정이 아니라 아티팩트일 수 있습니다.
- 약한 개선을 보여주지 못하거나 후광·노이즈·이중 윤곽이 생기면 적용하지 않습니다.
- 유료 AI 선명화나 사진 업로드가 필요한 외부 기능은 이 로컬 절차에 포함되지 않습니다.

## 학습 자료와 교차 확인

- Adobe, [Sharpen controls with Smart Sharpen](https://helpx.adobe.com/photoshop/desktop/effects-filters/smart-filters/sharpen-controls-with-smart-sharpen.html): Smart Object, 100% 확인, Smart Sharpen 경로와 Amount·Radius·Reduce Noise·Remove 방식.
- Cambridge in Colour, [Sharpening Using an Unsharp Mask](https://cdn.cambridgeincolour.com/tutorials/unsharp-mask.htm): 선명화가 가장자리 대비를 올리는 과정이며 Amount·Radius·Threshold의 부작용과 후광을 다룸.
- MIT Computational Photography, [Neighborhood operations and convolution](https://people.csail.mit.edu/fredo/comp-photo-book/03-basic-image-processing-and-isp-06-neighborhood-operations-and-convolution.html): 흔들림 모델과 디블러의 역문제·공간에 따라 다른 흐림을 다룸.

Adobe 도움말은 조작 항목을 설명하지만 특정 사진의 성공을 보장하지 않습니다. 일반 선명화 자료는 모션 블러 제거 알고리즘과 동일하지 않으며, 컴퓨터 비전 자료는 실제 Photoshop 출력 품질을 검증하지 않습니다. 학습 범위와 실제 UI 관찰은 함께 기록된 학습 JSON에서 구분합니다.
