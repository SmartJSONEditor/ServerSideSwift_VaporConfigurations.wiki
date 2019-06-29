# Check out project from GitHub

To checkout and prepare project, use vapor -new command:

**Ubuntu terminal**

`vapor new {project folder} --template={github id}/{project name}.git`

`vapor new vaporaccountsbase --template=SmartJSONEditor/VaporAccountsBase.git`


## Build vapor app

Cd into newly created folder

Build vapor app:

`vapor build`

## Update to latest branch change

When actualizing we just want to fetch the latest changes and reset our git to latest remote version on github. No merging involving to just rebuild the executable file.

**Ubuntu Terminal**

Cd into app folder

Pull latest changes from master

`git pull {remote url} {branch name} --allow-unrelated-histories`

`git pull http://github.com/SmartJSONEditor/VaporAccountsBase.git master --allow-unrelated-histories`

Reset to remote head

`git reset FETCH_HEAD --hard`

## Run application 

To run app in development configuration on default port http://localhost:8080 

**Ubuntu terminal**

`vapor run`

## Stop vapor app

**Ubuntu terminal**

**control + c**

