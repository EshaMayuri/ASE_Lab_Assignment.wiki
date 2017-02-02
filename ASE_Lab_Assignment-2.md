# ASE Lab Assignment 2

Name: Esha Mayuri

Class ID - 50

Umkc Id - em7gh@mail.umkc.edu

Deadline: 02/01/2017

Lab Assignment Tasks:

1) Create Wireframes and a web application with at least 3 pages:
![Login](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Documentation/Login.jpg)
![Registration](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Documentation/RegistrationPage.jpg)
![Home Page](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Documentation/HomePage.jpg)

2) Login: Create 2 buttons login, register. 
On clicking register button, page needs to transition to register page. 
On clicking login, it navigates to home page.

![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Documentation/LoginPageScreenshot.jpg.png)

On clicking register button it redirects to registration page:

![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Documentation/RegistrationPageScreenshot.jpg.png)

Registration page validates for missing data or password missmatch

![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Documentation/RegistrationPromtForMissingData.png)

![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Documentation/passwordMissmatchDuringRegistration.png)


After registration login details are stored locally and registration page navigates to login page. Valid registered user can only login.

Local storage functionality is implemented in login.js file:

https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Source/js/login.js

![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Documentation/OnSuccessfulRegistrationDirectingtoLogin.png)

validating for missing data:

![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Documentation/LoginpageValidation1.png)

Denying unregistered email id:

![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Documentation/LoginPageValidation2.png)

On successful login

![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Documentation/OnSuccessfullogin.png)


3) Register: Should have a form to take basic information from the user.

![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Documentation/RegistrationPageScreenshot.jpg.png)

4) Home: Home page should use external web service to mark Start and End Points using Google Map Web Services and also display the weather details for both the places. Location should autocomplete feature for input.


Home page with Auto complete feature, end to end feature and displaying temperature at start and destination:

![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Documentation/HomePageAutoComplete.png)

![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Documentation/HomePageDirections%26Temp.png)

5) Code Quality: Check the quality of your code using JavaScript Code Quality Tool JSLint http://www.jslint.com/

Please find the pdf file with screenshots of jsList code check.

https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment2/Documentation/jsLint.pdf