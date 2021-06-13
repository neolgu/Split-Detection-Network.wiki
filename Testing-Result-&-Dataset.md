# Testing & Result

![image](https://user-images.githubusercontent.com/32592754/118758037-3437fb80-b8a9-11eb-8095-383c7be8a6c2.png)   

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
