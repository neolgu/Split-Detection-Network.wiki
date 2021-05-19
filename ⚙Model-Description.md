# Description

이를 위해 저희는 입력된 이미지가 Gan으로 제작되었는지, Non-Gan으로 제작된 이미지인지를 먼저 구분하는 판별기를 선행 학습시킨 후, 이를 통해 판별된 이미지들을 그 생성 방식에 따라 최적화된 Classifier model로 이미지를 보내서 최종적으로 Real Image인지, Fake Image인지를 판별하는 구조를 만들었습니다.

## Detector
![Model_Structure1](https://user-images.githubusercontent.com/57447946/118762294-ef17c780-b8b0-11eb-84c4-cf2ca6d07d91.PNG)

> 먼저 Gan detector, non-gan detector를 각각 pre-train시킵니다. 
> Gan detector는 gan 이미지와 real 이미지를, non-gan detector는 non-gan 이미지와 real 이미지를 구분하도록 학습됩니다. 각각의 detector는 비교할 baseline model과 같은 모델을 사용하였습니다.

## Selector
![Model_Structure2](https://user-images.githubusercontent.com/57447946/118762302-f212b800-b8b0-11eb-8ca4-c14757fa1619.PNG)
> 이후, detector을 선택하기 위해 selector 모듈이 추가 되며 selector는 마지막에 Sigmoid를 통해 어떠한 디텍터를 사용할 지를 결정하게 됩니다. 결과적으로 gan image, non-gan image 그리고 real 이미지가 들어오면 selector는 어떠한 detector을 선택할지 결정하고 선택된 detector는 입력된 이미지가 real인지 fake인지를 결정하게 됩니다.
> 이때, selector 학습과정에서 디텍터들은 프리즈된 상태입니다.

## Entire Structure
![Model_Structure3](https://user-images.githubusercontent.com/57447946/118762314-f50da880-b8b0-11eb-8dea-8ec4fe13e29a.PNG)
> 위 두 Model Structure를 합한 전체적인 구조는 위와 같습니다.

***

### 전체적인 모델 설명이 담긴 발표영상
[![Deep Fake Face Detection](http://img.youtube.com/vi/6j4qqEqNErE/0.jpg)](https://www.youtube.com/watch?v=6j4qqEqNErE)