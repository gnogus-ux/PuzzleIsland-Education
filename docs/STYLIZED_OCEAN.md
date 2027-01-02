# 스타일화 바다의 여덟 효과
[원 영상](https://youtube.com/shorts/zgC9NXijMAk) 0~36초 중 3초 간격 화면 표본과 작성자 설명 대조. 약 4초 평면, 7초 파형, 10~17초 바닥 비침과 빛, 19~26초 거품·항적·공중 물방울, 28초 이후 전후 비교. 음성 미검토. 프레넬 강도와 수심 계산 방식은 화면만으로 확정하지 않는다.

- 거스트너 파도는 수평·수직 변위를 함께 주고 해안에서 감쇠한다. [GPU Gems 1장](https://developer.nvidia.com/gpugems/gpugems/part-i-natural-effects/chapter-1-effective-water-simulation-physical-models)
- 굴절은 바닥 좌표를 움직이고 수심에 따라 바닥이 사라지게 한다. 코스틱은 얕은 바닥에만 남긴다. [HDRP 17.0.4](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@17.0/manual/water-caustics-in-the-water-system.html)
- 프레넬은 시선과 법선 사이 각도로 조절한다. 거품은 물 표면, 항적은 이동 경로, 물보라는 공중 물방울로 분리한다. [Crest master 셰이더](https://github.com/wave-harmonic/crest/tree/master/crest/Assets/Crest/Crest/Shaders) 중 OceanEmission, OceanFoam, AnimWavesGerstnerBatchGeometry 확인. 코드와 자산 전재 없이 원리를 적용한다.
- 수심을 해안 거리로 근사하거나 가상 바닥을 쓰면 실제 깊이 버퍼 굴절과 구별해 명시한다. 얕은 곳과 깊은 곳, 정면과 사선, 이동과 정지, 육지 통과, 맵 전환 후 잔상, 청크 경계를 검사한다.

검수 사례 · 32×32 시험에서 수면 입력, 항적 생성과 소멸, 지형 복원 확인. 선체 충돌은 미검증.
