Crucible Project Creation REST API can be accessed by an administrator user account.

Authentication mechanism is managed by the Atlassian REST module - this means that the authentication workflow is the same as for any other Atlassian REST API.

## Http method
GET or POST
## URL
http://<host>[:port][/refapp]/rest/project-admin/latest/project-new
## Parameters
name={projectName}&key={projectKey}&defaultRepositoryName={defaultRepoName}&storeRevisions={true/false}&permissionSchemeName={permissionScheme}&moderatorEnabled={true/false}&defaultModerator={defaultModerator}&defaultDuration={defaultDuration}&defaultObjectives={defaultObjective}

## Example
http://crucible.mycompany.com/rest/project-admin/latest/project-new?name=MyNewProject&key=MNP&defaultRepositoryName=checkstyle&storeRevisions=true&permissionSchemeName=agile&moderatorEnabled=true&defaultModerator=admin&defaultDuration=145&defaultObjectives=MyObjective

