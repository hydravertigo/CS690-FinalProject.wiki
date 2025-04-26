This document is about how to replicate the development environment for this project.

### SDKs & Tools
* Install .NET SDK Version 8 from the official page [.NET SDK](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) or through packages in our Linux distro
* Install Git from the official page Git [GIT](https://git-scm.com) or through packages in your Linux distro 

### Clone the repository in to your local system
* Run the following command to clone this program to your local system
  * `git clone https://github.com/hydravertigo/CS690-FinalProject.git`

### Testing
* CD into the solution folder
  * `cd CS690-FinalProject/FinalProject`
* Run the test command
  * `dotnet test`
If you see the tests passing, you have successfully configured the development environment

### Running
* Go inside the project directory
  * `cd CS690-FinalProject` CD into solution
  * `cd FinalProject` CD into project
  * `dotnet run`

### Development
The repository branch is protected so you cannot directly commit to the main branch.  Please follow these steps to contribute to the project:
* Create a branch
* Do your changes
* Test locally and make sure tests pass
* Commit/push your branch
* Create a pull request

### Making a release
* Inside the solution directory
  * `dotnet publish`
  * `zip -r FinalProject.zip` to create the zip file of the executables
* Create a new release in Github with the appropriate version number and notes

### Libraries

This application utilizes the following .net library packages:

* [Microsoft.Data.Sqlite](https://learn.microsoft.com/en-us/dotnet/standard/data/sqlite/?tabs=net-cli)
* [Spectre.Console](https://spectreconsole.net/)
* [Spectre.Console.Cli](https://spectreconsole.net/)

These are included within this repo and should not need to be installed.

However, if you run into issues trying to build or run this application, 
due to a missing package you can use the following command to install 
a package:

```
dotnet add package <PACKAGE_NAME>
```

See [Install or Update a Package](https://learn.microsoft.com/en-us/nuget/consume-packages/install-use-packages-dotnet-cli#install-or-update-a-package) for more information

