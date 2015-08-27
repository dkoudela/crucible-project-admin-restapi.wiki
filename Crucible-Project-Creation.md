Crucible Project Creation REST API can be accessed by an administrator user account.

Authentication mechanism is managed by the Atlassian REST module - this means that the authentication workflow is the same as for any other Atlassian REST API.

## Http method
GET or POST
## URL
```
http://<host>[:port][/refapp]/rest/project-admin/latest/project-new

where:
host:   is the hostname or IP address of the Crucible server.
port:   is the TCP port number of the Crucible server (it is usually 80 and can be omitted).
refapp: is the application reference (by default is empty and can be omitted). 
```

## Parameters
name={projectName}&key={projectKey}&defaultRepositoryName={defaultRepoName}&storeRevisions={true/false}&permissionSchemeName={permissionScheme}&moderatorEnabled={true/false}&defaultModerator={defaultModerator}&defaultDuration={defaultDuration}&defaultObjectives={defaultObjective}

## Response
### Http
200 OK

### Content (Success)
```
{
  "response": {
    "code": "200",
    "message": "operation succeeded",
    "cause": ""
  }
}
```

### Content (Failure)
```
{
  "response": {
    "code": "400",
    "message": "project creation failed",
    "cause": "Project key must not be null."
  }
}
```
## Example
http://crucible.mycompany.com/rest/project-admin/latest/project-new?name=MyNewProject&key=MNP&defaultRepositoryName=checkstyle&storeRevisions=true&permissionSchemeName=agile&moderatorEnabled=true&defaultModerator=admin&defaultDuration=145&defaultObjectives=MyObjective

## REST Client Example
[[images/project-create-screen01.png]]