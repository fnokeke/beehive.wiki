Welcome to the rep wiki!

This page contains the beehive API documentation for developers.

---
### Beehive participant registration process
The APIs required to complete the registration are described below.

![Beehive Participation Registration](https://github.com/fnokeke/rep/blob/dev/rep/static/images/Beehive-register.png)

---
### /google_login_participant
Endpoint to register a new participant in an experiment.
* Request type : GET 
* URL: https://slm.smalldata.io/google_login_participant

##### REQUEST
```
curl -i -X GET https://slm.smalldata.io/google_login_participant
```
##### RESPONSE
Response - redirects to app on success or return error on failure.
```
SUCCESS : redirects back to app with email as a parameter.  (To be done)
FAILURE : returns http status code 400 or 500
```


---
### /enroll
Endpoint to enroll a participant in an experiment. Request format is shown below.
* Request type : POST 
* URL: https://slm.smalldata.io/enroll

##### REQUEST
```
curl -i -X POST -H "Content-Type: application/json" -d '{"email": "xyz@yahoo.com", "code": "f34cc0"}' http://127.0.0.1:5000/enroll
```
* The parameter ``` email ``` is the email address of the participant.
* The parameter ``` code ``` is the unique experiment code.

##### RESPONSE
Response - returns HTTP 200 on success and json message on success or error on failure.

SUCCESS : returns http status code 200 
```
{
 "experiment": {"code": "9cca2a", 
                "description": "When the night is dark and world is full of terror ", 
                "end_date": "2017-10-26 05:00:00", "title": "just do it", 
                "label": "Rambo filming match", 
                "created_date": "2017-10-01 19:06:47.992697", 
                "app_usage": false, 
                "start_date": "2017-10-01 05:00:00", 
                "screen_events": true
                }, 
 "protocols": [
               {"end_date": "2017-10-07 00:00:00", 
                "start_time": "12:00:00", 
                "start_date": "2017-10-02 00:00:00", 
                "frequency": "Daily", 
                "end_time": "15:00:00", 
                "created_date": "2017-10-01 19:06:47.998840", 
                "id": 3, 
                "exp_code": "9cca2a", 
                "method": "Push Notification"
               }
              ]
}
```

FAILURE : returns http status code 400 or 500
```
{"error": "Invalid experiment code"}
```
