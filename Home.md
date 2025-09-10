# Tanzu Toolkit for Visual Studio

_Tanzu Toolkit for Visual Studio_ is an extension for Visual Studio that allows users of Tanzu Platform to manage their apps from within the IDE.

Users of this extension are able to:
* **Deploy apps** by right-clicking on a project in the Visual Studio Solution Explorer & selecting "Push to Tanzu Platform".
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

To install this extension, you will need Visual Studio 2022. This extension can be downloaded within the IDE by searching "Tanzu" in the "Extension Manager" window

<img alt="Install Tanzu Toolkit for Visual Studio with the Extension Manager" src="https://github.com/user-attachments/assets/c9c60851-c4eb-4341-826e-3162f098ecb4" />

This extension can also be installed outside of the IDE by first downloading the appropriate `.vsix` file, then double-clicking it to prompt an installation into your instance of Visual Studio.

The `Tanzu.Toolkit.VisualStudio.vsix` extension file is included in each [release](https://github.com/vmware-tanzu/tanzu-toolkit-for-visual-studio/releases) in this repository.

Alternatively, latest builds can be found on vsixgallery.com, though these may contain features still under development:
  - [VS 2022](https://www.vsixgallery.com/extension/TanzuToolkitForVisualStudio2022.ff7b6f3e-0410-4ff9-a40a-a719ee9da901)

## Uninstall

To uninstall this extension from Visual Studio, visit the "Extension Manager" found under the `Extensions` menu.

<img alt="Uninstall Tanzu Toolkit for Visual Studio with the Extension Manager" src="https://github.com/user-attachments/assets/1410ffad-ca1c-40b5-a1d7-dc31e304af26" />



## API Version Support
- As of September 2025, this extension includes version 8 of the CF CLI.

[View the versioning and support policy for the cf cli](https://github.com/cloudfoundry/cli/wiki/Versioning-and-Support-Policy)