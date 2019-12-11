# EmergingTechnologies
Arkadiusz mamala Emerging Tedchnologies Project

This project was developed by Arkadiusz Mamala usnig resources such as 

### Jupyter notebook
  #### https://machinelearningmastery.com/keras-functional-api-deep-learning/
  #### https://www.tensorflow.org/guide/keras/functional
  #### https://keras.io/getting-started/functional-api-guide/
  #### https://keras.io/models/about-keras-models/
  #### https://www.sitepoint.com/keras-digit-recognition-tutorial/

### Flask
  #### http://www.compjour.org/lessons/flask-single-page/serving-simple-html-response/
  #### https://code-maven.com/using-templates-in-flask
  #### https://palletsprojects.com/p/flask/
  #### https://api.jquery.com/category/events/mouse-events/
  #### https://stackoverflow.com/questions/13198131/how-to-save-an-html5-canvas-as-an-image-on-a-server/13198699#13198699
  #### https://github.com/pallets/flask
  
### Canvas
  #### https://www.w3schools.com/html/html5_canvas.asp
  #### https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API
  
### Other
  #### https://www.python.org/
  
  
### Error
  **https://github.com/keras-team/keras/issues/12364
  **https://github.com/keras-team/keras/issues/2397
  **https://stackoverflow.com/questions/54935115/valueerror-tensorplaceholder0-shape-dtype-float32-must-be-from-the-sa
  **https://stackoverflow.com/questions/47115946/tensor-is-not-an-element-of-this-graph
  
# Reasearch 
## Project
  The requirements of this assigment
  * having keras and tensorflow running
  * jupyter notebook for the model 
  * Trained model that recognizes drawn digits
  * HTML file Connecting to javascript jquery for canvas drawing and sending images from web as 64byte down to the application
  * a friendly user web application using flask that allows a user to draw images and predict what they are 
  
## What is Keras
Keras is an open-source neural-network library written in Python. It is capable of running on top of TensorFlow, Microsoft Cognitive Toolkit, R, Theano, or PlaidML. Designed to enable fast experimentation with deep neural networks, it focuses on being user-friendly, modular, and extensible.
Its used to quickly build neural networks without worrying about the mathematical aspects of tensor algebra, numerical techniques, and optimization methods.


```python
#installing keras
pip install keras

#adding layers
model.add(Dense(units=64, activation='relu', input_dim=100))
model.add(Dense(units=10, activation='softmax'))

#compiling the model
model.compile(loss='categorical_crossentropy',
              optimizer='sgd',
              metrics=['accuracy'])

```

![Image description](https://www.pyimagesearch.com/wp-content/uploads/2019/10/keras_vs_tfdotkeras_relationship.png)

## What is Tensorflow
TensorFlow is a free and open-source programming library for dataflow and differentiable programming over a scope of assignments. It is an emblematic math library, and is likewise utilized for machine Learning, for example, neural networks. It is utilized for both research and creation at Google

Why do we need tensorflow in this project?


* Voice/Sound Recognition examles such as "Siri" and "Cortana"
* Text Based Applications main example of this is "Google Translate"
* Image Recognition example such as computers that are able to review scans and spot more illnesses.
* Video Detection 

### Installing and Importing tensorflow
```python

#installing
pip install tensorflow==1.12.0

#importing
import tensorflow as tf
```
## Training The model with what? MINST
### what is MINST
The MNIST database (Modified National Institute of Standards and Technology database) is a large database of handwritten digits that is commonly used for training various image processing systems. The database is also widely used for training and testing in the field of machine learning.

60000 training Images
10000 testing Images

```python
#Reading in the database for images to test 
mnist = tf.keras.datasets.mnist  
# 28x 28 image of hand written didgits 0-9
In [6]:
```


The model that you design can use the 60000 hand drawn images to train itself to improve the accuracy and recognize digits much better.

![Image description](https://upload.wikimedia.org/wikipedia/commons/2/27/MnistExamples.png)

## Other needed impoprts
cv2 - OpenCV (Open Source Computer Vision Library) is an open source computer vision and machine learning software library. OpenCV was built to provide a common infrastructure for computer vision applications and to accelerate the use of machine perception in the commercial products. Being a BSD-licensed product, OpenCV makes it easy for businesses to utilize and modify the code.

PIL.ImageOps + PIL.Image - Pillow is the friendly PIL fork by Alex Clark and Contributors. PIL is the Python Imaging Library by Fredrik Lundh and Contributors.

numpy - NumPy is a library for the Python programming language, adding support for large, multi-dimensional arrays and matrices, along with a large collection of high-level mathematical functions to operate on these arrays

```python
import cv2
import PIL.ImageOps
import PIL.Image
import matplotlib.pyplot as plt
import numpy as np

```
  
# Flask
Flask is a lightweight WSGI web application framework. It is designed to make getting started quick and easy, with the ability to scale up to complex applications. It began as a simple wrapper around Werkzeug and Jinja and has become one of the most popular Python web application frameworks.

## Installing 
```python
pip install -U Flask
```
## Example
```python
#importing flask
import flask as flask

app = Flask(__name__)

@app.route('/')
def index():
    # return 'This is the home page'
    return flask.render_template('canvas.html')

``` 
    