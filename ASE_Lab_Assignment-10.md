_**Name: Esha Mayuri**_

_**Class ID - 50**_

_**Umkc Id - em7gh@mail.umkc.edu**_

_**Deadline: 04/04/2017**_

**Lab Assignment Tasks:**

**Below are the details of the application that I have developed for Lab Assignment 10:**

The application developed is a simple prototype for maintaining records of Professors.

**A Professor has the following capabilities:**
1) Create a new Professor account
2) Login using the credentials created
3) Viewing and updating their specific details

**There is additionally an admin role/user that has the following capabilities:**
1) Create a new Professor account
2) View information of all the accounts created (except admin)
3) Update information of all the accounts displayed
4) Delete any specific account 

**Created CRUD operation in server.js:**
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/RestSeviceMongo.png)

**Below are the screenshots of the application developed:**

Initial page:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/IndexPage.png)

**Professor login features:**

Professor signup:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/ProfSignUp.png)
Professor login after signup:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/OnSelectingSignIn.png)
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/Login-ParticularUserLogIn.png)

Home Page where professor details will be displayed:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/Home-ParticularUserLogin.png)

When the user edits his/her details:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/Home-ParticularUserEditedDetails.png)

**Admin features:**
Admin login would be only possible if the email Id has Admin in it.
Below is the screenshot for admin login:

![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/AdminLogin.png)

Once the admin logs in he/ she will have an access to all the professor details and will be able to Add new or modify or delete existing details.

Home page on admin login:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/HomePage-OnAdminLogin.png)

When admin tries to add new professor details:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/Home-AdminCreatingNewProfAccount.png)

Once the admin adds new professor details they will be redirected to home page where all the professor details are displayed:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/Home-AdminNewProfAccountCreated.png)

When admin tries to edit professor details:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/Home-AdminEditingProfAccountDetails.png)

When admin tries to delete professor details:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/Home-AdminDeletingProfAccountDetails.png)
After deleting professor details:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/Home-AdminDeletedProfAccountDetails.png)

**Logout feature:**
On selecting it the user will be taken back to initial page:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/OnLogout.png)

Below is the screenshot of the data in mLab:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/mlab.png)

Tried to deploy my application in amazon but because of some version issues the nodeJs application is not getting initialized through AWS:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/AWSUpload.png)

Below is the URL for my application in AWS:
"http://sample-env-2.irrusw8cir.us-west-2.elasticbeanstalk.com/"

But when I am trying to run the application because of the version issue the server is not getting initialized:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment-10/Documentation/AWSRunFailure.png)
