# Connecting to JIRA RESTful API

[Jira Basic Authentication](https://developer.atlassian.com/server/jira/platform/basic-authentication/)

Jira's Basic Authentication involves sending Base64 encoded string of form `username:password`

We need to create a http-header named `Authorization` of following form

`"Authorzation: Basic [BASE-64-encoded-value-of- username:password]"`


# Calling JIRA RESTful API and returning JIRA Project Workflow


[Jira 6.4 REST API Docs](https://docs.atlassian.com/software/jira/docs/api/REST/6.4/)

Following are examples of some APIs which work without Authentication

HTTP Method | URL
------------ | -------------
**GET** | `https://jira.carezen.local/rest/api/2/dashboard`
**GET** | `https://jira.carezen.local/rest/api/latest/issue/CAREUS-1234?expand=names,renderedFields`
**GET** | `https://jira.carezen.local/rest/menu/latest/appswitcher`