# Base URL
`http://concerterservice-env.yzkzigt6vn.eu-central-1.elasticbeanstalk.com`

Here is the [documentation](https://swaggerhub.com/apis/Concerter/Concerter/1.0.0).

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





### Additional Documentation ###
Basic Search For RESTService: 

1)  URL : basicsearchuser/{username}
	HHTP Request : GET	

	EXAMPLE URL : basicsearchuser/ffg

	OUTPUT : 
	[
    {
        "id": 10,
        "name": "Fatih Guven",
        "email": "fatihguven@gmail.com",
        "followers": 0,
        "followings": 0,
        "photo_path": "localhost:8080/photo",
        "username": "ffguven"
    }
	]

2)  URL : basicsearchconcert/{concert}
	HTTP Request : GET

	EXAMPLE URL : basicsearchuser/david

	OUTPUT : 
	[
    {
        "id": 14,
        "name": "david gilmour",
        "created_by": {
            "id": 10,
            "name": "Fatih Guven",
            "email": "fatihguven@gmail.com",
            "followers": 0,
            "followings": 0,
            "photo_path": "localhost:8080/photo",
            "created_at": "Nov 15, 2017 4:03:35 PM",
            "updated_at": "Nov 15, 2017 4:03:35 PM",
            "last_login": "Nov 15, 2017 4:03:35 PM"
        },
        "created_by_id": 0,
        "artist": {
            "id": 19,
            "name": "Embedded Artist"
        },
        "location": {
            "id": 13,
            "longitude": 45.12312,
            "latitude": 63.43432,
            "city": "Istanbul",
            "address": "Bebek Mah. Nispetiye Cad. Test Sokak"
        },
        "date_time": "Dec 2, 1994 12:00:00 AM",
        "artist_id": 0,
        "location_id": 0,
        "min_price": 14,
        "max_price": 25,
        "rate": 5,
        "voter_amount": 14,
        "image_path": "localhost:image"
    }
	]

AdvancedSearch For RESTService :

1)  URL : advancedSearchPrice/{min}/{max}
	HTTP Request : GET

	EXAMPLE URL : advancedSearchPrice/65/100

	OUTPUT : 
	[
    {
        "id": 17,
        "name": "ali",
        "created_by": {
            "id": 10,
            "name": "Fatih Guven",
            "email": "fatihguven@gmail.com",
            "followers": 0,
            "followings": 0,
            "photo_path": "localhost:8080/photo",
            "created_at": "Nov 15, 2017 4:03:35 PM",
            "updated_at": "Nov 15, 2017 4:03:35 PM",
            "last_login": "Nov 15, 2017 4:03:35 PM"
        },
        "created_by_id": 0,
        "artist": {
            "id": 19,
            "name": "Embedded Artist"
        },
        "location": {
            "id": 13,
            "longitude": 45.12312,
            "latitude": 63.43432,
            "city": "Istanbul",
            "address": "Bebek Mah. Nispetiye Cad. Test Sokak"
        },
        "date_time": "Nov 26, 2017 3:43:36 PM",
        "artist_id": 0,
        "location_id": 0,
        "min_price": 70,
        "max_price": 110,
        "rate": 3,
        "voter_amount": 2,
        "image_path": "localhost:image2"
    }
	]


2)  URL : advancedSearch/{startDate}/{endDate}/{min}/{max}/{location}
 	HTTP Request : GET

 	EXAMPLE URL : advancedSearch/2017-08-05/2018-12-01/55/75/ist

	OUTPUT : 
	[
    {
        "id": 17,
        "name": "ali",
        "created_by": {
            "id": 10,
            "name": "Fatih Guven",
            "email": "fatihguven@gmail.com",
            "followers": 0,
            "followings": 0,
            "photo_path": "localhost:8080/photo",
            "created_at": "Nov 15, 2017 4:03:35 PM",
            "updated_at": "Nov 15, 2017 4:03:35 PM",
            "last_login": "Nov 15, 2017 4:03:35 PM"
        },
        "created_by_id": 0,
        "artist": {
            "id": 19,
            "name": "Embedded Artist"
        },
        "location": {
            "id": 13,
            "longitude": 45.12312,
            "latitude": 63.43432,
            "city": "Istanbul",
            "address": "Bebek Mah. Nispetiye Cad. Test Sokak"
        },
        "date_time": "Nov 26, 2017 3:43:36 PM",
        "artist_id": 0,
        "location_id": 0,
        "min_price": 70,
        "max_price": 110,
        "rate": 3,
        "voter_amount": 2,
        "image_path": "localhost:image2"
    }
	]

3)  URL : advancedSearchLocation/{location}
	HTTP Request : GET

	EXAMPLE URL : advancedSearchLocation/istan

	OUTPUT : 
	[{
        "id": 16,
        "name": "rihanna",
        "created_by": {
            "id": 10,
            "name": "Fatih Guven",
            "email": "fatihguven@gmail.com",
            "followers": 0,
            "followings": 0,
            "photo_path": "localhost:8080/photo",
            "created_at": "Nov 15, 2017 4:03:35 PM",
            "updated_at": "Nov 15, 2017 4:03:35 PM",
            "last_login": "Nov 15, 2017 4:03:35 PM"
        },
        "created_by_id": 0,
        "artist": {
            "id": 19,
            "name": "Embedded Artist"
        },
        "location": {
            "id": 13,
            "longitude": 45.12312,
            "latitude": 63.43432,
            "city": "Istanbul",
            "address": "Bebek Mah. Nispetiye Cad. Test Sokak"
        },
        "date_time": "Nov 26, 2017 3:42:08 PM",
        "artist_id": 0,
        "location_id": 0,
        "min_price": 20,
        "max_price": 50,
        "rate": 3,
        "voter_amount": 2,
        "image_path": "localhost:image2"
    }]

4)  URL : advancedSearchDate/{start}/{end}
	HTTP Request : GET

	EXAMPLE URL : advancedSearchDate/2000-01-01/2018-12-01

	OUTPUT : 
	[
	 {
        "id": 16,
        "name": "rihanna",
        "created_by": {
            "id": 10,
            "name": "Fatih Guven",
            "email": "fatihguven@gmail.com",
            "followers": 0,
            "followings": 0,
            "photo_path": "localhost:8080/photo",
            "created_at": "Nov 15, 2017 4:03:35 PM",
            "updated_at": "Nov 15, 2017 4:03:35 PM",
            "last_login": "Nov 15, 2017 4:03:35 PM"
        },
        "created_by_id": 0,
        "artist": {
            "id": 19,
            "name": "Embedded Artist"
        },
        "location": {
            "id": 13,
            "longitude": 45.12312,
            "latitude": 63.43432,
            "city": "Istanbul",
            "address": "Bebek Mah. Nispetiye Cad. Test Sokak"
        },
        "date_time": "Nov 26, 2017 3:42:08 PM",
        "artist_id": 0,
        "location_id": 0,
        "min_price": 20,
        "max_price": 50,
        "rate": 3,
        "voter_amount": 2,
        "image_path": "localhost:image2"
    }]
