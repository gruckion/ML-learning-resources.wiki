
### Martin Thoma
- [Web Demo Classifier single characters](http://www.martin-thoma.de/write-math/classify/)
- [HWRT documentation](https://pythonhosted.org/hwrt/)
- [HWRT source code](https://github.com/MartinThoma/hwrt)
- [Experiments for handwriting recognition](https://github.com/MartinThoma/hwr-experiments)

# Supports conditionally generating math symbols using AC-GANs
- [CROHME Data Extractor](https://github.com/karan1149/crohme-data-extractor)
(auxiliary classified generative adversarial networks)

`The main difference between the AC-GAN and a plain GAN, is that to train the AC-GAN we need both training samples, and training labels. These Training labels are fed to the generator, that will generate fake images using both the random noise, and the input label. The discriminator also has to predict the source of the image (i.e. if it is a fake image or not), and in the AC-GAN scenario, it also has to predict the label of the image.` [quote fashion MNIST](https://www.kaggle.com/sgamez/fashion-ac-gan-with-keras)



