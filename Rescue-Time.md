# Developer guide for rescue time
Rescue time API guide can be found [here](https://www.rescuetime.com/apidoc)

Rescue time daily-summary-feed API guide can be found [here](https://www.rescuetime.com/apidoc#daily-summary-feed-reference)


## Daily Summary Feed API
Output Format
The Daily Summary Feed API returns an array of JSON objects representing rollup information for each day logged by the user in the **previous two weeks**. It does not include the current day, and new summaries for the previous day are available at 12:01 am in the user’s local time zone.

The base URL to reach this Daily Summary Feed API is:

For connections with an API key: ` https://www.rescuetime.com/anapi/daily_summary_feed  `

For Oauth2 connections:  ` https://www.rescuetime.com/api/oauth/daily_summary_feed `
<br>

Required parameters
key - ` [ Your API key ] ` OR access_token -  `[ the access token from the Oauth2 Connection ]`

## Example GET request

` curl -i -X GET https://www.rescuetime.com/api/oauth/daily_summary_feed?access_token=246cXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX6k2e `
