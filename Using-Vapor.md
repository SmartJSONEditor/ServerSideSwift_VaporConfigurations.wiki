# Creating vapor app

`vapor new --help`

## To checkout your GitHub repository

**Terminal**

`cd {your directory}`

`vapor new {vapor app name} --template={GitHub username}/{repositoryName}.git`

`vapor new hellovapor --template=SmartJSONEditor/hellovapor.git`

## Preparing to build

**Terminal**

Go to vapor app main folder

`cd {newly created folder}`

Update dependencies, and create new Xcode project. Xcode project is completely discardable, and you will need to regenerate it every time you call update.

`vapor update`

Open Xcode Generated Project

Select **Run** target and build your app

Your app will be running at http://localhost:8080/