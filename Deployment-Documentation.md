This document is intended for semi-technical persons and describes how to run and maintain the application.

### Download the executable
* Go to the latest release page
    * https://github.com/erobinson-mlis/gift-tracker/releases
* Scroll down to the Assets for this release and download the executable named `GiftTrackerProject_v2.0.0.zip`.
* Unzip this file in your local directory using your system's zip tool.

### Running the application
* Install the `dotnet10` runtime available at [.NET Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
    * On Linux, `sudo apt-get install dotnet10`
    * On Windows, download the appropriate .NET Runtime installer (version 10 or above) for your system. 
        * Multiple installations options are available from https://dotnet.microsoft.com/en-us/download/dotnet/10.0.
        * The full SDK download is also acceptable as it includes the .NET Runtime.
        * Run the downloaded installer executable to install dotnet10.
    * **Be sure that you are using dotnet10. The application will not function on older versions of dotnet.** 
* `cd` into the GiftTracker directory you have unzipped.
* Run the following command in the terminal:
    * `dotnet GiftTracker.dll`

