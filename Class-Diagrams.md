Class Diagrams
**SemanticTag**:
-----
tagName: String<br/>
tagID: long<br/>
relatedTags: List\<SemanticTag\><br/>

getName(): String<br/>
getID(): long<br/>
getTag(): List\<SemanticTag\><br/>

### **Notifications**:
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



