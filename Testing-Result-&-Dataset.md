# Testing & Result

![image](https://user-images.githubusercontent.com/32592754/118758037-3437fb80-b8a9-11eb-8095-383c7be8a6c2.png)   

Deepfake를 통한 변조 영상들이 인터넷 상에 유포될 때는 압축되거나 해상도가 낮아지게 되어 업로드 되는 경우가 있습니다. 따라서 저희는 이러한 상황들을 가정하여 JPEG 압축, downSampling 항목을 테스트 과정에 추가하였습니다. JPEG 압축은 55%와 75%의 압축률로, downsampling의 경우 64x64 사이즈로 진행하였습니다. raw 데이터와 JPEG 55 압축에선 baseline model과 비슷한 결과를 보였고, JPEG 75 압축에서는 1 정도 낮은 결과를 보였지만, downscale에서는 눈에 띄게 좋은 결과를 얻을 수 있었습니다. 결론적으로 저희 모델은 원본 이미지 파일 형식 판별에서도 좋은 성능을 보이며, 특히 **DownSampling된 파일에서 기존 모델보다 강한 성능을 보이는 모델**을 개발하였습니다.

When videos produced through Deepfake are distributed on the Internet, they are sometimes compressed or uploaded with lower resolution. Therefore, we added JPEG compression, DownSampling to the test process assuming these situations. JPEG compression is 55% and 75% compression rate, and downsampling is 64x64. The raw data and JPEG 55 compression showed similar results to the baseline model, and the JPEG 75 compression showed about 1 lower result, but the downscale showed noticeable good results. In conclusion, our model shows good performance in determining the original image file type, and we developed **a model that shows stronger performance than the existing model, especially in the DownSampled file.**

***

# Dataset
### Real
* Celeb-DF real
* FFHQ dataset
* FF++ Original
* CelebA
### GAN
* NeuralTextures 	(FF++)
* PG-GAN
* StyleGAN CelebA	(DFFD)
* StyleGAN FFHQ	(DFFD)
### NonGAN
* Celeb-DF Synthesis
* DeepFakes		(FF++)
* Face2Face		(FF++)
* FaceSwap		(FF++)
***
### GAN detector
* Training: 35,000 GAN fake images / 35,000 real images
* Validation: 5,000 GAN fake images / 5,000 real images
* Test: 10,000 GAN fake images / 10,000 real images
### NGAN detector
* Training: 35,000 non-GAN fake images / 35,000 real images
* Validation: 5,000 non-GAN fake images / 5,000 real images
* Test: 10,000 non-GAN fake images / 10,000 real images
### SD Net (our model)
* Training: 70,000 fake images / 70,000 real images
* Validation: 10,000 fake images / 10,000 real images
* Test: 20,000 fake images / 20,000 real images
### Baseline model (Xception Net)
* Training: 70,000 fake images / 70,000 real images
* Validation: 10,000 fake images / 10,000 real images
* Test: 20,000 fake images / 20,000 real images
