FishEye Repository Update REST API (**plugin revision 2.0 and later**) can be accessed by an administrator user account.

Authentication mechanism is managed by the Atlassian REST module - this means that the authentication workflow is the same as for any other Atlassian REST API.

## Http method
POST
## URL
```
http://<host>[:port][/refapp]/rest/project-admin/latest/repository-update

where:
host:   is the hostname or IP address of the Crucible server.
port:   is the TCP port number of the Crucible server (it is usually 80 and can be omitted).
refapp: is the application reference (by default is empty and can be omitted). 
```
## Http Headers
Content-Type: application/json

## Content
The content is in a JSON format.

The content format is described on the page [[ FishEye Repository Creation ]]. 
Parameters not going to be changed can be omitted.

**Mandatory fields:**
* "name"
* Rest depends on selected VCS and options

## Reference to the related sections:
* [[ CVS | FishEye-Repository-Creation#cvs ]]
* [[ CVS with Extra Options specific to CVS | FishEye-Repository-Creation#cvs-with-extra-options-specific-to-cvs ]]
* [[ Git | FishEye-Repository-Creation#git ]]
* [[ Git with password authentication | FishEye-Repository-Creation#git-with-password-authentication ]]
* [[ Git with Key pair authentication | FishEye-Repository-Creation#git-with-key-pair-authentication ]]
* [[ Mercurial | FishEye-Repository-Creation#mercurial ]]
* [[ Mercurial with password authentication | FishEye-Repository-Creation#mercurial-with-password-authentication ]]
* [[ Mercurial with Key pair authentication | FishEye-Repository-Creation#mercurial-with-key-pair-authentication ]]
* [[ Perforce | FishEye-Repository-Creation#perforce ]]
* [[ Subversion | FishEye-Repository-Creation#subversion ]]
* [[ Extra repository options | FishEye-Repository-Creation#extra-repository-options ]]

## Response
It is the same as described in the chapter [[ FishEye Repository Creation - Response | FishEye-Repository-Creation#response ]]