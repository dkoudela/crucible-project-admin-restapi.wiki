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

The following chapters describe the JSON content for specific Version Control Systems (VCS) and Extra repository options

### CVS
**Mandatory fields:** 
* "name"
* "directory"
```
{
  "cvs" : { "directory" : "c:\\", "charset" : { "charsetName" : "ISO-8859-1" } },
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
  "cvs" : { "directory" : "c:\\", "charset" : { "charsetName" : "ISO-8859-1" } },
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

## Git with Key pair authentication
**Mandatory fields:** 
* "name"
* "location"

```
{
  "git" : { "location" : "git@git.example.com:plugins/crucible-plugin.git",
            "auth" : { 
              "publicKey" : "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDFMbxbTmyNGz5TDcT9S/CB2+tTOWh/wqp2NMv35Y0Z5et8M0mNtg+jXbKlJngNnhghgx4K0Y3X7MutTkWkDsmyRnxcWKVvX3nPYttY2aj+vUN0tAI3tQ3/keXLN2FeNZW87LWTbJ0RoLIEiXpzkv9uBpBYvLi1G/f0fGiuLPr4XLLCsBRvOmDfqfj1SaMnIFWJvHOWdgK2x/RUX4jakLxwakLPMZvQ1TovZMPKoq/7ybbzAW2uaOzw2uIf+jee5yDUQfD36cklXuBbEnjDhtNMU4c2pVEXYrpq4ncQbfz+7iaKqA5C03eVfVG0FEN+vTcYOxwhge7dclutRAG69MCPGul5Wz2bCeHcW2rwUGgIyPUC/bF6S3Po5Y9NARrXSiUapgU4utMrxdvcR/BHM5iyQtyICoZl6422IR6QQZt4E7zHdO2I9xwCSYJKCX6ccvfeArFuOaxucD1FCGwh5EYsR2jHMkedNIF7uO42VXQH6x8ACrs8A0EgSftdjIwdFUpJvEIrLP8ACKEkqp5G//XDBwiG5Cnw9W6t1LUx2iV5kotKx0pgaX/wvhdBeHb4v1SickgaPeT/MHYNLWQjCuA8rBMLCMVCO5YtQaOlNB4hD5V4P4/GLvQU1u4zUn4bBihqcqh4EL8aLbsxHAPPZKNUbUm0ryFhN5PC0WaIQ3jaTQ== corp-git on FishEye", 
              "privateKey" : "-----BEGIN RSA PRIVATE KEY-----\\r\\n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\\r\\n-----END RSA PRIVATE KEY-----" }
  },
  "name" : "corp-git",
  "description" : "corp-git description",
  "storeDiff" : false,
  "enabled" : false,
  "started" : false
}
```

## Mercurial
**Mandatory fields:** 
* "name"
* "location"

```
{
  "hg" : { "location" : "c:\\hg-repo\\crucible-plugin-hg", 
           "path" : "src", "blockSize" : 1024, 
           "commandTimeout" : "30 minute"
         },
  "name" : "corp-hg",
  "description" : "corp-hg description",
  "storeDiff" : false,
  "enabled" : false,
  "started" : false
}
```

## Mercurial with password authentication
**Mandatory fields:** 
* "name"
* "location"

```
{
  "hg" : { "location" : "c:\\hg-repo\\crucible-plugin-hg", 
           "path" : "src", "blockSize" : 1024, 
           "commandTimeout" : "30 minute", 
           "auth" : { "password" : "myPassword" }
         },
  "name" : "corp-hg",
  "description" : "corp-hg description",
  "storeDiff" : false,
  "enabled" : false,
  "started" : false
}
```

## Mercurial with Key pair authentication
**Mandatory fields:** 
* "name"
* "location"

```
{
  "hg" : { "location" : "c:\\hg-repo\\crucible-plugin-hg", 
           "path" : "src", "blockSize" : 1024, 
           "commandTimeout" : "30 minute", 
            "auth" : { 
              "publicKey" : "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDFMbxbTmyNGz5TDcT9S/CB2+tTOWh/wqp2NMv35Y0Z5et8M0mNtg+jXbKlJngNnhghgx4K0Y3X7MutTkWkDsmyRnxcWKVvX3nPYttY2aj+vUN0tAI3tQ3/keXLN2FeNZW87LWTbJ0RoLIEiXpzkv9uBpBYvLi1G/f0fGiuLPr4XLLCsBRvOmDfqfj1SaMnIFWJvHOWdgK2x/RUX4jakLxwakLPMZvQ1TovZMPKoq/7ybbzAW2uaOzw2uIf+jee5yDUQfD36cklXuBbEnjDhtNMU4c2pVEXYrpq4ncQbfz+7iaKqA5C03eVfVG0FEN+vTcYOxwhge7dclutRAG69MCPGul5Wz2bCeHcW2rwUGgIyPUC/bF6S3Po5Y9NARrXSiUapgU4utMrxdvcR/BHM5iyQtyICoZl6422IR6QQZt4E7zHdO2I9xwCSYJKCX6ccvfeArFuOaxucD1FCGwh5EYsR2jHMkedNIF7uO42VXQH6x8ACrs8A0EgSftdjIwdFUpJvEIrLP8ACKEkqp5G//XDBwiG5Cnw9W6t1LUx2iV5kotKx0pgaX/wvhdBeHb4v1SickgaPeT/MHYNLWQjCuA8rBMLCMVCO5YtQaOlNB4hD5V4P4/GLvQU1u4zUn4bBihqcqh4EL8aLbsxHAPPZKNUbUm0ryFhN5PC0WaIQ3jaTQ== corp-git on FishEye", 
              "privateKey" : "-----BEGIN RSA PRIVATE KEY-----\\r\\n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\\r\\n-----END RSA PRIVATE KEY-----" 
            }
         },
  "name" : "corp-hg",
  "description" : "corp-hg description",
  "storeDiff" : false,
  "enabled" : false,
  "started" : false
}
```

## Perforce
**Mandatory fields:** 
* "name"
* "server"
* "path"

```
{
  "p4" : { "server" : "ssl:p4.example.com", 
           "path" : "//depot/crucible-plugin/", "port" : 1667,
           "username" : "p4user", "password" : "p4password",
           "blockSize" : 1024, "commandTimeout" : "30 minute",
           "caseSensitive" : false, "disableMutli" : true,
           "charset" : { "charsetName" : "ISO-8859-2" }, 
           "commandTimeout" : "30 minute", 
           "connectionsPerSecond" : 20.0,
           "fileLogLimit" : 666,
           "initialImport" : false,
           "skipLabels" : true,
           "startRevision" : 1,
           "unicode" : true
         },
  "name" : "corp-p4",
  "description" : "corp-p4 description",
  "storeDiff" : false,
  "enabled" : false,
  "started" : false
}
```

### Subversion
**Mandatory fields:** 
* "name"
* "url"
```
{
  "svn" : { "url" : "svn.example.com/crucible-plugin/", "path" : "src", 
            "username" : "user", "password" : "pwd", 
            "blockSize" : 1024, "commandTimeout" : "30 minute",
            "connectionsPerSecond" : 20.0, 
            "charset" : { "charsetName" : "ISO-8859-1" }, 
            "accessCode" : "md5:dc0c08df1f3e80b599c90f53d7dd05ec",
            "startRevision" : 1, "initialImport" : "NO_IMPORT", 
            "followBase" : true, "usingInbuiltSymbolicRules" : false,
            "trunks" : [ { "name" : "name1", 
                           "regex" : "regex1", 
                           "logicalPathPrefix" : "logicalPathPrefix1" }, 
                         { "name" : "name2", 
                           "regex" : "regex2", 
                           "logicalPathPrefix" : "logicalPathPrefix2" } ],
            "branches" : [ { "name" : "name1", 
                             "regex" : "regex1", 
                             "logicalPathPrefix" : "logicalPathPrefix1" }, 
                           { "name" : "name2", 
                             "regex" : "regex2", 
                             "logicalPathPrefix" : "logicalPathPrefix2" }],
            "tags" : [ { "name" : "name1", 
                         "regex" : "regex1", 
                         "logicalPathPrefix" : "logicalPathPrefix1" }, 
                       { "name" : "name2", 
                         "regex" : "regex2", 
                         "logicalPathPrefix" : "logicalPathPrefix2" }]
          },
  "name" : "corp-svn",
  "description" : "corp-svn description",
  "storeDiff" : false,
  "enabled" : false,
  "started" : false
}
```

### Extra repository options
This section describes optional repository settings. 

They are demonstrated on a Perforce repository, but they can be used on any other repository.
CVS has some specific settings described in the chapter [[ CVS with Extra Options specific to CVS | https://github.com/dkoudela/crucible-project-admin-restapi/wiki/FishEye-Repository-Creation#cvs-with-extra-options-specific-to-cvs ]] 

"CommitMessageSyntaxRestData" -> "syntaxType" can be:
* "PLAIN"
* "WIKI"

If "requiredGroups" is specified, "usingDefaultsPermissions" must be false. 

**Mandatory fields:** 
* If "allowIncludes" or "allowExcludes" are specified:
 * "path"
 * "caseSensitive"
* If "tarballSettings" is specified:
 * "baseDirectory"
 * "excludeSubdirs"
* If "CommitMessageSyntaxRestData" is specified:
 * "syntaxType"
 * If "syntaxType" is "WIKI":
   * "wikiSyntaxStartDate"
* If "updateOptions" are specified:
 * "pollingInterval"
* If "simpleLinkers" are specified:
 * "description"
 * "href"
 * "regex"
* If "advancedLinkers" are specified:
 * "description"
* If "hiddenDirectories" are specified:
 * "path"
 * "caseSensitive"


```
{
  "p4" : { "server" : "ssl:p4.example.com", 
           "path" : "//depot/crucible-plugin/"
         },
  "name" : "corp-p4",
  "description" : "corp-p4 description",
  "storeDiff" : false,
  "enabled" : false,
  "started" : false,
  "extraOptions" : {
      "usingDefaultsPermissions" : false, "allowAnon" : true, 
      "allowLoggedUsers" : true, "changesetDiscussionsEnabled" : true,
      "watchesEnabled" : true,
      "allowIncludes" : [ { "path" : "test", 
                            "caseSensitive" : false }, 
                          { "path" : "testautomation", 
                            "caseSensitive" : false } ],
      "allowExcludes" : [ { "path" : "var", 
                            "caseSensitive" : false }, 
                          { "path" : "log", 
                            "caseSensitive" : true } ],
      "tarballSettings" : { "enabled" : true, "maxFiles" : 1024, 
                            "excludes" : [ 
                                 { "baseDirectory" : "test", 
                                   "excludeSubdirs" : false }, 
                                 { "baseDirectory" : "testautomation", 
                                   "excludeSubdirs" : true } ] },
      "commitMessageSyntaxSettings" : { 
                         "syntaxType" : "WIKI", 
                         "wikiSyntaxStartDate" : "2015-08-17" },
      "maxIndexableSize" : 5242880.0,
      "updateOptions" : { "disablePolling" : false, 
                          "pollingInterval" : "45s" },
      "simpleLinkers" : [ { "description" : "SLD1", 
                            "href" : "http://example.com", 
                            "regex" : "^example" }, 
                          { "description" : "SLD2", 
                            "href" : "http://foo.com", 
                            "regex" : "^foo" } ],
      "advancedLinkers" : [ { "description" : "ALD1", 
                              "syntaxDef" : "^[0-9]" }, 
                            { "description" : "ALD1", 
                              "syntaxDef" : "^[A-Z]" } ],
      "hiddenDirectories" : [ { "path" : "test", 
                                "caseSensitive" : false }, 
                              { "path" : "testautomation", 
                                "caseSensitive" : false } ],
      "requiredGroups" : [ "team-1", "team-2" ],
      "showCheckoutURL" : true,
      "checkoutURL" : { "Host" : "checkout.example.com", 
                        "Port" : "666", 
                        "Path" : "/opt" }
  }
}
```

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
    "message": "repository creation failed",
    "cause": "Missing name"
  }
}
```