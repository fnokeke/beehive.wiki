Welcome to the rep wiki!

This page contains the beehive API documentation for developers.

---
### /enroll
Endpoint to enroll a participant in an experiment. Request format is shown below.

##### REQUEST
```
curl -i -X POST -H "Content-Type: application/json" -d '{"email": "xyz@yahoo.com", "exp_code": "f34cc0"}' http://127.0.0.1:5000/enroll
```
##### RESPONSE
Response - returns HTTP 200 on success and json message on success or error on failure.
```
SUCCESS - {"message": "Participant already enrolled"}  
FAILURE - {"error": "Invalid experiment code"}

```
---