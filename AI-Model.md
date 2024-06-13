## Breed Detection Model
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/fae28300-3662-4d87-86f2-354d8afc1e3d)

+ **Dataset :** <https://www.kaggle.com/datasets/mohamedchahed/dog-breeds>
  + 541 images with 8 categories of breeds
   ![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/b27e4927-0b0f-4ef7-af2a-48f2b4ea286d)

 
  
+ **Base Model : InceptionV3**
  
  ![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/c86ec5da-2867-4ef7-a768-69f6cf44e4f7)

  + Pre-trained weights up to mixed10 layers were used.
  + For transfer learning, a custom top layer was added to the last output layer of the pretrained model.
  + In the custom top layer,
    + First, we use a Flatten layer to flatten the features into one dimension.
    + Second, we apply the ReLU activation function to the dense layer with 512 neurons.
    + Third, to prevent overfitting, we use a dropout layer and apply a dropout rate of 20%.
  + The final output layer has neurons corresponding to the number of dog breeds and performs multiple classification using a Softmax activation function.

+ **Model Training**
  + **Data Preparation and Augmentation :** 

     Load and preprocess image data using ImageDataGenerator.
  + **Construct training and validation datasets :**

     By using flow_from_directory method
  + **Take advantage of pre-trained models :**

     Load InceptionV3 model with pretrained weights (imagenet)
  + **Add custom top layer :**

     Add a custom top layer to the last output layer of the pretrained model for transfer learning.
  + **Compilation and callback settings :**

     val_accuracy, val_loss, ReduceLROnPlateau, EarlyStopping

+ **Performance Evaluation : Accuracy of the model is 94.3396%**

![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/e4e3a6e7-ee84-4cd6-9ae7-f6d024064606)



---
**Tried but Failed**
1. **Using Resnet**

    Test Accuracy: 66%

2. **Using Resnet**

    Test Accuracy: 83%

+ Both driving the wrong prediction
 + ![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/0efefaca-84bd-4e6b-9675-8e71153695df)




## Emotion Detection Model
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/a3689437-8096-452b-afc1-0cc023a616f0)


+ **Dataset :** <https://www.kaggle.com/datasets/devzohaib/dog-emotions-prediction>
  + 15900 images with 4 categories of emotion
    ![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/302a17f6-7b5c-4a88-9a7c-17a048d1c4be)


+ **Base Model : VGG16**
  + Using 3x3 filter
  ![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/7a1184f3-a57f-4222-8941-3a0213432eec)

+ **Model Training**
  + **Data Loading :** 

     Load image data from dataset_path
  + **Pretrained Model Loading(VGG16) :** 

     By using tf.keras.applications.vgg16 function
  + **Model Composition :** 

     Define VGG16 as Sequential model, Add Flatten() layer and Dense() layer
  + **Model Training :** 

     The model is compiled with a 'sparse_categorical_crossentropy' loss function and the 'adam' optimizer.
  + **Save results :** 

     training history of the model is stored in the ‘hist’ variable

+ **Performance Evaluation**
  + The training loss decreases sharply in the initial epochs and then gradually stabilizes.
  + The validation loss shows similar trends to the training loss overall.


  + Training accuracy steadily increases, reaching approximately 75%.
  + Verification accuracy is not improving significantly at around 50%.

    
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/bd361410-d0d6-4436-b863-afd9bfac1d22)
