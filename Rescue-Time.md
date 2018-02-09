# Developer guide for rescue time
Rescue time API guide can be found [here](https://www.rescuetime.com/apidoc)

Rescue time daily-summary-feed API guide can be found [here](https://www.rescuetime.com/apidoc#daily-summary-feed-reference)


## Daily Summary Feed API
The base URL to reach this Daily Summary Feed API is:

For connections with an API key: ` https://www.rescuetime.com/anapi/daily_summary_feed  `

For Oauth2 connections:  ` https://www.rescuetime.com/api/oauth/daily_summary_feed `
<br>

Required parameters
key - [ Your API key ] OR access_token - [ the access token from the Oauth2 Connection ]

## Example GET request

` curl -i -X GET https://www.rescuetime.com/api/oauth/daily_summary_feed?access_token=246cXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX6k2e `
