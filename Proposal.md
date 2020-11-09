# Project 3 Proposal
## Skin Diagnosis Application

### Section 1: GOAL STATEMENT

The purpose of this project is to create a tool that considering the image of a mole, can calculate
the probability that a mole can be malign or benign.

Skin diseases are one of the most common diseases in human and its incidence is increasing
drastically. If skin diseases are not treated in early stage them it may lead to complication. It may
spread or transmit from one person to another.

In today's world, diagnosis consists of laboratory procedures, which consumes lot of time to
detect the disease. On the other hand, computer-using algorithm can efficiently and effortlessly
interpret lot of images. By the use of computer vision, we are creating a skin disease diagnosisusing
skin image, Where user can able to capture the image anywhere anytime by anyone. When
user captures the affected skin image using this app, it processes the image and shows the result
accordingly.

### Section 2: DEVELOPMENT PROCESS AND DATA

We are targeting SDK Version 29, with minimum SDK Version 23. Our Android Application
that can identify skin disease using deep learning through Convolutional Neural Network
(CNN). We will be testing on Samsung S20.

The idea of this project is to construct a CNN model that can predict the probability that a specific
mole can be malign, and it will display captioning of the diagnostic guidelines

**Data**
To train this model the data to use is a set of images from the International Skin Imaging
Collaboration: Melanoma Project [ISIC Dataset](https://isic-archive.com)

As summary the total images to use are:
* **Benign Images** = 915
* **Malignant Images** = 441

**Section 2.1 INPUT**

Input of the application will be skin image, which show the disease part visible.

Example:

![INPUT IMAGE](D:\University\Fall 2020\Computer Vision\Skin Diagnosis Application\GUI\Mock-Up Design\INPUT.jpg)