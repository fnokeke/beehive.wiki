# Creating Surveys
* Every survey needs two components: a **_title_** and an **_element_**. 
* Your survey must be a valid JSON object.
* You can validate your survey [here](https://jsonlint.com/).

# Examples
### Demography Survey
```
{
	"title": "Demography",
	"elements": [{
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

### Meditation Survey
```
{
	"title": "mindful",
	"elements": [{
		"identifier": "q1-mindful-engage",
		"type": "singleChoiceText",
		"text": "Did you do a mindfulness-based activity today?",
		"optional": false,
		"items": [{
				"prompt": "Yes - with app",
				"value": "yes-with-app"
			},
			{
				"prompt": "Yes - on my own",
				"value": "yes-on-my-own"
			},
			{
				"prompt": "No",
				"value": "no"
			}
		]
	}]
}
```

### Productivity Survey
```
{
	"title": "productivity",
	"elements": [{
			"identifier": "introduction",
			"type": "instruction",
			"title": "Welcome to the Productivity Assessment"
		},
		{
			"identifier": "productivity",
			"type": "singleChoiceText",
			"text": "How will you rate your productivity today?",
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
		},
		{
			"identifier": "results",
			"type": "instruction",
			"title": "Thanks!",
			"text": ""
		}
	]
}
```