For all the JIRA calls Postman was used and Basic Auth was used in the header of the call.

## Get a list of all the JIRA issues for a specific JIRA project

HTTP Method | URL
------------ | -------------
**GET** | https://**< jira.local >**/rest/api/2/search?jql=project%20%3D%20< project key >

For each issue to get changelog use the following from the returned JSON.

`{ issues[].self }`