# Lab 4 Assignment

### Team: 3-2

### Team Members:

**Name**: Neha Navgale **Class ID**: 19

**Name**: Naveena Madepally **Class ID**: 17

### Assignment Objective:

The purpose of this assignment is to develop a ionic application which have login, registration and a page which will read the image uploaded and describe objects in image.

### Languages Used:

HTML, CSS, Typescript

### Tool Used: 

WebStorm, GitHub, Ionic Lab, Android Studio

### Framework Used:

Ionic 4

### Introduction:

This application will have an image recognition feature which will display the contents of image uploaded and will identify the object. The application will first ask user to register and login in to the application with registered username and password. After login the user will be navigated to home page where he can upload any image and can find out the contents of image.

### Design/Implementation:

**Develop Ionic Application:**

In order to create a Ionic Application we have followed below steps:
1. Create ionic project using command: **ionic start ionicApplication tabs**.
2. Created new pages using command: **ionic generate page login**. 
3. Navigate to project directory: **cd ionicApplication**
6. In order to run the ionic project on browser run the command: ionic serve. It will build the app and will start the web server on port 4200. To open the application on browser we used URL: http://localhost:4200/
7. In order to run the app in emulator run below commands:

**ionic cordova platform add android**

**ionic build android**

**ionic cordova run android**

**UI Design:**

The application is divide into 3 main pages: 

**1. Register:**

This is the page where user has to create the account. Once user entered all the required details and click on Register button, all his/her details will be saved in local storage and he will be redirected to login page.

![Register](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/Screen%20Shot%202019-02-23%20at%207.14.48%20PM.png)

**2. Login**

This is the landing page of the app, where we have an option to register if it is a new user. If the user is already registered the user can login with the registered user name and password. We are using local storage to save the registered values and validating that during login. Once user enters correct email address and password he will be redirected to home page. 

![Login](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/Screen%20Shot%202019-02-23%20at%207.14.37%20PM.png)

**3. Home:**


**Type Script Code:**


**Input:**


**Output:**


**Validation:**



**Conclusion:**

While working on this assignment we learned a lot about ionic app, mobile app development and testing using Jasmine and Karma
