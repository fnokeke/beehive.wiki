Welcome to the rep wiki!

This page contains the beehive API documentation for developers.

---
### Beehive participant registration process
The APIs required to complete the registration are described below.

![Beehive Participation Registration](https://github.com/fnokeke/rep/blob/dev/rep/static/images/Beehive-register.png)

---
### /google_login_participant
Endpoint to register a new participant in an experiment using mobile app.
* URL: https://slm.smalldata.io/google_login_participant

---
### /enroll
Endpoint to enroll a participant in an experiment. Request format is shown below.

##### REQUEST
```
curl -i -X POST -H "Content-Type: application/json" -d '{"email": "xyz@yahoo.com", "exp_code": "f34cc0"}' http://127.0.0.1:5000/enroll
```
* The parameter ``` email ``` is the email address of the participant.
* The parameter ``` exp_code ``` is the unique experiment code.

##### RESPONSE
Response - returns HTTP 200 on success and json message on success or error on failure.
```
SUCCESS : 200 
{"message": "Participant already enrolled"}  
FAILURE : 400 or 500
{"error": "Invalid experiment code"}
```

---
### /participant/register
Endpoint to enroll a participant in an experiment. Request format is shown below. 

##### REQUEST
```
 curl -i -X POST -H "Content-Type: application/json" -d '{"email": "mike@gmail.com", "application":"swift"}' http://127.0.0.1:5000/participant/register

```
* The parameter ``` email ``` is the email address of the participant.
* The parameter ``` application ``` is the type of application. It can be either ``` swift ``` or ``` objc ```. This parameter is used to select the redirect url for the response.

##### RESPONSE
```
SUCCESS : 200 
{"message": "Participant already registered"}
FAILURE : 400 or 500
{"error": "email is required"}
```