# Introduction
* Every geo-intervention needs two components: a **_title_** and **_locations_**. 
* Your entry must be a valid JSON object and you can validate it [here](https://jsonlint.com/).
* Each entry under **_locations_** is an intervention triggered whenever you are at that location.

# Parameters
* **_geo_label_** (req): label for users. E.g. if you enter `home` then users will be asked to provide an address for `home`.
* **_trigger_** (req): can be one of **_enter_**, **_exit_**, or **_enter_exit_**.
* **_action_** (optional): can be one of **_pam_**, **_push_survey_**, or **_push_notif_**. 
* **_app_id_** (optional / android only): e.g. `com.facebook.katana` [(Facebook)](https://play.google.com/store/apps/details?id=com.facebook.katana), `com.google.android.calendar` [(Google Calendar)](https://play.google.com/store/apps/details?id=com.google.android.calendar&hl=en_US).
* **_survey_elements_** (optional): Rsuite survey [see example surveys](https://github.com/fnokeke/beehive/wiki/Creating-Surveys).



# Examples
### Emotion Survey After Work
```
{
	"title": "emo-work",
	"survey_elements": [{
			"identifier": "introduction",
			"type": "instruction",
			"title": "Welcome to the Demography Assessment"
		},
		{
			"identifier": "gender",
			"type": "singleChoiceText",
			"text": "Gender",
			"items": [{
					"prompt": "Male",
					"value": "male"
				},
				{
					"prompt": "Female",
					"value": "female"
				},
				{
					"prompt": "Other",
					"value": "other"
				}
			]
		},
		{
			"identifier": "age",
			"type": "numericInteger",
			"text": "Age",
			"range": {
				"min": 18,
				"max": 99,
				"unitLabel": "years"
			}
		}
	]
}
```
