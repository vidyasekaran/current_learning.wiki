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