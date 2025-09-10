# Tanzu Toolkit for Visual Studio

<br/>

_Tanzu Toolkit for Visual Studio_ is an extension for Visual Studio that allows users of Tanzu Platform to manage their apps directly from within the IDE.

Users of this extension are able to:
* **Deploy apps** by right-clicking on a project in the Visual Studio Solution Explorer & selecting "Push To Tanzu Platform".
* **View apps** running in any organizations and spaces the user has access to.
* **Stop, start, and delete apps** from the "Tanzu Platform Explorer" tool window.
* **Stream app logs** by right-clicking on any app in the "Tanzu Platform Explorer" tool window.

## How Does It Work?

_Tanzu Toolkit for Visual Studio_ uses the [Cloud Foundry CLI](https://github.com/cloudfoundry/cli) to administer apps within Tanzu Platform. The CF CLI comes bundled with this extension but will maintain a separate configuration environment so as not to interfere with any existing installations of the CF CLI that may exist. CF CLI operations may not work for especially outdated versions of the platform; for more information, see [this note on Cloud Controller API version support](#api-version-support).

### More Info:
* [[Tanzu Platform Explorer]]
* [[App Deployment Window]]
* [[Remote Debugging Apps]]
* [[Tanzu Output Windows]]

## Install
To install this extension, you will need Visual Studio version 2022. This extension can be downloaded within the IDE by searching "Tanzu" in the "Manage Extensions" window

![Extension manager showing Tanzu Toolkit for Visual Studio 2022](https://user-images.githubusercontent.com/22666145/169391289-f8ebe6ef-8209-47ae-86e2-5ef293b19cf2.png)

This extension can also be installed outside of the IDE by first downloading the appropriate `.vsix` file, then double-clicking it to prompt an installation into your instance of Visual Studio.

The `Tanzu.Toolkit.VisualStudio.vsix` extension file is included in each [release](https://github.com/vmware-tanzu/tanzu-toolkit-for-visual-studio/releases) in this repository.

Alternatively, latest builds can be found on vsixgallery.com, though these may contain features still under development:
  - [VS 2022](https://www.vsixgallery.com/extension/TanzuToolkitForVisualStudio2022.ff7b6f3e-0410-4ff9-a40a-a719ee9da901)

## Uninstall
To uninstall this extension from Visual Studio, visit the "Extension Manager" found under the `Extensions` menu.

![image](https://user-images.githubusercontent.com/22666145/168169965-14855a9f-2f8c-458e-ad24-d50f1d8f1b24.png)
![image](https://user-images.githubusercontent.com/22666145/168169970-969cf089-2028-433c-82d5-55a67afb7fd0.png)


## API Version Support
- As of September 2025, this extension includes version 8 of the CF CLI.

[View the versioning and support policy for the cf cli](https://github.com/cloudfoundry/cli/wiki/Versioning-and-Support-Policy)