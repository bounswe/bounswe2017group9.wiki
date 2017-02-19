# Requirements


## **1.Functional Requirements**

* 1.1. User Requirements 
      * 1.1.1. Unregistered Users
          * 1.1.1.1 Unregistered users shall register to the system by filling registration form. 
             * 1.1.1.1.1 Registration form shall include a unique `username`, and `e-mail` with `password`. These are mandatory fields. 
             * 1.1.1.1.2 Registration form should include location of user as non-mandatory field.
          * 1.1.1.2 Unregistered users shall be able to search for upcoming concerts.
      * 1.1.2. Registered Users
          * 1.1.2.1 Registered users shall login to the system with registered e-mail/username and password.
          * 1.1.2.2 Registered users shall have a profile page.
          * 1.1.2.3 Registered users shall edit the profile page.
          * 1.1.2.4 Registered users shall be able to reset their passwords.
          * 1.1.2.5 Registered users shall create pages for upcoming concerts.
          * 1.1.2.6 Registered users shall mark a past concert as `attended`, or as `will attend`  if the concert 
           date hasn’t arrived yet. 
          * 1.1.2.7 Registered users shall follow or unfollow other registered users.
          * 1.1.2.8 Registered users shall rate the concerts that they attended as 'up-vote' and 'down-vote'.
          * 1.1.2.9 Registered users shall comment on the concerts that they attended.



* 1.2. System Requirements


## **2.Non-Functional Requirements**<br />
* 2.1 Language<br /> 
      * 2.1.1 User interface shall have English version.
* 2.2 Portability<br />
      * 2.2.1 All the system shall have Mobile(Android) and Web version.
* 2.3 Flexibility<br />
      * 2.3.1 New features that are requsted by customer should be performed efficiently. 
* 2.4 Reliability<br />
      * 2.4.1 All the system shall be able to backed up everyday.
* 2.5 Accessibility<br />
      * 2.5.1 The system shall be able to work 7 days 24 hours.
* 2.6 Performance<br />
      * 2.6.1 (this part will be detailed later)
* 2.7 Security<br />
      * 2.7.1 User's password and information shall be properly protected.

References:<br/>
https://www.tutorialspoint.com/software_engineering/software_requirements.htm <br/>
https://www.quora.com/Whats-the-difference-between-user-requirements-and-system-requirements<br/>
http://www.inf.ed.ac.uk/teaching/courses/ip/CS2Ah0405-SoftwareRequirements.pdf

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
