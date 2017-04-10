Please click to see [Use Case Diagram](https://github.com/bounswe/bounswe2017group9/wiki/Use-Case-Diagram)

## #1 Sign up
**Actor(s):** Unregistered User 

**Goal:** Creating an account succesfully.

**Preconditions:** User shall not have an account before.

**Steps:**
* User will enter the website.
* User will press the sign-up button.
* User will be directed to sign-up page. 
* User will fill the registration form.(Required fields are name, e-mail and password).
* User will click the 'Create Account' button.
* System check the username and e-mail is not in the account database and the password is valid.
* An activation e-mail will be sent to the given e-mail address.
* The user clicks to the sent link.

**Postconditions:** 
* An account will be created for the user after verification.

## #2 Login
**Actor(s):** Registered User

**Goal:** Successfully logging in into user account

**Preconditions:** The user shall have a verified account.

**Steps:**
* User will open the website.
* User will press the login button.
* The user will be directed to the login page.
* The user will fill name/email field and enter his/her password or press the 'Continue with Facebook' button.
* System will check the password and name/email are matching.

**Postconditions:** 
* If the name/email matches the password or the system recognizes the given Facebook account, the user will be able to access his/her account and headed to the homepage.
* If the information is invalid, the system will warn user for the invalid information.

## #3 Forgot Password
**Actor(s):** Registered User

**Goal:** Change the registerd users password 

**Preconditions:** 
* User can not login to system.
* Only registered users can use successfully because of mail system.

**Steps:**
* User clicks on the 'Forgot Password?' button and go to page.
* User writes his mail and click to send button.
* User gets an email from system about creating new password.
* User writes his new password  and save.
* User can sign in with new password.

**Postconditions:** 
* System will save the new password of the user.

## #4 Basic Search
**Actor(s):** Registered and Unregistered User

**Goal:** Search users, upcoming concerts, locations and artists with any key.

**Preconditions:** 
* Both registered and unregistered users can search. 

**Steps:**
* User clicks on the explore button and go to the search page.
* User can search the concerts by writing a keyword. 
* User clicks on the search button and see the results.

**Postconditions:** 
* System will search, and according to the criteria that user writes it will show the results to user.

## #5 Advanced Search
**Actor(s):** Registered and Unregistered User

**Goal:** Search users and upcoming concerts with any key , date , genre , location or price.

**Preconditions:** 
* Both registered and unregistered users can search. 

**Steps:**
* User clicks on the explore button and go to the search page.
* User can search the concerts according to the these conditions;
   - Any keyword
   - Genres  
   - Location
   - Date
   - Price Range
* User can combine the filters by choosing different conditions.
* User clicks on the search button and see the results.

**Postconditions:** 
* System will search the concerts with the criteria that user writes and show the results to user.
  
## #6 Edit Profile
**Actor(s):** Registered User

**Goal:** Change the information displayed on the user's profile page.

**Preconditions:** 
* The action must be completed by a registered user only.

**Steps:**
* Registered user clicks on his profile page.
* Registered user clicks on "edit info" button.
* Registered user changes the information:
  * Location
  * Interests
  * Name/Surname
  * Attending concert status

**Postconditions:** 
* System changes the information on user's profile page according to the user's input.
* User's profile information is available for all users to see.

## #7 Create Concerts
**Actor(s):** Registered Users

**Goal:** Create a page about an upcoming concert.

**Preconditions:** 
* The action must be completed by a registered user only.

**Steps:**

* Registered user clicks on create a new concert button
* Registered user fills out the information required to create a concert:
  * Artist/Band name
  * Genre
  * Location
  * Date
* System searches and displays concerts for given input.
* If the user agrees that there's a duplicate concert, the page can't be created.
* If the user doesn't agree that there's a duplicate concert, user completes the creation by clicking the confirm button.

**Postconditions:** 

* System will create a new concert page according to the information given by user.

## #8 Edit Concerts
**Actor(s):** Registered Users

**Goal:** Edit a concert page which has been created by the same registered user.

**Preconditions:** 
* The action must be completed by a registered user only.
* The registered user shall be on the concert page that he/she has previously created.

**Steps:**
* Registered user clicks on a concert page that he/she has previously created.
* Registered user clicks on edit concert button.
* Registered user edits the information about the concert which he/she wants to edit:
  * Artist/Band name
  * Location
  * Date
  * Tags
* Registered user clicks on apply button.

**Postconditions:** 
* System edits the related concert page.
* The other information, comments, ratings and attendee informations remain the same as they were before editing.
* The edited concert page is displayed.

## #9 Delete Concerts
**Actor(s):** Registered Users

**Goal:** Delete a concert page which has been created by the same registered user.

**Preconditions:** 
* The action must be completed by a registered user only.
* The registered user shall be on the concert page that he/she has previously created.

**Steps:**
* Registered user clicks on a concert page that he/she has previously created.
* Registered user clicks on delete concert button.
* A warning window pops up.
* Registered user completes the process by clicking the confirm button.

**Postconditions:** 
* The related concert page becomes invisible for everyone.
* System deletes all related information.

## #10 Create Comments
**Actor(s):** Registered User

**Goal:** Adding a Comment on a Concert

**Preconditions:**
* User shall sign in the system.
* User shall be on the concert/artist page.

**Steps:**
* User clicks a concert/artist.
* Concert/Artist page is shown.
* User fills the free area on the bottom of the comment list.
* User pushes to comment button.
* System takes the input and processes it.

**Postconditions:**
* Comment is added to end of the list.
* Topic is added to user's commented on list.

## #11 Edit Comments
**Actor(s):** Registered users.

**Goal:** Editing a comment.

**Preconditions:**
* User shall sign in the system.

**Steps:**

* User will click on "Edit" tab for which comment will be changed.
* User will change the comment.


**Postconditions:**
* User who edited the comment shall be able to see the past version of the change.

## #12 Delete Comments
**Actor(s):** Registered user who added the comment.

**Goal:** Deleting comment or comments

**Preconditions:**
* Registered user who added the comment shall find the comment inappropriate.

**Steps:**

* User will click on the comment.
* User will check the delete option.
* User will approve that.

**Postconditions:**
* User removed the comment and it becomes invisible for users.

## #13 Sort Comments
**Actor(s):** Registered users.

**Goal:** Looking the comments with chosen choice, taken most like comment to fewer, or latest comment to earlier.

**Preconditions:**
* User shall sign in the system.
* Comments were listed from taken most like comment to fewer. 

**Steps:**
* User will click on the sort comments option.

**Postconditions:**
* Comments were listed from latest comment to earlier.

## #14 Up/down vote for comments
**Actor(s):** Registered users.

**Goal:** Showing a users' thougth about a comment.

**Preconditions:**
* User shall sign in the system.
* User like or dislike a comment.
* User shall see the number of likes and dislikes of the comment.

**Steps:**
* User will click on the like or dislike button.

**Postconditions:** 
* System increases by one the number of likes or dislikes of the comment.
* User shall see the number of likes and dislikes of the comment with the change of his/her vote.

## #15 Create Review
**Actor(s):** Registered User

**Goal:** Create a review for an attended concert to be displayed on the user's profile page.

**Preconditions:** 
* The action must be completed by a registered user only.

**Steps:**
* Registered user clicks on an attended concert page.
* Registered user clicks on <create review> button
* Registered user writes his/her review.
* Registered user rates the concert on a scale of 1 to 5 where 1 is the lowest and 5 is the highest.
* Registered user clicks on <apply> button.

**Postconditions:**
* System creates a review for the concert.
* The review is displayed under the concert page.
* The review and rating are displayed on the user's profile page.
* Concert average rating changes according to the new rating.

## #16 Edit Review
**Actor(s):** Registered User

**Goal:** Edit a review for an attended concert to be displayed on the user's profile page.

**Preconditions:** 
* The action must be completed by a registered user only.

**Steps:**
* Registered user clicks on an attended concert page.
* Registered user clicks on edit review button.
* Registered user edits the part of the form which he/she wants to edit.
* Registered user clicks on apply button.


**Postconditions:** 
* System edits the review for the concert.
* The review which is edited is displayed under the concert page.
* The review and/or rating that are edited are displayed on the user's profile page.
* If the registered user edits the rate of the concert, the concert average rating changes according to the new rating.


## #17 Follow user
**Actor(s):**Registered User

**Goal:**Following a user successfully

**Preconditions:** 
* The action must be completed by a registered user only.

**Steps:**
* User will click on the user's profile page link which will be followed.
* On the profile page, user will click on the follow button.
* The system will inform that "Following completed".

**Postconditions:** All things about the user will appear when posted.

## #18 Concert information flag
**Actor(s):**Registered User

**Goal:**Affirm the location of Concert

**Preconditions:** 
* The action must be completed by a registered user only.
* User has knowledge about location of concert
* User shall be on the concert page.

**Steps:**
* Registered user clicks on a concert page.
* User will click on the true(tick) or false(cross) button for one of the following property:
  * Location
  * Date
  * Artist name
  * Concert name
  * Price
* When cross button is clicked a substitute information must be given. 

**Postconditions:** 
* System increases by one the number of ticks or crosses.
* When number of crosses reaches the limit an alternative location will be selected.

## #19 View Concert Page
**Actor(s):**Registered and Unregistered User

**Goal:**See the concert details

**Preconditions:**
* The action can be completed by both registered and unregistered users.
* User is interested in the concert

**Steps:**
* Any user clicks on a concert page link in anywhere.
* User will gather information about the concert by looking at concert page and scrolling down (if necessary)

**Postconditions:**
* Registered user might decide to attend this concert.
* Unregistered user might signup into application.

## #20 Get Recommendations
**Actor(s):**Registered User

**Goal:**See the recommended concerts

**Preconditions:**
* The action can be completed by only registered users.
* User must have a concert history and interested genres.

**Steps:**
* The user clicks on "get recommendations" button, on the search page.
* System searches for recommended concerts using semantic tags and displays them on the same page.

**Postconditions:**
* Registered user might decide to go one of the recommended concerts.