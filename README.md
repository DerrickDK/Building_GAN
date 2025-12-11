# Building GAN and Variational Autoencoder

This repository contains implementations of GAN capable of generating handwritten digits using MNIST handwritten digits using TensorFlow Keras dataset to access MNIST data and Variational Autoencoder after 100 epochs.

- [Building GAN](building_gan.ipynb)

Initial GAN Generation
![alt text](GAN_images/mnist_epoch_0.png)
After 100 Epochs
![alt text](GAN_images/mnist_epoch_70.png)

## Data preprocessing

The dataset being used is form TensorFlow Keras which as over 60,000 training images of handwritten digits

## Variational Autoencoder
After training the VAE for 100 epochs:

1. Latent Space Representation: The VAE learns a compressed representation of the input digits in a lower-dimensional latent space. This space captures meaningful variations in digit shapes.

2. Generated Images: Sampling from this latent space and decoding produces new digits. These are smooth and realistic, often interpolating between digit styles.

### Interpretation:

1. The VAE doesn’t memorize digits but learns a probabilistic model of digit structure.

2. It can generate digits that weren’t in the training set but are plausible.

3. The decoder maps latent vectors to images, showing how different regions of latent space correspond to different digit types.
