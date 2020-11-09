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

Input image will be captured with good quality and need to upload in system. The captured image should be taken from a short range and not more than 8 inch for better result.

**Section 2.2 OUTPUT**

Output will be malign or benign with risk level, certainty and it will display captioning of the diagnostic guidelines. We will provide captions to images and detect features from the images, used in VISUALLY identifying Skin Cancer.

![OUTPUT IMAGE](D:\University\Fall 2020\Computer Vision\Skin Diagnosis Application\GUI\Mock-Up Design\OUTPUT.jpg)

### Section 3: ALGORITHM – CNN 3-layered Model

![System Diagram IMAGE](D:\University\Fall 2020\Computer Vision\Skin Diagnosis Application\GUI\Mock-Up Design\OUTPUT.jpg)

**Section 3.1: OVERVIEW**

In our proposed system following are the major component:

1. Preprocessing
2. CNN model
3. Model Evaluation

**Section 3.2: EXPLANATION**

**1. Preprocessing** – Multiple set of images of same person are acquired where most of the dataset contains the sets of images in jpeg extension. This extension is related to the same skin lesion. After got prepared with the dataset, we need to pre-process each of the images using these steps:

**a) Visual Inspection **– In order to eliminate the non-representative images or which or of poor quality.

**b) Image Resizing** – Transform images to specific required size. Here we resize them to 128x128x3.

**c) Crop and other Imaging smoothening process** – we perform these to make the image more suited for feature extraction.

**2. CNN Model** – Convolutional 3-Layer:

**Layer1** – The resized image is given as an input to this layer. It undergoes element-wise multiplication and then summed up to form a feature map.

**Layer2** – The activation map from previous step added with some filters is used as an input to get the output as activation which represents the features in higher-level.

**Layer3** – The higher-level features from previous layers are further processed to obtain a fully- connected layer by applying softmax classification technique.

**Training Algorithm** – To fit the model the following parameters are used to fit the model the learning rate is 0.0001, the activation is softmax, the loss is categorical cross entropy, the optimizer is Adam and the epoch is 30. 

**3. Model Evaluation** – ROC curves and AUC Score are used to evaluate the model. Firstly we check the tradeoff between TPR and FPR, accordingly we choose the model which fits it to achieve greater precision or accuracy.

We will be using another CNN model for captioning. This [link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6787581/)is explaining about the border box, which we are going to use for extract feature of image, which is used for captioning purpose. These boundaries will help to get area, which helps to distinguish what type of mole. We will find the color change and the border irregularity (for captioning) of the skin disease.