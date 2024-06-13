## Frontend(SNS)
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/82338e88-3135-428f-8475-9285802ea399)
+ Splash Screen
+ Sign Up Screen
+ LogIn Screen

[![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/d71b0545-58d1-4da6-a758-f27d36d3ee93)](https://github.com/senior-project-AnimoGram/README/blob/main/sns-2.png)
+ Circular images to sort by breeds of dogs.
+ Toggle button to select recommend posts or following posts.
+ 'Add Image' screen to start the camera and apply the filter.


## Camera
### Breed Detection & Emotion Detection
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/906982e1-282c-4f8f-b7ce-ff41765dd990)
+ Classify the dog's emotion into four labels: angry, happy, relaxed, and sad.
+ Recommend Button recommends filters similar to the dog's emotions.

### Decorating the Picture
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/d520de35-8dd8-4af5-bf31-6fe8ba5d4d19)
+ When you select a photo from the gallery or take a photo with the camera, the species and emotion are classified using the model we trained at the top of the screen. 
+ Users can select a filter and when they press the recommendation button, filters related to their emotions will be exposed. This gives you the following result:

### Emotion Statistics


## Backend
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/ad9e3012-445a-4644-9ac3-d715ff2360c0)
+ To implement the server, Express Js, a web framework of Nodejs, was used, and MySQL, a relational database, was used to store member information, member post information, etc.
---
### Flow Chart(Register & Login) 
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/4eb0d1fb-3395-4302-9f94-b5811e0c8af7)
+ This is a backend flow chart for membership registration and login.
+ First, when looking at membership registration, the client sends a membership registration request to the server using the POST method. The server takes appropriate action and stores it in the users table through an INSERT query.
+ When logging in, the client sends a login request to the server using the POST method. The server looks at the client's ID and password, searches the database, and if they match, returns the token and the user's ID to the client.
---
### Flow Chart(Add Post & Fetch Post)
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/9eba7c4e-44c0-4c79-9390-48846eb629d1)
---
### Face Detection
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/37c01196-2c4e-40db-a0e2-c113ecc8fcdd)
+ Unlike species classification and emotion classification, we handled the task of detecting faces and adding filters on the server.
Attach the user's desired filter to the image received from the client.
---
### Password Encoding
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/f94d983a-cc1b-4f55-8ca9-ca85650d9aa1)
+ We used the pdfdf2 function to provide a safe environment for users. This is a type of hash function that randomly generates a salt value and encrypts the user's password.
---
### Token Authentication
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/093fab24-f4fa-461e-b490-c4477bb3bc8a)
+ A token authentication method is used to authenticate users. 
+ If the login information is appropriate, the server hands over a token to the client, and the client stores the received token.
+ If you have this token, you can access it without logging in with the user's ID even if you turn the app off and on for a certain period of time.
---
### Result Example (Register & Add pet)
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/031c52f2-34af-423b-b5b5-54e2e2da4025)
+ This is an example of membership registration. When the client enters membership registration information, the server appropriately converts this information and stores it in the users table.

### Result Example (Login)
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/01364947-37a7-4429-b09a-675561e53d79)
+ If you enter the appropriate ID and password, you will be connected based on the user information corresponding to the entered ID. When you restart the app, the user's information is automatically retrieved based on the saved token information and userId.
### Result Example (Add post)
![image](https://github.com/senior-project-AnimoGram/README/assets/98259281/0c9c6836-083c-40a7-b19b-bef017960ff6)

