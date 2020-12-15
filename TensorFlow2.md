Excerpts from tensorflow 2 advanced practicals

Install TensorFlow 2.0

!pip install tensorflow-gpu==2.0.0.alpha0

1. Eager execution

import tensorflow as tf
x=tf.Variable(3)
y=tf.Variable(5)
z=tf.add(x,y) 
print("The sum of x and y is:",z)


2. Default Keras API

Keras are same as

import tensorflow as tf
fashion_mnist=tf.keras.datasets.fashion_mnist

(train_images,train_labels), (test_images,test_labels)=fashion_mnist.load_data()

3. TensorBoard (dashboard shows performance - bootlenecks,loss, accuracny)

tensorboard_callback=tf.keras.callbacks.TensorBoard(log_dir=log_dir, histogram_freq=1)
model.fit(train_images, train_labels, epochs=5,callback=[tensorboard_callback]



### Google Colab

Same like Jyputer notebooks runs in GCP. You have ability to select GPU, TPU etc

You can build a model and train in google colabs

Once coding is done u can save it in google drive or git

Install google colab

search google colab in google and click open and  write code

google colab

You can add +Code or +Text (Text meaning u can add documentation) and we can save it in google drive but we need to mount it. Advantage in
mouting google drive is that we can load data files from google drive aswell.

you have menus such as  File - Edit - View - Insert - Runtime - Tools 

You can select python version , GPU, TPU etc 

Runtime - run all 

Edit - clear all outputs

10 . Eager Execution

