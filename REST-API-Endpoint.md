# Base URL
`http://concerterservice-env.yzkzigt6vn.eu-central-1.elasticbeanstalk.com`

Here is the [documentation](https://app.swaggerhub.com/apis/Concerter/Concerter-RESTService/1.0.0).

# User Operations
* ## /user
  * Method = POST 
  * Purpose = Logging in a user by sending username and password to this endpoint.
  * Sample Request Body :
      `{
	"email":"fatih@gmail.com",
	"password":"54321"
}`
  * Sample Response : `{"id":5,"email":"fatih@gmail.com","followers":0,"followings":0,"photo_path":"localhost:8080/photo"}`

* ## /new-user
  * Method = POST
  * Purpose = Signing up a user by sending necessary user info
  * Sample Request Body : 
    `{
	"email":"fatih@gmail.com",
	"password":"54321",
	"followers":0,
	"followings":0,
	"photo_path":"localhost:8080/photo"
}`
  * Sample Response :
    `OK.`