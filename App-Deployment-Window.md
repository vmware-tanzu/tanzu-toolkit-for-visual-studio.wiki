## What is it?
Tanzu-toolkit-for-visual-studio provides a convenient dialog for pushing your apps to Tanzu Application Service ("TAS"). 

## Where can I find it?
This window can be accessed by right-clicking on a project in the Visual Studio Solution Explorer & selecting "Push To Tanzu Application Service".

## How do I use it?
The most straightforward way to configure your app deployment is to provide the deployment dialog with an [App Manifest](https://docs.pivotal.io/application-service/2-12/devguide/deploy-apps/manifest-attributes.html). 

Any app manifest (named "manifest.yaml" or "manifest.yml") that exists in the root directory of the project being pushed will be used preferentially. You can specify a particular app manifest file to use by clicking on the folder icon in the "App Manifest" selection field. 

The values provided in any valid app manifest will be used when pushing the app to TAS.

While providing an app manifest is not a requirement, 3 values must be filled out at a bare minimum before an app can be pushed:
1. App name
2. Target organization in TAS
3. Target space in TAS

## What's happening behind the scene?