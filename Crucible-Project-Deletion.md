Crucible Project Deletion REST API can be accessed by an administrator user account.

Authentication mechanism is managed by the Atlassian REST module - this means that the authentication workflow is the same as for any other Atlassian REST API.

The Project name and Project key must be matched to exactly one existing project.


## Http method
GET or POST
## URL
```
http://<host>[:port][/refapp]/rest/project-admin/latest/project-delete

where:
host:   is the hostname or IP address of the Crucible server.
port:   is the TCP port number of the Crucible server (it is usually 80 and can be omitted).
refapp: is the application reference (by default is empty and can be omitted). 
```

## Parameters
key={projectKey}&deleteReviews={true/false}

## Response
It is the same as described in the chapter [[ Crucible Project Creation - Response | Crucible-Project-Creation#response ]]

## Example
http://crucible.mycompany.com/rest/project-admin/latest/project-delete?key=MNP&deleteReviews=false

## REST Client Example
[[images/project-delete-screen03.png]]