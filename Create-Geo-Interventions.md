# Overview
* Every geo-intervention needs two components: a **_title_** and **_locations_**. 
* Each entry under **_locations_** is an intervention triggered whenever you are at the indicated location.
* Your JSON configuration must be a valid JSON object and you can validate [here](https://jsonlint.com/).

# Parameters
* **_geo_label_** (req): label for users. E.g. if you enter `home` then users will be asked to provide an address for `home`.
* **_trigger_** (req): can be one of **_enter_**, **_exit_**, or **_enter_exit_**.
* **_action_** (optional): can be one of **_pam_**, **_push_survey_**, or **_push_notif_**. 
* **_app_id_** (optional / android only): e.g. `com.facebook.katana` [(Facebook)](https://play.google.com/store/apps/details?id=com.facebook.katana), `com.google.android.calendar` [(Google Calendar)](https://play.google.com/store/apps/details?id=com.google.android.calendar&hl=en_US).
* **_survey_elements_** (optional): same as `elements` field in an Rsuite survey ([see example survey elements](https://github.com/fnokeke/beehive/wiki/Creating-Surveys)).



# Examples
### Emotion Prompt After Leaving Work
```
{
	"title": "emo-work",
	"locations": [
{
		"geo_label": "work",
		"trigger": "exit",
		"action": "pam"
	}]
}
```

### Emotion Prompt at Home and Work
```
{
	"title": "emo-home-work",
	"locations": [{
			"geo_label": "home",
			"trigger": "exit",
			"action": "pam"
		},
		{
			"geo_label": "work",
			"trigger": "exit",
			"action": "pam"
		}
	]
}
```

### Plan at Work / Meditate at Home ([Using Headspace App](https://play.google.com/store/apps/details?id=com.getsomeheadspace.android&hl=en_US))
```
{
	"title": "plan-meditate",
	"locations": [{
			"geo_label": "work",
			"trigger": "enter",
			"action": "push_notif",
			"app_id": "com.google.android.calendar"
		},
		{
			"geo_label": "home",
			"trigger": "exit",
			"action": "push_notif",
			"app_id": "com.getsomeheadspace.android"
		}
	]
}
```


### Push Survey in the Gym
```
{
	"title": "plan-meditate",
	"locations": [{
		"geo_label": "gym",
		"trigger": "enter",
		"action": "push_survey",
		"survey_elements": [{
			"identifier": "gym-mode",
			"type": "singleChoiceText",
			"text": "Are you ready for your workout?",
			"optional": false,
			"items": [{
					"prompt": "Yes - always ready.",
					"value": "yes-always-ready"
				},
				{
					"prompt": "Yes - somewhat",
					"value": "yes-somewhat"
				},
				{
					"prompt": "No",
					"value": "no"
				}
			]
		}]

	}]
}
```

### Two Different Surveys for When Enter/Exit Work
```
{
	"title": "plan-meditate",
	"locations": [{
			"geo_label": "work",
			"trigger": "enter",
			"action": "push_survey",
			"survey_elements": [{
				"identifier": "work-mode-enter",
				"type": "singleChoiceText",
				"text": "How do you feel coming into work today?",
				"optional": false,
				"items": [{
						"prompt": "Overwhelmed - so much to do.",
						"value": "overwhelmed"
					},
					{
						"prompt": "In control but so much to do",
						"value": "in-control"
					},
					{
						"prompt": "Just ok",
						"value": "just-ok"
					},
					{
						"prompt": "Relaxed day",
						"value": "relaxed"
					},
					{
						"prompt": "I hate it!",
						"value": "hate"
					}
				]
			}]
		},
		{
			"geo_label": "work",
			"trigger": "exit",
			"action": "push_survey",
			"elements": [{
					"identifier": "productivity",
					"type": "singleChoiceText",
					"text": "How will you rate your productivity at work today?",
					"items": [{
							"prompt": "Not productive at all",
							"value": "not productive at all"
						},
						{
							"prompt": "Somewhat productive",
							"value": "somewhat productive"
						},
						{
							"prompt": "Undecided",
							"value": "undecided"
						},
						{
							"prompt": "Productive",
							"value": "productive"
						},
						{
							"prompt": "Very productive",
							"value": "very productive"
						}
					]
				},
				{
					"identifier": "how was your day today",
					"type": "textfield",
					"text": "How was your day today?"
				}
			]
		}
	]
}
```
