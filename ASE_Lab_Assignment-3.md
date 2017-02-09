_Name: Esha Mayuri_

_Class ID - 50_

_Umkc Id - em7gh@mail.umkc.edu_

_Deadline: 02/08/2017_

Lab Assignment Tasks:

**Brief description of tasks performed:** I have created a OAuth 2.0 login using google provider. For implementing client side mashup, I have used TMDB API and Alchemy API. Using TMDB API, I am fetching movies based on search field. Once I select a movie from the filtered results I will be displaying movie specific details like Movie name, Overview of the movie, movie release date, movie rating as per TMDB API and movie genre. I am also fetching the reviews of the movie and passing one review to the Alchemy API to analyse the review. Using Alchemy API I am retrieving sentiment of review, sentiment score, emotion score of joy and emotion score of sadness.

Wireframe:
![wireframe](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment3/Documentation/Wireframes.png)

Login Page with Auoth2.0 google feature:
![Login](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment3/Documentation/LoginScreen.png)

Login page handling incorrect entry:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment3/Documentation/LoginScreenWithPasswordRequest.png)

On click of google login:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment3/Documentation/OauthLoginWithGoogle.png)

Google login authentication after entering password:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment3/Documentation/OauthLoginWithGoogleRequestPage.png)

Home page after successful login:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment3/Documentation/homePage.png)

After entering a movie name in search field:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment3/Documentation/ListOfMoviesdisplayed.png)

On selecting a movie from the list:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment3/Documentation/SearchResultPage1.png)
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment3/Documentation/SearchResultPage2.png)

When trying to select a movie with no review, a pop showing no -reviews:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment3/Documentation/MovieWithNoReviews.png)

Then displaying movie details:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment3/Documentation/MovieWithNoReviewspage1.png)

![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment3/Documentation/MovieWithNoReviewspage2.png)

JsLint:
![](https://github.com/EshaMayuri/ASE_Lab_Assignment/blob/master/LabAssignment3/Documentation/JsLint.png)
I have used TMDB API in this assignment as I wanted to get some hands on with this API, as I will be using it for my ASE main project.