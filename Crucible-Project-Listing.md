Crucible Project Listing REST API can be accessed by an administrator user account.

Authentication mechanism is managed by the Atlassian REST module - this means that the authentication workflow is the same as for any other Atlassian REST API.

## Http method
GET or POST
## URL
```
http://<host>[:port][/refapp]/rest/project-admin/latest/project-list

where:
host:   is the hostname or IP address of the Crucible server.
port:   is the TCP port number of the Crucible server (it is usually 80 and can be omitted).
refapp: is the application reference (by default is empty and can be omitted). 
```

## Parameters
There are no mandatory parameters to be provided.
There is one optional parameter; if it is specified a detail per project specific project listing is provided:

key={projectKey}

## Response
### Http
200 OK

### Content
Listing all projects:
```
{
  "response": {
    "code": "200",
    "message": "operation succeeded",
    "cause": ""
  },
  "projectList": [
    {
      "name": "Default Project",
      "key": "CR",
      "storeRevisions": true,
      "permissionSchemeId": 2,
      "moderatorEnabled": true,
      "defaultDuration": 5,
      "numberOfReviews": 1
    }
  ]
}
```
Per project specific listing:
```
{
  "response": {
    "code": "200",
    "message": "operation succeeded",
    "cause": ""
  },
  "projectProperties": {
    "name": "Default Project",
    "key": "CR",
    "storeRevisions": true,
    "permissionSchemeId": 2,
    "moderatorEnabled": true,
    "defaultDuration": 5,
    "lastUpdatedReview": "CR-1",
    "lastUpdatedReviewDate": "2009-10-20T06:28:28.992+02:00",
    "numberOfReviews": 1,
    "reviewsInStateDraft": 0,
    "reviewsInStateApproval": 0,
    "reviewsInStateReview": 1,
    "reviewsInStateSummarize": 0,
    "reviewsInStateClosed": 0,
    "reviewsInStateDead": 0,
    "reviewsInStateRejected": 0,
    "reviewsInStateUnknown": 0,
    "reviewsInStateOpenSnippet": 0,
    "reviewsInStateClosedSnippet": 0
  }
}
```

## Example
http://crucible.mycompany.com/rest/project-admin/latest/project-list

## REST Client Example
[[images/project-list-screen04.png]]
[[images/project-list-screen03.png]]