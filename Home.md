<img src="https://dtb5pzswcit1e.cloudfront.net/assets/images/product_logos/icon_elastic-runtime_1586547456.png" alt="VMware Tanzu logo" height="100" align="left"/>

# Tanzu Toolkit for Visual Studio

<br/>

_Tanzu Toolkit for Visual Studio_ is an extension for Visual Studio (2022 & 2019) that allows users of Tanzu Application Service ("TAS") to manage apps directly from within the IDE.

Users of this extension are able to:
* **Deploy apps** to Tanzu Application Service by right-clicking on a project in the Visual Studio Solution Explorer & selecting "Push To Tanzu Application Service".
* **View apps** running in any organizations and spaces the TAS user has access to.
* **Stop, start, and delete apps** from the "Tanzu Application Service Explorer" tool window.
* **Stream app logs** by right-clicking on any app in the "Tanzu Application Service Explorer" tool window.

## How Does It Work?

_Tanzu Toolkit for Visual Studio_ uses the [Cloud Foundry CLI](https://github.com/cloudfoundry/cli) to administer apps within Tanzu Application Service. The CF CLI comes bundled with this extension but will maintain a separate configuration environment so as not to interfere with any existing installations of the CF CLI that may exist. CF CLI operations may not work for especially outdated versions of TAS; for more information, see [this note on Cloud Controller API version support](#api-version-support).

### More Info:
* [[Tanzu Application Service Explorer]]
* [[App Deployment Window]]
* [[Remote Debugging TAS Apps]]
* [[Tanzu Output Windows]]

## Install
To install this extension, you will need:
  1. Visual Studio version 2022 or 2019
  2. The `Tanzu.Toolkit.VisualStudio.vsix` extension file, downloadable from any of these sources:
      - The Visual Studio Marketplace:
        - through the IDE by searching "Tanzu" in the "Manage Extensions" window
        - through the website: [VS 2022](https://marketplace.visualstudio.com/items?itemName=TanzuNETExperience.TanzuToolkitForVisualStudio2022), [VS 2019](https://marketplace.visualstudio.com/items?itemName=TanzuNETExperience.TanzuToolkitForVisualStudio2019)
      - vsixgallery.com: [VS 2022](https://www.vsixgallery.com/extension/TanzuToolkitForVisualStudio2022.ff7b6f3e-0410-4ff9-a40a-a719ee9da901), [VS 2019](https://www.vsixgallery.com/extension/TanzuToolkitForVisualStudio2019.ff7b6f3e-0410-4ff9-a40a-a719ee9da901)
      - The ["Releases" section](https://github.com/vmware-tanzu/tanzu-toolkit-for-visual-studio/releases) of this repository
        - look for the `.vsix` file under "Assets" that corresponds to your version of Visual Studio

Once you've downloaded `Tanzu.Toolkit.VisualStudio.vsix`, double-click it to prompt an installation into your instance of Visual Studio.

## Uninstall
To uninstall this extension from Visual Studio, visit the "Extension Manager" found under the `Extensions` menu.

![image](https://user-images.githubusercontent.com/22666145/168169965-14855a9f-2f8c-458e-ad24-d50f1d8f1b24.png)
![image](https://user-images.githubusercontent.com/22666145/168169970-969cf089-2028-433c-82d5-55a67afb7fd0.png)


## API Version Support
- As of April 2022, this extension supports Cloud Controller API version 3.63.0 and greater. 
- To maximize the range of supported CC API versions, 2 versions of the CF CLI are bundled with this extension. CF CLI v7 will be used for api versions above 3.85.0, and CF CLI v6 will be used for api versions between 3.63.0 - 3.85.0.