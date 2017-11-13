### Glossary
* **System**: The social platform software about the musical interests and concerts project that we are developing.

* **Mobile application**: A computer program designed to run on mobile phones.

* **Android**: Platform for mobile applications to be able to run on.

* **Users**: The people who will use the mobile and web applications.
	* **Unregistred User**: A person who enters the system with limited access.
	* **Registered User**: A person who have created his/her account and use the application with full access.

* **Username**: A unique sequence of characters used to identify a user or an email address.

* **Password**: A secret series of characters that enables a user to access his/her own account. The password helps ensure that unauthorized users do not access the that account. In addition, data files and programs may require a password.

* **Sign up**: Providing an e-mail and a password and in return being accepted by the system as a registered user. Registered users have privilege interfere with the content on the system.

* **Login/Sign in** : Entering the system with using username and password.

* **Registration form**: A page that unregistered user sign up to the system with providing username, password and required personal information.

* **Profile page**: A page of a registered user where he/she could set his/her concert preferences and add/update personal information. Photos, sharing and comments may be included in the profile.

* **Account**: A record in the system that is assigned to every registered user.Registered users with accounts can create new concerts, make comments, edit their profile pages, vote on concerts etc.

* **Genre**: Categories for identifying music types such as; rap, rock, pop, jazz.

* **Location**: Place that concerts will be organized or a place around the user. 

* **Rating/Vote**: Evaluating concerts/artists by registered users.

* **Comment**: Sharing opinions about the concerts, artists.

* **Recommendation**: Notifying a user about concerts that he/she can like. 

* **Searching**: A part of the system that registered/unregistered users are able to find their interests by typing it.
 
* **Semantic Tag**: Tags that have specific meanings for the object that is defined.


***

## **1.Functional Requirements**

* 1.1. User Requirements  
      * 1.1.1. Unregistered Users  
  
          * 1.1.1.1 Unregistered users shall register to the system by filling registration form. 
             * 1.1.1.1.1 Unregistered users shall confront a registration form requesting `username`, `e-mail` and `password`. 
             * 1.1.1.1.2 Unregistered users shall have the option of entering location information on the registration form.
          * 1.1.1.2 Unregistered users shall be able to register to the system with social media accounts such as Facebook, Twitter, Google+.
          * 1.1.1.3 Unregistered users shall be able to search for upcoming concerts and past concerts.
          * 1.1.1.4 Unregistered users shall be able to view upcoming concerts and past concerts.
          * 1.1.1.5 Unregistered users shall be able to view the comments.
      * 1.1.2. Registered Users  
  
          * 1.1.2.1 Registered users shall login to the system with registered e-mail/username and password or Spotify accounts.
          * 1.1.2.2 Registered users shall have a profile page.
              * 1.1.2.2.1 The profile page shall have the information of the concerts which the registered user will attend and attended.
              * 1.1.2.2.2 The profile page shall have the comments of the registered user about concerts.
              * 1.1.2.2.3 The profile page shall have the information of concerts which the registered user commented about.
              * 1.1.2.2.4 The profile page shall have the information of concerts which the registered user rated.
          * 1.1.2.3 Registered users shall be able to edit the profile page.
          * 1.1.2.4 Registered users shall be able to reset their passwords.
          * 1.1.2.5 Registered users shall be able to create pages for upcoming concerts.
              * 1.1.2.5.1 Registered users shall be able to create concert pages with `concert name`, `artist`, `date` and `location`.
              * 1.1.2.5.2 Registered user shall be able to provide `semantic tags` which can be artist, location and genre information related to the concert.
          * 1.1.2.6 Registered users shall be able to mark a past concert as `attended`, or as `will attend`  if the concert date hasn’t arrived yet. 
          * 1.1.2.7 Registered users shall be able to follow or unfollow other registered users.
          * 1.1.2.8 Registered users shall be able to rate the concerts that they attended .
          * 1.1.2.9 Registered users shall be able to vote the comments as 'up-vote' and 'down-vote'.
          * 1.1.2.10 Registered users shall be able to add their `musical interests` to their profile page.
              * 1.1.2.10.1 Musical interests can be artist/band name and genre information.
          * 1.1.2.11 Registered users shall be able to use comment categories when adding a comment. 


* 1.2. System Requirements  
  
      * 1.2.1. Displaying a Concert Page  
  
         * 1.2.1.1 The system shall provide `concert name`, `artist`, `date` and `location` in a concert page.
             * 1.2.1.1.1 The system should show the `semantic tags` related to the concert, which are given by users.
         * 1.2.1.2 The information displayed on a concert page shall include comments and ratings.
         * 1.2.1.3 The system shall offer tick(✓) and cross(x) option to the registered users in order to prevent false concert announcements by using crowd-sourced information.
         * 1.2.1.4 The system shall offer similar concerts option when creating a concert page in order have only one page for each concert  by using crowd-sourced information.
  
      * 1.2.2. Displaying a Profile Page  
  
         * 1.2.2.1 The system shall provide the concert history of the owner of the profile page.
         * 1.2.2.2 The system shall provide the concerts that are marked as `attended` or `will attend` by the owner of the profile page.
         * 1.2.2.3 The system shall provide the `musical interest` information of the owner of the profile page.
  
      * 1.2.3. Following/Unfollowing a User
  
         * 1.2.3.1 The system shall provide the option of following/unfollowing users to users.
         * 1.2.3.2 The system shall give notifications to users when the users who they follow mark a concert as `will attend`.
  
      * 1.2.4. Commenting  
  
         * 1.2.4.1 The system shall let the registered users write comments about the mentioned concert.
         * 1.2.4.2 The system shall let the registered users up-vote/down-vote the comments about the mentioned concert.
         * 1.2.4.3 The system shall show the most up-voted comments as default.
           * 1.2.4.3.1 The system shall have an option to show the latest comments.
         * 1.2.4.4 The system shall provide comment catagories to the users.
  
      * 1.2.5. Rating  
  
         * 1.2.5.1 The system shall let the users who have marked a concert as `attended`, rate the mentioned concert as a number between 1 to 5 where 5 being the highest and 1 being the lowest possible rating.
  
      * 1.2.6. Marking
  
         * 1.2.6.1 The system shall let users mark a concert as `attended` or `will attend`.
  
      * 1.2.7. Searching
  
         * 1.2.7.1 The system shall let users conduct a basic and an advanced search for concerts or users.
         * 1.2.7.2 The results of a search shall based on `concert name`, `username`, `artist`, `location`, `date` or `semantic tag` information which are related to the given input.
            * 1.2.7.2.1 The system shall include `semantic tags` to the search which can be artist, location and genre information related to the given input.
                * 1.2.7.2.1.1 The system shall provide `semantic tags` from a third party application. (WikiData)
            * 1.2.7.2.2 The system shall be able to search from more than one given inputs and it may include time intervals.
         
      * 1.2.8. Recommending
  
         * 1.2.8.1 The system shall provide recommendations to the users based on their concert history, location information, musical interests and the users they follow.
             * 1.2.8.1.1 The system shall recommend the concerts having common `semantic tags` with the mentioned recommendations above.
         * 1.2.8.2 The system shall be able to fetch data from WikiData and these fetched data should return as a recommendation.
  
  
## **2.Non-Functional Requirements**<br />

***
* 2.1 Language<br /> 

      * 2.1.1 User interface shall have English version.

* 2.2 Portability<br />

      *  2.2.1 All the system shall have Mobile(Android) and Web version.
      *  2.2.2 The location should be provided by Google Maps API.

* 2.3 Flexibility<br />

      * 2.3.1 New features that are requested by customer should be performed efficiently. 
              * 2.3.1.1 Not yet requested features such as buying tickets to the concerts shall be implemented without much effort when the customer wants to integrate them to the system.
      * 2.3.2 The system shall be documented in a readable way and codes shall be commented properly.
              * 2.3.2.1 Each person who starts to contribute the project shall inform and explain to other team members about the changes they have made.

* 2.4 Reliability<br />

      * 2.4.1 All the system shall backed up everyday.

* 2.5 Accessibility<br />

      * 2.5.1 The system shall be able to work 7 days 24 hours, not accounting for unexpected downtimes and planned updates.
      * 2.5.2 Situations that cause problems shall be handled in at most 1 hour. 
      * 2.5.3 Waiting time for any page shall be at most 1 second.
    
* 2.6 Security<br />

      * 2.6.1 User's password and information shall be protected.
           * 2.6.1.1 Users shall have at least 8 characters in their passwords.
           * 2.6.1.2 Users shall have at least 1 numeric, 1 special character and 1 letter in their passwords.

References:<br/>
https://www.tutorialspoint.com/software_engineering/software_requirements.htm <br/>
https://www.quora.com/Whats-the-difference-between-user-requirements-and-system-requirements<br/>
http://www.inf.ed.ac.uk/teaching/courses/ip/CS2Ah0405-SoftwareRequirements.pdf