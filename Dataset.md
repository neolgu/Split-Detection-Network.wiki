## Dataset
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
