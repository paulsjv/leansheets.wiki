For all the JIRA calls Postman was used and Basic Auth was used in the header of the call.

[JIRA 6.4 REST API Documentation](https://docs.atlassian.com/software/jira/docs/api/REST/6.4.13/)

## Get a list of all the JIRA issues for a specific JIRA project

:warning: JIRA api only supports returning a maxResults parameter as described in their api documentation.  In order for the api to return more (or less) would require a change to the JIRA settings by an admin. Default maxResults is 50.  Parameter in the URL maxResults returned is defaulted to 1000 issues returned.

HTTP Method | URL
------------ | -------------
**GET** | https://**< jira.local >**/rest/api/2/search?jql=project%20%3D%20< project key >

For each issue to get changelog use the following from the returned JSON.

`{ issues[].self }`