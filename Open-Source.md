## Dog Face Recognition

### Import Libraries

<https://github.com/tureckova/Doggie-smile>

![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/853768bc-db2e-4436-809b-6ea1b569ef6b)


+ We choose dlib,cv2 to recognize dog face
+ cnn_face_detection_modelv1 and shape_predictor originally made for human but we use **Open source CNN model** for dog recognition.

#### Performance Evaluation
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/7cf1cfd6-237e-4fed-9be9-dd190825fb93)
+ As a result of applying the model, the shape of the dogs' faces were well identified in the image, and the landmarks of the nose, eyes, and forehead were also properly captured.
### Principles of adding stickers to Image

1. When the dog's ears, eyes, nose, and mouth are detected, a sticker is displayed overlapping the background image. 


2. Resize the sticker, create a mask using the alpha channel, and then composite the sticker image with the region of interest (ROI) of the background image. 


3. Calculate the angle to rotate the sticker in the correct direction and the sticker will be placed on your face.


![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/380fc309-17e2-427b-8ac7-89c66ba7b104)


![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/bc1d26df-5b66-4ac9-82bf-902d1590657f)


![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/db073c5d-c8c2-462c-835a-9e92067d99cc)

