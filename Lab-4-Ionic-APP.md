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

Ionic 4,Angular 7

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

![Register](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/register.PNG)

**2. Login**

This is the landing page of the app, where we have an option to register if it is a new user. If the user is already registered the user can login with the registered user name and password. We are using local storage to save the registered values and validating that during login. Once user enters correct email address and password he will be redirected to home page. 

![Login](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/login.PNG)

**3. Home:**

Once the user logins it redirects to home page.In this page we have integrated 2 **ML** (Machine learning) and **NLP** (Natural Language Processor) API's 

**1.Goggle Vision API** -- Image analyzing API, in this application we used 2 features of it
   - Logo detection from image
   - Extraction of text from image
**2.Google Cloud Natural Language API** -- Derive insights from unstructured text using Google machine learning.

Below is the homepage image.

![home](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/home%201.PNG)

**Type Script Code:**

![](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/code1.PNG)

![](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/code2.PNG)

![](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/code3.PNG)

![](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/code4.PNG)

**HTML Code**
![](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/html.PNG)

![htmlcode](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/Screen%20Shot%202019-02-23%20at%2011.33.11%20PM.png)

![htmlcode](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/Screen%20Shot%202019-02-23%20at%2011.33.21%20PM.png)

![htmlcode](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/Screen%20Shot%202019-02-23%20at%2011.33.28%20PM.png)

**Unit testing using Jasmine and Karma**

We have performed unit testing on some of the features of the application using Jasmine and Karma. Below is the screenshot of test cases:

![test case](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/Screen%20Shot%202019-02-23%20at%2011.27.42%20PM.png)

![test case](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/Screen%20Shot%202019-02-23%20at%2011.27.55%20PM.png)

**Input:**

we need to paste the url of any selected image, next the image gets displayed there, this image is now analysed by google vision API by clicking the analyse button.

![home](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/home2.PNG)

**Output:**

Below is the output.

![logoandtext](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/home3.PNG)

![textanalysed](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/home4.PNG)

**Validation:**

Following are the validations added in the application

![val1](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/Screen%20Shot%202019-02-23%20at%209.00.41%20PM.png)

![val2](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/Screen%20Shot%202019-02-23%20at%209.01.14%20PM.png)

![val3](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/Screen%20Shot%202019-02-23%20at%209.01.34%20PM.png)

![val4](https://github.com/naveenamadepally13/ionicApplication/blob/master/Screenshots/Screen%20Shot%202019-02-23%20at%209.01.34%20PM.png)


**Conclusion:**

While working on this assignment we learned a lot about ionic app, mobile app development and testing using Jasmine and Karma
