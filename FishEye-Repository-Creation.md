FishEye Repository Creation REST API (**plugin revision 2.0 and later**) can be accessed by an administrator user account.

Authentication mechanism is managed by the Atlassian REST module - this means that the authentication workflow is the same as for any other Atlassian REST API.

## Http method
POST
## URL
```
http://<host>[:port][/refapp]/rest/project-admin/latest/repository-new

where:
host:   is the hostname or IP address of the Crucible server.
port:   is the TCP port number of the Crucible server (it is usually 80 and can be omitted).
refapp: is the application reference (by default is empty and can be omitted). 
```
## Http Headers
Content-Type: application/json

## Content
The content is in a JSON format.

The following chapters describe the JSON content for specific Version Control Systems (VCS) and optional repository options

### CVS
**Mandatory fields:** 
* "name"
* "directory"
```
{
  "cvs" : { "directory" : "c:\\", "charset" : "ISO-8859-1" },
  "name" : "corp-cvs",
  "description" : "corp-cvs description",
  "storeDiff" : false,
  "enabled" : false,
  "started" : false
}
```
### CVS with Extra Options specific to CVS
CVS Version Control System has some specific update options described in this chapter.

**Mandatory fields:** 
* "name"
* "directory"
* When "updateOptions" -> "cvs" is specified:
 * "fullScanInterval"
 * "historyFile"
 * "stripPrefix"

```
{
  "cvs" : { "directory" : "c:\\", "charset" : "ISO-8859-1" },
  "name" : "corp-cvs",
  "description" : "corp-cvs description",
  "storeDiff" : false,
  "enabled" : false,
  "started" : false,
  "extraOptions" : {
    "updateOptions" : { "disablePolling" : false, "pollingInterval" : "45s", 
                        "cvs" : { "fullScanInterval" : "55min", 
                                  "historyFile" : "./CVSROOT/history", 
                                  "stripPrefix" : "opt" } 
    }
  }
}
```

### Git
**Mandatory fields:** 
* "name"
* "location"

**"renameDetection" field can contain:** 
* "NONE"
* "COPIES"
* "MOVES"
* "DETAILED"

```
{
  "git" : { "location" : "git@git.example.com:plugins/crucible-plugin.git", 
          "path" : "src", "blockSize" : 1024, "commandTimeout" : "30 minute", 
          "renameDetection" : "COPIES" },
  "name" : "corp-git",
  "description" : "corp-git description",
  "storeDiff" : false,
  "enabled" : false,
  "started" : false
}
```

### Git with password authentication
**Mandatory fields:** 
* "name"
* "location"

```
{
  "git" : { "location" : "git@git.example.com:plugins/crucible-plugin.git", 
          "auth" : { "password" : "topSecret" }
  },
  "name" : "corp-git",
  "description" : "corp-git description",
  "storeDiff" : false,
  "enabled" : false,
  "started" : false
}
```
