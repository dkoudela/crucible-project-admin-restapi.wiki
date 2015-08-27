FishEye Repository Deletion REST API (**plugin revision 2.0 and later**) can be accessed by an administrator user account.

Authentication mechanism is managed by the Atlassian REST module - this means that the authentication workflow is the same as for any other Atlassian REST API.

## Http method
POST
## URL
```
http://<host>[:port][/refapp]/rest/project-admin/latest/repository-delete

where:
host:   is the hostname or IP address of the Crucible server.
port:   is the TCP port number of the Crucible server (it is usually 80 and can be omitted).
refapp: is the application reference (by default is empty and can be omitted). 
```
## Http Headers
Content-Type: application/json

## Content
The content is in a JSON format.

**Mandatory fields:**
* "name"

```
{
  "name" : "corp-p4"
}
```

## Response
It is the same as described in the chapter [[ FishEye Repository Creation - Response | FishEye-Repository-Creation#response ]]