## What is it?
Tanzu-toolkit-for-visual-studio provides a convenient dialog for pushing your apps to Tanzu Application Service. 

## Where can I find it?
This window can be accessed by right-clicking on a project in the Visual Studio Solution Explorer & selecting "Push To Tanzu Application Service".

## How do I use it?
The most straightforward way to configure your app deployment is to provide the deployment dialog with an [App Manifest](https://docs.pivotal.io/application-service/2-12/devguide/deploy-apps/manifest-attributes.html). 

Any app manifest (named "manifest.yaml" or "manifest.yml") that exists in the root directory of the project being pushed will be used preferentially. You can specify a particular app manifest by clicking on the file icon 

## What's happening behind the scene?