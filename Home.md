<img src="https://dtb5pzswcit1e.cloudfront.net/assets/images/product_logos/icon_elastic-runtime_1586547456.png" alt="VMware Tanzu logo" height="100" align="left"/>

# Tanzu Toolkit for Visual Studio

<br/>

#### Table of Contents

- [Introduction](#introduction)
- [Disclaimer](#disclaimer)
- [Install](#install)
- [Api Version Support](#api-version-support)

## Introduction

_Tanzu Toolkit for Visual Studio_ is an extension for Visual Studio 2019 that allows users of Tanzu Application Service ("TAS") to manage apps directly from within the IDE.

Users of this extension are able to:
* **Deploy apps** to Tanzu Application Service by right-clicking on a project in the Visual Studio Solution Explorer & selecting "Deploy".
* **View apps** running in any organizations and spaces the TAS user has access to.
* **Stop, start, and delete apps** from the "Tanzu Application Service Explorer" tool window.
* **Access recent app logs** by right-clicking on any app in the "Tanzu Application Service Explorer" tool window.

_Tanzu Toolkit for Visual Studio_ uses the [Cloud Foundry CLI](https://github.com/cloudfoundry/cli) to administer apps within Tanzu Application Service. The CF CLI comes bundled with this extension but will maintain a separate configuration environment so as not to interfere with any existing installations of the CF CLI that may exist. CF-CLI-based actions are not officially supported for especially outdated versions of TAS; for more information, see [this note on api version support](#api-version-support).

## Disclaimer
- _Tanzu Toolkit for Visual Studio_ is still under development; more features incoming!
- Our team uses [this board in ZenHub](https://app.zenhub.com/workspaces/net-dev-x---visual-studio-extensions-604161e65a9f390012665e4d/board?repos=327998348) to track progress.
- All versions of this extension are pre-releases and are not yet publicly supported.
- _Tanzu Toolkit for Visual Studio_ doesn't currently support SSL validation when connecting to Tanzu Application Service; any logins performed through this extension are done without SSL validation.

## Install
- To install this extension, you will need Visual Studio version 16.0 or higher.
- You can find a pre-release under the `v0.0.2` tag in the ["Releases" section of this repository](https://github.com/vmware-tanzu/tanzu-toolkit-for-visual-studio/releases).
- Download the `Tanzu.Toolkit.VisualStudio.vsix` file & double-click to prompt an installation into your Visual Studio instance.
- To uninstall this extension from Visual Studio, visit the Visual Studio Extension Manager found under the `Extensions` menu.

## API Version Support
- _Tanzu Toolkit for Visual Studio_ currently supports both v.2 (≥ 2.128.0) and v.3 (≥ 3.63.0) of the Cloud Controller API. 
- To maximize the range of supported CC API versions, 2 copies of the CF CLI are bundled with this extension: CF CLI v6 & CF CLI v7:
  - If Tanzu Application Service is running CC API version 2 ... 
    - ... above 2.150.0, this extension uses CF CLI v7.
    - ... between 2.128.0 - 2.150.0, this VS extension uses CF CLI v6.
  - If Tanzu Application Service is running CC API version 3 ... 
    - ... above 3.85.0, this extension uses CF CLI v7.
    - ... between 3.63.0 - 3.85.0, this VS extension uses CF CLI v6.