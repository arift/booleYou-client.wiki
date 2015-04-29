System Testing
==============
We used end-to-end testing framework **nightwatchjs** to simulate user actions mentioned in the requirement specification on **Firefox** environment and checks the result. Tests are developed and tested on **Mac OS**. There are 4 tests in test/usecase.js file:

##### 1. Seeing bitstream: 
User goes to welcome page -> click on log in -> enters username and password -> see BitStream page.
#####2. Seeing profile:
User goes to welcome page -> click on log in -> enters username and password -> see BitStream page -> click on Profile tab -> see Profile page.
#####3. Seeing Popular hashtags:
User goes to welcome page -> click on log in -> enters username and password -> see BitStream page -> click on Popular tab -> see Popular page.
#####4. Posting booleOut:

User goes to welcome page -> click on log in -> enters username and password -> see BitStream page -> enter booleOut text -> click on post booleOut with bit 1 -> see the posted booleOut in the BitStream page.

#### Configuration:
Pull the latest version of Client.

Install [nightwatchjs](http://nightwatchjs.org/) by using **npm install** in the project root folder or globally install by **npm install -g nightwatch**

Your device must have Mozilla Firefox.

#### How to run: 

note: If your Internet speed is too slow, the tests might fail.

#####For Mac, Linux:
1. Go to the project root folder.
2. Open a terminal and go to the project root folder, run [selenium server](http://www.seleniumhq.org/) by **java -jar selenium-server-standalone-2.45.0.jar** , keep it running.
3. Start a new terminal and go to the project root folder, run **./test/nightwatch --test ./test/usecase.js**

#####For Windows: 
Running tests on Windows is not verified and checked by our developers. Please use Mac if possible. 
Here is a brief overview. However, we cannot give guarantee that it would always work. 

1. Change the filename nightwatch to nightwatch.js and place it in the root folder. 
2. Create a new folder called tests in the root folder and place the test/usecase.js file in it. 
3. To run, go to the project root folder and run **node nightwatch.js** , please check this [link](http://nightwatchjs.org/guide#running-tests) for more info.

Unit Testing
============

For our testing tools we're using mocha, should, and supertest libraries to help us test our booleYou client. These libraries are installed as devDependencies in our package.json file. To install all dependencies, including the devDependencies, enter npm install (in the client directory). In order to run all of the client side tests, simply enter npm test. This will run all of the tests on the client side. The test should complete within few seconds. The tests ensure the pages are populated with the appropriate data and that the links direct users to the appropriate pages.

Unit tests are currently not well supported by the Ionic framework. As a result our testing suite is mostly system and integration tests. While this is not ideal, the high level nature of Ionic means that unit tests are not critical to test coverage as most low level logic is taken care of by the framework.

Our team has been working hard to manual test booleYou. There are a series of front-end manual tests for every page that we develop: 

   -The Back Button on the welcome Screen: On the welcome screen, after a user clicks on the sign up page OR login page, a back button button (populated by ionic.history) should appear on the top left of on the page that is clicked on. When the back button is selected, the app should go back to the welcome screen.
   
-Invalid notification on the sign up page: On the sign up page, if the email is an invalid format or if the username already exists in the database or if any required fields aren't populated, then the invalid fields will shake. For example if the email, password and name fields aren't populated by the user BUT the user clicks the sign up button, then those three specific fields will shake in order to notify the user that it is required.
   
-Invalid bitname/password in the login page: if the user enters an invalid bitname/password combination, then the app will shake the fields and turn red.

   -On the bitsteam page: 
      -pull to refresh shows a loading icon when the bitstream is stretched from the top
      -Clicking on a hashtag shows a piechart visual. Clicking close properly closes the window. Then click on a new hashtag to ensure that the popup repopulates the piechart visual with the new data.
      -Clicking the down arrow to show more replies changes the arrow to up and shows the replies (if there are any). Clicking on the arrow again hides the replies and changes the arrow to down. 
      -Clicking the reply button displays a reply popup.
      -Posting a booleOut automatically updates on the bitstream for the user to see.

   -The profile page:
      -Clicking on a bitname goes to the profile of said bitname. Information is populated with the user's first and last name as well as the user's corresponding bits, bitname and sign up date. The profile is also populated with the last 50 posts from that user.
      -The posts have the same functionality of the bitstream posts explained above (the visual, the replies, etc).
      -The appropriate profile picture is shown.
      -The "Go Back" button goes back to the bitsream.

   -Account tab:
      -The account page displays your own user account information. It should have all of the same functionality as the profile page listed above.

   -The popular tab:
      -The popular page sorts the most popular posts in order from highest to lowest (top 50).
      -Clicking on the hashtag goes to the actual posts with that corresponding hashtag. Clicking the trend button goes back to the page you were just on.
      -Clicking total bits goes to the visualization. The "booleOuts" should match the number of totalbits.

   -The settings tab:
      -Clicking on adding a profile picture (only works from APK not the phonegap app) changes your profile picture.
      -Entering a new password in the password field triggers an event to show a new text field to confirm your password. Log-out by closing the app and then try your old password. It says it should be invalid. Then try the new password and it should log you in succesfully!



 