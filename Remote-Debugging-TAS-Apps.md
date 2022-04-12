## What is it?
Want to be able to set breakpoints on an app that's running in TAS just like debugging on your local machine? The `Tanzu Toolkit for Visual Studio` extension adds a new button to the context menu for projects in Visual Studio which allows them to be deployed to TAS with remote debug capabilities. 

## Where can I find it?
Right-click on your project in the solution explorer & look for the "Remote Debug on Tanzu Application Service" button. 

![image](https://user-images.githubusercontent.com/22666145/162986057-b4633b51-0c6b-47f8-b097-90b73f3b12d4.png)

## How do I use it?
Clicking the "Remote Debug on Tanzu Application Service" button will attempt to find an app running on TAS which -- by default -- has the same name as the project in the Solution Explorer. If no such app is found (among the list of apps visible to the TAS user who is logged in), a dialog window will prompt 2 options:
1. Push the selected app to TAS, configured for remote debugging
2. Select an existing app in TAS (that may be named differently than the selected project) to start remotely debugging

![image](https://user-images.githubusercontent.com/22666145/162987548-472caf54-6550-4c01-953a-bf86708ecb9c.png)

To push a new version of the selected project for remote debugging, you'll need to specify a target org & space for the new app, as well as the desired stack (OS) to run it on.

## What's going on behind the curtain?
In this context, configuring an app for remote debugging means including these additional components with the final app binaries that get pushed to TAS: 
1. [PDB files](https://docs.microsoft.com/en-us/dotnet/core/diagnostics/symbols) 
    - these are generated as a result of publishing the app in "Debug" mode via `dotnet publish -c Debug`
2. the visual studio remote debug agent ("vsdbg")
    - this is installed in a 2-step process: first, downloading [an installer script from Microsoft](https://aka.ms/getvsdbgps1), then invoking that installer script to acquire the right version of vsdbg for the app/IDE