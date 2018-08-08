# Requirements
* Every geo-intervention needs two components: a **_title_** and **_locations_**. 
* Your entry must be a valid JSON object and you can validate it [here](https://jsonlint.com/).
* Each entry under **_locations_** is an intervention triggered whenever you are at that location.

# Parameters
* **_geo_label_** is label for users. E.g. if you enter `home` then users will be asked to provide an address for `home`.
* **_trigger_** can be one of **_enter_**, **_exit_**, or **_enter_exit_**.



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
