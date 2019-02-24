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

1. Responsive UI for this application is created using HTML, CSS and Bootstrap classes in HTML file 'weather.component.html' and CSS file 'weather.component.css'. 
2. We have created Bootstrap grid structure for different components of UI. 

 * Divided the screen into two rows. **First row has two columns** in which one column has **search form** that has two
  input fields for user to enter the State Code and City Name on the left grid along with a button 'Get Weather 
  Details'and the other column displays a default message is displayed instructing user to enter the required details 
  and click on button. Once user enters the correct State Code, City Name and click on 'Get Weather Details' **right 
  column will display the current weather of entered city**
* Second row will display the hourly forecast of weather.This grid is visible only after clicking the 'Get Weather 
  Details' button.**This row has code for only one column that is repeated for 5 times using a 'ngFor' to display next 5 
  hours of weather forecast.**

 Below is the screenshot of HTML and CSS code:
In this weather.component.html file we have created the template for weather report and added validations, data binding.
![HTML Code](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/HTML_Code1.png)

![HTML Code](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/HTML_Code2.png)

![CSS Code](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/CSS1.png)

![CSS Code](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/CSS2.png)

**Type Script Code:**

In this **weather.component.ts** file we have added code for accessing the data from api given using http client get method.

![Typescript Code](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/TS_Code.png)

**Input:**

![Input](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/Input.png)

**Output:**

![Output](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/Output.png)

**Validation:**

Validations are added to guide user if any incorrect input is provided. On the load of the web application a message is displayed on the right side box instructing user to enter the state code, city name and click on button. 
![General Message](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/General%20Instruction.png)

If any incorrect state code or city name is entered and click on button error message will be displayed in the right grid asking user to enter the correct values.
![Error Message](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/ErrorMessage.png)

For validation we have used *ngIf="condition".


**Issues:**

[API](http://api.wunderground.com/api/36b799dc821d5836/forecast/q/CA/San_Francisco.json) for getting hourly forecast provided in the Lab-2 Assignment was not returning the hourly forecast instead it was returning day-night forecast. We have checked this with TA and after her confirmation we are using hourly forecast API provided by **wunderground**.

Correct API that we are using in Assignment: http://api.wunderground.com/api/36b799dc821d5836/hourly/q/MO/kansas%20city.json

**Conclusion:**

While working on this assignment we learned HTML5, CSS, Bootstrap, Angular 7.2.3 and Typescript.
