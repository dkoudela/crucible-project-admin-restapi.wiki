FishEye Repository Listing REST API (**plugin revision 2.1 and later**) can be accessed by an administrator user account.

Authentication mechanism is managed by the Atlassian REST module - this means that the authentication workflow is the same as for any other Atlassian REST API.

## Http method
POST
## URL
```
http://<host>[:port][/refapp]/rest/project-admin/latest/repository-list

where:
host:   is the hostname or IP address of the Crucible server.
port:   is the TCP port number of the Crucible server (it is usually 80 and can be omitted).
refapp: is the application reference (by default is empty and can be omitted). 
```
## Http Headers
Content-Type: application/json

## Content
The content is in a JSON format.

**Optional fields:**
* "name"

```
{
  "name" : "corp-p4"
}
```

If the "name" field is specified, it lists all repository parameters.

If the "name" field is not specified, it lists all names of the repositories.
The content must look like:
 
```
{
}
```

## Response
It is the same as described in the chapter [[ FishEye Repository Creation - Response | FishEye-Repository-Creation#response ]]

## Example
Listing all names of the repositories:
```
{
  "response": {
    "code": "200",
    "message": "operation succeeded",
    "cause": ""
  },
  "repositoryNames": ["django-piston", "checkstyle", "csvparser"]
}
```

Listing all repository parameters:
```
{
  "response": {
    "code": "200",
    "message": "operation succeeded",
    "cause": ""
  },
  "repositoryRestData": {
    "name": "checkstyle",
    "description": "checkstyle SVN repository",
    "storeDiff": true,
    "enabled": true,
    "started": true,
    "extraOptions": {
      "usingDefaultsPermissions": true,
      "allowAnon": false,
      "allowLoggedUsers": false,
      "allowIncludes": [],
      "allowExcludes": [],
      "updateOptions": {
        "pollingInterval": "15s"
      },
      "simpleLinkers": [],
      "advancedLinkers": [],
      "hiddenDirectories": [],
      "requiredGroups": [],
      "checkoutURL": {
        "URL": "file://e:\\atlas-repo\\crucible-project-admin-restapi\\target\\fecru\\home/amps-repos/checkstyle-svn"
      }
    },
    "svn": {
      "url": "file://E:\\atlas-repo\\crucible-project-admin-restapi\\target\\fecru\\home/amps-repos/checkstyle-svn",
      "path": "/",
      "usingInbuiltSymbolicRules": false,
      "trunks": [{
        "regex": "trunk(/|$)",
        "name": "trunk",
        "logicalPathPrefix": ""
      }],
      "branches": [{
        "regex": "branches/([^/]+)",
        "name": "${1}",
        "logicalPathPrefix": ""
      }],
      "tags": [{
        "regex": "tags/([^/]+)",
        "name": "${1}",
        "logicalPathPrefix": ""
      }]
    }
  }
}
```