This document describes to how to replicate the development environment for this project and how to contribute updates to the project. 

## Setting up the Development Environment
### SDKs and Tools
* Install *.NET SDK* Version 10 from the official page [.NET SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or through packages in your Linux distribution. 
* Install *Git* from the official page [GIT](https://git-scm.com/) or through packages in your Linux distribution.

### Clone the repository in your local directory
* Run the following command to clone the repo: 
    * `git clone https://github.com/erobinson-mlis/gift-tracker`

### Testing
* `cd` into the solution folder
    * `cd GiftTrackerProject`
* Run the `test` command
    * `dotnet test`
    * If you can see the tests passing you have successfully installed the development environment.

### Running
* From the main project directory: 
   * `cd` into the the solution directory: `cd GiftTrackerProject`
   * `cd` into the project directory: `cd GiftTracker`
   * enter `dotnet run` to run the solution

### Development
The repository is protected so that you cannot directly commit to the main branch. Please follow the steps below to contribute to the project. 
* Create a branch 
* Make your changes to the files on this branch
* Test locally and be sure all tests pass
* Commit/push to your branch
* Create a pull request to request merging of your update into the project

### Making a release
* From inside the solution directory
    * `dotnet publish` to publish a new release
    * Copy/paste `stops.txt` file to the publish folder noted in the output of the `publish` command
    * `zip -r GiftTrackerProject.zip *` to create the zip file of the executables
* Create a new release in GitHub with the appropriate version number and notes. 










