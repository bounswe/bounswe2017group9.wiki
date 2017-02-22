# Requirements


## **1.Functional Requirements**

* 1.1. User Requirements 
      * 1.1.1. Unregistered Users
          * 1.1.1.1 Unregistered users shall register to the system by filling registration form. 
             * 1.1.1.1.1 Unregistered users shall confront a registration form requesting `username`, `e-mail` and `password`. 
             * 1.1.1.1.2 Unregistered users shall have the option of entering location information on the registration form.
          * 1.1.1.2 Unregistered users shall be able to search for upcoming concerts.
      * 1.1.2. Registered Users
          * 1.1.2.1 Registered users shall login to the system with registered e-mail/username and password.
          * 1.1.2.2 Registered users shall have a profile page.
          * 1.1.2.3 Registered users shall be able to edit the profile page.
          * 1.1.2.4 Registered users shall be able to reset their passwords.
          * 1.1.2.5 Registered users shall be able to create pages for upcoming concerts.
          * 1.1.2.6 Registered users shall be able to mark a past concert as `attended`, or as `will attend`  if the concert date hasn’t arrived yet. 
          * 1.1.2.7 Registered users shall be able to follow or unfollow other registered users.
          * 1.1.2.8 Registered users shall be able to rate the concerts that they attended as 'up-vote' and 'down-vote'.
          * 1.1.2.9 Registered users shall be able to comment on the concerts that they attended.



* 1.2. System Requirements **(Needs Revision)**  
      * 1.2.1. Signing In/Up  
          * 1.2.1.1 The system shall let users sign in by providing their `username`/`e-mail address` and `password`.
          * 1.2.1.2 The system shall let users register by filling registration form.
             * 1.2.1.2.1 Registration form shall request a unique `username`, and `e-mail` with `password`.
             * 1.2.1.2.2 Registration form shall let users have an option to enter `location information`.
          * 1.2.1.3 The system shall let users reset his/her `password` by requesting their `username`/`e-mail address`.
          * 1.2.1.4 The system should let users integrate their other social media accounts such as Facebook,Twitter,Google+.
      * 1.2.2. Managing Account
          * 1.2.2.1 The system shall let users change their `username`, `e-mail address`, `password` and `location information`.
          * 1.2.2.2 The system shall let users edit their profile page.
             * 1.2.2.2.1 The system shall let users unmark the concerts from their concert history, which were previously has been marked as `attended` or `will attend`.
             * 1.2.2.2.2 The system shall let users change their `musical interests` which can include artist/band name and genre information.
      * 1.2.3. Creating a Concert Page
          * 1.2.3.1 The system shall let users create concert pages by providing `concert name`, `artist`, `date` and `location`.
             * 1.2.3.1.1 The system shall let users have an option to enter `semantic tags` which can be artist, location and genre information related to the concert.
      * 1.2.4. Displaying a Concert Page
         * 1.2.4.1 The system shall provide `concert name`, `artist`, `date` and `location` in a concert page.
             * 1.2.4.1.1 The system may provide `semantic tags` which can be artist, location and genre information related to the concert.
         * 1.2.4.2 The system shall provide the rating score of a past concert.
         * 1.2.4.3 The system shall provide comments (if there are any).
      * 1.2.5. Displaying a Profile Page
         * 1.2.5.1 The system shall provide the concert history of the owner of the profile page.
         * 1.2.5.2 The system shall provide the concerts that are marked as `will attend` by the owner of the profile page.
         * 1.2.5.3 The system shall provide the `musical interest` information of the owner of the profile page.
      * 1.2.6. Following/Unfollowing a User
         * 1.2.6.1 The system shall provide the option of following/unfollowing users to users.
      * 1.2.7. Commenting
         * 1.2.7.1 The system shall let the users who have been marked a concert as `attended` write comments about the mentioned concert.
         * 1.2.7.2 The system shall let the users who have been marked a concert as `attended` up-vote/down-vote the comments about the mentioned concert.
         * 1.2.7.3 The system shall show the previously written comments with respect to the descending number of given votes.
      * 1.2.8. Rating 
         * 1.2.8.1 The system shall let the users who have been marked a concert as `attended` rate the mentioned concert.
      * 1.2.9. Marking
         * 1.2.9.1 The system shall let users mark a concert as `attended` or `will attend`.
      * 1.2.10. Searching
         * 1.2.10.1 The system shall let users search for concerts or users.
         * 1.2.10.2 The results of a search shall based on `concert name`, `username`, `artist`, `location`, `date` or `semantic tag` informations which are related to the given input.
             * 1.2.10.2.1 The system shall include `semantic tags` to the search which can be artist, location and genre information related to the given input.
         * 1.2.10.3 The system shall let users make a location based search.
      * 1.2.11. Recommending
         * 1.2.11.1 The system shall provide recommendations to the users based on their concert history, location information, musical interests and the users they follow.
             * 1.2.11.1.1 The system shall recommend the concerts having common `semantic tags` with the mentioned recommendations above.
      * 1.2.12. Notifying
         * 1.2.12.1 The system shall give notifications to users when the users who they follow mark a concert as `will attend`.

## **2.Non-Functional Requirements**<br />
* 2.1 Language<br /> 
      * 2.1.1 User interface shall have English version.
* 2.2 Portability<br />
      * 2.2.1 All the system shall have Mobile(Android) and Web version.
      * 2.2.2 The location should be provided by Google Maps API.
* 2.3 Flexibility<br />
      * 2.3.1 New features that are requsted by customer should be performed efficiently. 
      * 2.3.2 The system shall be documented in a readable way and codes shall be commented properly.
        * 2.3.2.1 Each person who starts to contribute the project shall be able to understand what was done.
* 2.4 Reliability<br />
      * 2.4.1 All the system shall be able to backed up everyday.
* 2.5 Accessibility<br />
      * 2.5.1 The system shall be able to work 7 days 24 hours except some updates and system problems.
      * 2.5.2 Situations that cause problems shall be handled in at most 1 hour. 
      * 2.5.3 Waiting time for any page shall be at most 1 second.    
* 2.6 Security<br />
      * 2.7.1 User's password and information shall be properly protected.
         * 2.7.1.1 Users shall have at least 8 characters in their passwords.
         * 2.7.1.2 Users shall have at least 1 numeric, 1 special character and 1 letter in their passwords.

References:<br/>
https://www.tutorialspoint.com/software_engineering/software_requirements.htm <br/>
https://www.quora.com/Whats-the-difference-between-user-requirements-and-system-requirements<br/>
http://www.inf.ed.ac.uk/teaching/courses/ip/CS2Ah0405-SoftwareRequirements.pdf
  
  
  
  
**Don't forget to delete the rest**  

1. Upcoming Concerts Page
  * 1.1. Information on the artist, location, and date shall be included.
    * 1.1.1 Additionally, genre, country of origin, or related information on artist/venue shall be included.  
  * 1.2. Location of the concert shall be provided by Google API.
2. Sharing and Logging the Concerts
  * 2.1. Marking concerts as “attended” or “will attend” shall be implemented.
  * 2.2. History of concerts that user attended shall be tracked.
3. User Following System
  * 3.1. Users shall get notified about concerts that other people attend.
4. Concert Search Engine
  * 4.1. All the information on concert page shall be considered by search engine.
    * 4.1.1 Artist name shall be considered.
    * 4.1.2 Venue name shall be considered.
    * 4.1.3 Date of the concert shall be considered.
  * 4.2. Semantic search using context information from semantic tags shall be included.
    * 4.2.1. Similar genre, similar artist results should show in semantic search.
  * 4.3. Location based search where user can filter concerts according to their location shall be implemented.  
5. Concert Recommendations
  * 5.1. Information on user’s page to make recommendations shall be used.
    * 5.1.1. Concert history of user shall be used.
    * 5.1.2. Followed users on user's profile page shall be used.
    * 5.1.3. User's preferred genre/band shall be used.
    * 5.1.4. Semantic tags associated with user should be used.
6. User Page Creation
  * 6.1. Location of the user should be included. (By Google Maps API)
  * 6.2. User's preferred genre/music type shall be included.
  * 6.3. User's concert reviews/ratings and comments shall be included.
  * 6.4. Followed users should be displayed on this page.
7. Concert rate/comment system
  * 7.1. Ratings of each concert shall be displayed on their individual page.  
  * 7.2. Comments shall be upvoted/downvoted to distinguish between related and unrelated content.  
8. Web and mobile application support (Android)  
