


### Run local server
```
python manage.py runserver
```

---
### Getting started
Below are a few important files you might want to look at.
```
* models.py - define database model. 
* views.py  - file that contains methods to http handles requests.
```

---
### Upgrading the database
##### Update the database after making changes to the model
```
python manage.py db migrate
python manage.py db upgrade
```

##### Target database is not up to date error
```
If a table already exists and you change or recreate its properties then you may see this error while running the  database migrate command. Follow the steps below to solve this problem.
1. Delete the previous tables with the exact names.
2. Remove migrations folder to delete the migration history.
3. run db init to create new migrations folder 
4. run db migrate 
5. run db upgrade
```

---
### Deep links
Deep linking are used to navigate between the web and applications. Deep links allow us to redirect to an app on a mobile device from a web page. Some examples are shown below.
Deep linking for mobile apps

#### for Android
* http://io.smalldatalab.android.pam
* http://io.smalldatalab.android.ohmage

#### for iOS
- io.smalldatalab.pam://
- io.smalldatalab.ohmage://

---
### Ohmage server
Beehive uses Ohmage server to store participant data. Details about Ohmage integration can be found in the link below.

* [Ohmage github wiki](https://github.com/smalldatalab/omh-dsu/wiki)
* [Ohmage homepage](http://smalldata.io/ohmage-omh-website/)


---
### Ohmage server response

```
{
   "access_token": "cxbxx6ar-ax18-09xv-2x7f-35x7xxxxx91c",
   "token_type": "bearer",
   "refresh_token": "30xxx2v5-0360-4xx2-bxx5-532bxxxxx913",
   "expires_in":12345,
   "scope": “write_data_points”
}
```

