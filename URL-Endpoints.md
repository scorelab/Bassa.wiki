## URL endpoints

**/api/login**

Form data: user_name, password
Returns a auth token in response header for a successful login

**/api/user**
###### POST
Headers: Content-type : Application/JSON, token: <auth token>
JSON: ```{"user_name":"<username>", "password":"<password>", "auth":<authleval>, "email":"<email>"}  ```

*Auth levels*
* 0:ADMIN
* 1:STUDENT
* 2:ACADEMIC
* 3:NONACADEMIC

###### GET
Headers: token: <auth token>
Returns a JSON of all the users
###### DELETE
```/api/user/<username>  ```
Deletes the user from system. Adviced not to use.

###### PUT
```/api/user/<username>  ```
Headers: Content-type : Application/JSON, token: <auth token>
JSON: ```{"user_name":"<username>", "password":"<password>", "auth":<authleval>, "email":"<email>"}  ```
Update the given user

**/api/regularuser**
###### POST
Headers: Content-type : Application/JSON
JSON: ```{"user_name":"<username>", "password":"<password>", "email":"<email>"}  ```

**/api/user/blocked**
###### GET
Headers: token: <auth token>
Returns a JSON of all the blocked users
###### POST
```/api/user/blocked/<username>  ```
Headers: token: <auth token>
Blocks the given user

**/api/download**
###### POST
Headers: Content-type : Application/JSON, token: <auth token>
JSON: ```{"link":"<download link>"}  ```
###### GET
```/api/download/<page> ```
Headers: token: <auth token>
Returns JSON of all the completed downloads. Page contains 15 records ordered by added time. Page number is a int.

*Status*
* 0:DEFAULT- not started
* 1:STARTED - started ot finished yet
* 2:DELETED - download completed but deleted from disk
* 3:COMPLETED - download completed
* 4:ERROR - download error

###### DELETE
```/api/download/<id>  ```
Deletes the download only if it is not started.

**/api/download/rate/<id>**
###### POST
Headers: Content-type : Application/JSON, token: <auth token>
JSON: ```{"rate":"<rating between 0-5>"}  ```
Adds the rating to download. If exists, update.

**/api/user/downloads/<page>**
###### GET
Headers: token: <auth token>
Returns a JSON of all the downloads of current user. Page contains 15 records ordered by added time. Page number is a int.

**/api/download/<id>**
###### GET
Headers: token: <auth token>
Returns file as multipart form data. Does not return a new auth token header

**/api/user/requests**
###### GET
Headers: token: <auth token>
Returns a JSON of all the users who has signed up and not been approved yet

**/api/user/approve/<username>**
###### POST
Headers: Content-type : Application/JSON, token: <auth token>
Approve the user with given username
