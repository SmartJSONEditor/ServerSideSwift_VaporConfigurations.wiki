# Check out project from GitHub

To checkout and prepare project, use vapor -new command:

**Ubuntu terminal**

`vapor new {project folder} --template={github id}/{project name}.git`

`vapor new vaporaccountsbase --template=SmartJSONEditor/VaporAccountsBase.git`


## Build vapor app

Cd into newly created folder

Build vapor app:

`vapor build`

## update to latest branch change

**Ubuntu Terminal**

Cd into app folder

git pull http://github.com/SmartJSONEditor/VaporAccountsBase.git
git reset --hard