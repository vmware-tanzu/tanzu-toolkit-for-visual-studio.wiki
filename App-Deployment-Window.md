## What is it?

Tanzu Toolkit for Visual Studio provides a convenient dialog for pushing your apps to Tanzu Platform. 

## Where can I find it?

This window can be accessed by right-clicking on a project in the Visual Studio Solution Explorer & selecting "Push To Tanzu Platform".

<img width="572" height="512" alt="image" src="https://github.com/user-attachments/assets/87eb5242-1ec7-4cf1-8989-5ee13a45272c" />

## How do I use it?

[![App deployment using a manifest file](https://github.com/vmware-tanzu/tanzu-toolkit-for-visual-studio/blob/main/docs/images/manifest-deployment-demo-preview.png)](https://user-images.githubusercontent.com/22666145/144128093-8d1686c3-eac1-4bf1-baaa-8eb7c262f5d0.mp4)

The most straightforward way to configure your app deployment is to provide the deployment dialog with an [App Manifest](https://docs.cloudfoundry.org/devguide/deploy-apps/manifest.html). 

If an app manifest named "manifest.yaml" or "manifest.yml" exists in the root directory of the selected project, the toolkit will open it by default. You can specify a different app manifest file to use by clicking on the folder icon in the "App Manifest" selection field. 

While providing an app manifest is not a requirement, these three values must be provided before the app can be pushed:

1. App name
2. Target organization
3. Target space

<img width="1002" height="432" alt="image" src="https://github.com/user-attachments/assets/0da38f43-5b1e-4a2a-bced-6feb66be5039" />

### Customizing deployments

If you'd like to make adjustments to specific values before deploying your app, clicking "More Options" will display more fields that allow for customization of:
* Path (which directory to push)
* Buildpacks
* Stack
* Start command
* Services

> [!NOTE]
> While values changed under "More Options" will be used for deployments initiated from this window, they will not be persisted to your manifest file.
> Use the button "Save As Manifest File..." to create or overwrite a manifest file with the updated values.

<img width="1021" height="672" alt="image" src="https://github.com/user-attachments/assets/e01c93f3-a90a-460a-ad07-f34825162520" />

## What's happening behind the scenes?

All values specified in this window are compiled into a _temporary_ manifest file which is passed to the CF CLI as it executes a `cf push` command for your app. This temporary manifest is saved to the installation directory of this VS extension (`c:\users\<user>\appdata\local\microsoft\visualstudio\<vs-instance>\extensions\vmware\tanzu toolkit for visual studio\<vsix-version>` by default) and deleted after the `cf push` command is executed.