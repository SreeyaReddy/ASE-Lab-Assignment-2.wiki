**LAB ASSIGNMENT 2**

**Objective:**

The main aim of this tutorial is to create a web application to find directions between two Geo-locations  and its respective weather details using Google API and Weather Online API.

1. Creating Wireframes for Login,Register,Home Pages!

**Welcome Page :** This is the wireframe for welcome page from where user can either Login/Register.

![](https://raw.githubusercontent.com/SreeyaReddy/ASE-Lab-Assignment-2/master/Documentation/Screenshots/index.PNG)

**Login Page:** This is the wireframe for Login page where user enters username and password and clicks Sign In button else clicks Registration button to register.

![](https://raw.githubusercontent.com/SreeyaReddy/ASE-Lab-Assignment-2/master/Documentation/Screenshots/login.PNG)

**Login Failure:**

![](https://raw.githubusercontent.com/SreeyaReddy/ASE-Lab-Assignment-2/master/Documentation/Screenshots/LoginFailure.PNG)

**Login Details and Successful Login:**

![](https://raw.githubusercontent.com/SreeyaReddy/ASE-Lab-Assignment-2/master/Documentation/Screenshots/LoginDetails.PNG)

**Registration Page:** This is the wireframe for Registration Page where new user can register with respective details.

![](https://raw.githubusercontent.com/SreeyaReddy/ASE-Lab-Assignment-2/master/Documentation/Screenshots/Registration.PNG)

**Registration Failure:**

![](https://raw.githubusercontent.com/SreeyaReddy/ASE-Lab-Assignment-2/master/Documentation/Screenshots/RegistrationFailure.PNG)

**Registration Details and Signing Up:**

![](https://raw.githubusercontent.com/SreeyaReddy/ASE-Lab-Assignment-2/master/Documentation/Screenshots/RegistrationDetails.PNG)

**Home Page:** This is the wireframe for Home page where user can get directions and weather for source & destination points.

![](https://raw.githubusercontent.com/SreeyaReddy/ASE-Lab-Assignment-2/master/Documentation/Screenshots/Weather%20%26%20Directions.PNG)

**Auto-Completion:**

![](https://raw.githubusercontent.com/SreeyaReddy/ASE-Lab-Assignment-2/master/Documentation/Screenshots/AutoComplete.PNG)

**Weather and Directions:**

![](https://raw.githubusercontent.com/SreeyaReddy/ASE-Lab-Assignment-2/master/Documentation/Screenshots/Directions.PNG)

                            ** Create a web application with at least 3 pages!**

**Login:** Create 2 buttons login, register.On clicking register button, page needs to transition to register page. On clicking login, it navigates to home page.

**Register:** Should have a form to take basic information from the user.

**Home:** Home page should use external web service to mark Start and End Points using Google Map Web Services and also display the weather details for both the places. Location should autocomplete feature for input.

In the welcome page of the web application the user can either Login/Register.Once the user clicks on login button the page is redirected to below login page, where the user can enter username and password to sign in.If the user has not entered username and password then validation will be thrown to user to enter all the mandatory fields.If the user is not yet registered then user has to click Register button in Welcome page, then the user will be redirected to registration page.If the user has not entered all the details in registration page then validation will be thrown to user to enter all the mandatory fields.Once the user fills all the valid details and clicks on SignUp! then the user is redirected to login page.Once the user click Sign In button in login page after filling valid username and password, he will be redirected to below home page. Here the user can enter source and destination points to fetch weather and direction.The starting and ending location fields will be autocompleted.Finally the user can click on Retrieve Direction & Weather button after selecting both starting and destination points then the direction between 2 locations will be displayed on google maps.
