![Class Diagram](http://i.hizliresim.com/7qAgLr.png)

[XML file for Class Diagram](https://github.com/bounswe/bounswe2017group9/blob/master/Class%20Diagram.xml)
  
**SemanticTag**:  
---
tagName: String<br/>
tagID: long<br/>
relatedTags: List\<SemanticTag\><br/>

getName(): String<br/>
getID(): long<br/>
getTag(): List\<SemanticTag\><br/>

<br>

**Notifications**:  
---  
  
**Notification :** <br/>
   typeNotification: Integer<br/>
   titleNotification: String <br/>
   userId : long<br/>

   getNotificationType()<br/>
   setNotificationtType()<br/>
getTitleNotification()<br/>
setTitleNotification()<br/>
getUserId()<br/>

**Notification Type:**<br/>
System : Interger = 0<br/>
Users : Integer = 1<br/>
Concerts : Integer = 2<br/>

getType()<br/>
setType()<br/>

![](http://i.hizliresim.com/Npgy3Q.png)

<br>

**Concert**:  
---  
  
-concertName: String  
-concertID: Long Integer  
-creatorID: Long Integer  
-artistName: String  
-location: Location  
-date: String  
-time: String  
-semanticTagList:  List\<semanticTagID:Long Integer\>  
-priceRange: Pair\<Float\>  
-rate: Float  
-commentList: List\<commentID:Long Integer\>  
-attendeeList: List\<userID:Long Integer\>  
-concertImagePath: String  
-reports: Array\<  Pair\< voteCount:Integer, suggestion:String \>  \>  
-approved: Array\<Integer\>  
  
+getConcertName(): String  
+getConcertID(): Long Integer  
+getCreatorID(): Long Integer  
+getArtistName(): String  
+getLocation(): Location  
+getDate(): String  
+getTime(): String  
+getSemanticTagList():  List\<Long Integer\>  
+getPriceRange(): Pair\<Float\>  
+getRate(): Float  
+getCommentList(): List\<Comment\>  
+getAttendeeList(): List\<User\>  
+getConcertImagePath(): String  
+getReports(): Array\<Pair\< voteCount:Integer, suggestion:String \>  \>  
+getApproved(): Array\<Integer\>  
+setConcertName(String): Void  
+setArtistName(String): Void  
+setLocation(Location): Void  
+setDate(String): Void  
+setTime(String): Void  
+addSemanticTag(SemanticTag): Void  
+deleteSemanticTag(SemanticTag): Void  
+setPriceRange(Pair\<Float\>): Void  
+calculateRate(Float): Void  
+addComment(Comment): Void  
+deleteComment(Comment): Void  
+addAttendee(User): Void  
+deleteAttendee(User): Void  
+setConcertImagePath(String): Void  
+report(fieldID:Integer, suggestion:String): Void  
+approve(fieldID:Integer): Void  



**Location**:
---

longitude: Double  
latitude : Double  
city : String  
address : String  

getLongitude() : Double  
getLatitude() : Double  
getCity() : String  
getAddress() : String  
setLongitude(Double) : Void  
setLatitude(Double) : Void  
setCity(String) : Void  
setAddress(String) : Void  
pullLocation(String) : Void  
isLocationValid() : Boolean  