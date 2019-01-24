![](https://www.thegreatapps.com/application/upload/Apps/2016/09/hi-security-antivirus-and-applock-105.png)

Welcome to the FaceRecognitionProject!

Simple Login App based on Email & Face Recognition. This app let you create an account with the common registration by email and password and then you can register your face too. In this way you can authenticate your identity with username and face recognition.

Main Screen of Login app
![simulator screen shot - iphone xr - 2019-01-23 at 20 56 19](https://user-images.githubusercontent.com/36692379/51669257-66c8d680-1fc4-11e9-8cbc-e52d7028d5af.png)

Login Screen
![simulator screen shot - iphone xr - 2019-01-23 at 20 56 37](https://user-images.githubusercontent.com/36692379/51669420-bd361500-1fc4-11e9-9ed6-686eceb9240b.png)

Face Recognition Screen
![simulator screen shot - iphone xr - 2019-01-23 at 20 57 05](https://user-images.githubusercontent.com/36692379/51669463-d6d75c80-1fc4-11e9-839c-f1d1a633e4e5.png)

Registration Screen
![simulator screen shot - iphone xr - 2019-01-23 at 20 57 26](https://user-images.githubusercontent.com/36692379/51669530-f7071b80-1fc4-11e9-9d91-f8ecbd413467.png)

## Collaborators
 - Braggs Warren Federico 
 - Ur Rehman Haseeb

## Roles
* PROJECT_MANAGER = Ur Rehman Haseeb
* DOCUMENTATION = Ur Rehman Haseeb & Braggs Warren Federico 
* Backend Developer = Ur Rehman Haseeb
* FrontEnd Developer = Braggs Warren Federico

## Git repository
* https://github.com/federicobraggs/FaceRecognitionProject.git

## Development language
* React Native
* Firebase for backend

## Instruction to run this Project 
Assuming that you have <a href="https://nodejs.org/en/download/">Node</a> installed, you can use npm to install the Expo CLI command line utility:
npm install -g expo-cli

Install the Expo client app on your iOS or Android phone and connect to the same wireless network as your computer. On Android, use the Expo app to scan the QR code from your terminal to open your project. On iOS, follow on-screen instructions to get a link.


Expo CLI makes it really easy to run your React Native app on a physical device without setting up a development environment. If you want to run your app on the iOS Simulator or an Android Virtual Device, please refer to the instructions for building projects with native code to learn how to install Xcode and set up your Android development environment.

Once you've set these up, you can launch your app on an Android Virtual Device by running npm run android, or on the iOS Simulator by running npm run ios (macOS only).

<p>Run npm install<br></p>
<p>Run npm install react_navigation<br></p>
<p>Run npm install firebase <br></p>

## ImagePicker

Getting Started with ImagePicker to get access to mobile's camera.

<p>yarn add react-native-image-picker</p>
<p>react-native link react-native-image-picker</p>

## API

We used <a href="https://www.faceplusplus.com/face-comparing/">Face++ Api</a> to compare the faces. Check the likelihood that two faces belong to the same person. You will get a confidence score and thresholds to evaluate the similarity. If the comparison is positive, confidence point > 90, you can access to profile.



## Firebase Configuration 
Add your firebase's keys into firebase.js

<p>export const firebaseConfig = {<br></p>
<p>  apiKey: '',<br></p>
 <p> authDomain: '',<br></p>
 <p> databaseURL: '',<br></p>
 <p> projectId: '',<br></p>
 <p> storageBucket: '',<br></p>
 <p> messagingSenderId: ''<br></p>
<p>};<br></p>



## That's all you need!