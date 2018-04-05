For all the JIRA calls Postman was used and Basic Auth was used in the header of the call.

## Get a list of all the JIRA issues for a specific JIRA project

![Warning](https://camo.githubusercontent.com/1473ed5a16261e9d28ea0f8cf6e81e506da8623e/68747470733a2f2f6173736574732d63646e2e6769746875622e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323661302e706e67) JIRA api only supports returning a maxResults parameter as described in their api documentation.  In order for the api to return more (or less) would require a change to the JIRA settings by an admin.

HTTP Method | URL
------------ | -------------
**GET** | https://**< jira.local >**/rest/api/2/search?jql=project%20%3D%20< project key >

For each issue to get changelog use the following from the returned JSON.

`{ issues[].self }`