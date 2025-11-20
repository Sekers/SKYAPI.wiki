- [Introduction](#introduction)
- [API Endpoints](#api-endpoints)
  - [Currently Supported SKY API Endpoints](#currently-supported-sky-api-endpoints)
- [Getting Started](#getting-started)
  - [Create Blackbaud Application](#create-blackbaud-application)
  - [Authorize Blackbaud Application](#authorize-blackbaud-application)
    - [School Endpoints](#school-endpoints)
  - [Installing SKYAPI PowerShell Module](#installing-skyapi-powershell-module)
    - [Option 1: Install From PowerShell Gallery](#option-1-install-from-powershell-gallery)
    - [Option 2: Manually Install Module Files](#option-2-manually-install-module-files)
- [Configure SKYAPI PowerShell Module](#configure-skyapi-powershell-module)
  - [Configuration File](#configuration-file)
  - [Tokens File](#tokens-file)
- [Sample Script](#sample-script)
- [Other Notes](#other-notes)
  - [Security](#security)
  - [Cmdlet Parameters](#cmdlet-parameters)
  - [Known SKY API Limitations](#known-sky-api-limitations)
- [Troubleshooting](#troubleshooting)

# Introduction

PowerShell Module for the [Blackbaud SKY API](https://developer.blackbaud.com/skyapi/). 

# API Endpoints

This module started out with a focus on working with the Blackbaud SKY API [Education Management School API](https://developer.blackbaud.com/skyapi/bbem/school) but [SKY API endpoints](https://developer.blackbaud.com/skyapi/products) for [Raiser's Edge NXT](https://developer.blackbaud.com/skyapi/renxt), [Financial Edge NXT](https://developer.blackbaud.com/skyapi/fenxt), [Church Management](https://developer.blackbaud.com/skyapi/bbcm), etc. are being added in. It is designed so that additional endpoints can be added in quickly & easily.

## Currently Supported SKY API Endpoints

See the sidebar for a list of supported Blackbaud SKY API endpoints. Examples are included in the [Sample Usage Scripts folder](https://github.com/Sekers/SKYAPI/tree/master/Sample_Usage_Scripts) as well as in the comment-based help for each function/cmdlet (e.g., Get-Help Connect-SKYAPI).

# Getting Started

## Create Blackbaud Application

Creating a Blackbaud application produces a unique set of credentials that is used during your authorization process. You should create a separate application for each application or script you write that uses the SKYAPI PowerShell module. You can also create an app specifically for use in your personal command-line shell.

1. Sign up for a Blackbaud developer account at [https://developer.blackbaud.com/signup/](https://developer.blackbaud.com/signup/).
    - We **highly** recommend that you create a Blackbaud account specifically for Blackbaud SKY API development and not use an account tied to a specific person. Ex. skyapi.developer@myorganization.edu.
    - SKY API requires at least one admin user to be authenticated with [Blackbaud ID](https://developer.blackbaud.com/skyapi/apis/school/blackbaud-id) to authorize apps for your organization/environment. Your developer account does _not_ need to be an admin, but should also be able to authenticate using Blackbaud ID.
1. Find and _securely_ document your [subscription key](https://developer.blackbaud.com/skyapi/support/faq#subscription-keys) by going to [https://developer.blackbaud.com/subscriptions/](https://developer.blackbaud.com/subscriptions/). Just use the primary subscription key unless you plan to implement a key rotation schedule.
1. Create a new application for your project by going to [https://developer.blackbaud.com/apps/](https://developer.blackbaud.com/apps/).
    - Application name: Name for your application (or script).
    - Application details: Description of the application.
    - Organization name: The name of your organization.
    - Application logo: Optional logo when you or others authenticate the application.
    - Application website URL: Your organization's website or another URL specific to your application.
1. From the new application, document your application ID (OAuth client_id). This is the unique identifier for the application and connects the application to your environment. The value is _not_ sensitive.
1. From the new application, document your application secret (OAuth client_secret). This is a sensitive value that is used when requesting an access token to call SKY API endpoints during the authorization process. Just like subscription keys, the application secret should be kept secure and treated like a password.
1. From the new application, add the following redirect URI: http://localhost:5000/auth/callback

## Authorize Blackbaud Application

Blackbaud environment admins must allow users in their organization to use the created application by [adding it as an available app](https://developer.blackbaud.com/skyapi/apis/school/connect-app).

1. From the [Blackbaud Marketplace](https://app.blackbaud.com/marketplace), log in with a Blackbaud environment admin account.
1. Select the **Manage** menu option and choose to connect an app.
1. Enter the created application ID to connect it to your organization.
1. Verify that it is listed on the "Connected apps" page.

### School Endpoints

If you use the Blackbaud Education Management platform, you will need to give additional permission for your app to access your Blackbaud School organization's data. If this is an internal script or app, the account used can be the same as your developer account to maintain simplicity. Otherwise, a different account can be used. 

1. Make sure the account used to access your organization data is a user in your Education Management platform and that it authenticates using its Blackbaud ID.
1. Follow the instructions at [https://developer.blackbaud.com/skyapi/apis/school/roles-tasks](https://developer.blackbaud.com/skyapi/apis/school/roles-tasks) to give the necessary roles for this user to have access to the School API endpoints and the necessary data (some endpoints require additional role permissions such as Academic Group Manager or Schedule Manager). For example, you may decide to add your account to the following roles:
    - SKY API Data Sync
    - Academic Group Manager
    - Advisory Group Manager
1. Please note that historically some SKY API endpoints required SKY API Basic or SKY API Data Sync roles, but the Blackbaud SKY API Team has been migrating endpoints permissions away from requiring those special roles for accessing through the API and simply relying on the manager type roles you are assigned within the application for permission. While many of the endpoints no longer require either of those roles, some have not been updated yet and still list the roles as being required. Until all endpoint permissions are updated the roles may still be required to access some endpoints.

## Installing SKYAPI PowerShell Module

There are a number of different ways to [install PowerShell modules](https://docs.microsoft.com/en-us/powershell/scripting/developer/module/installing-a-powershell-module). Adjust the directions below depending on your organization's needs and policies.

### Option 1: Install From PowerShell Gallery
The SKYAPI PowerShell Module is [published](https://www.powershellgallery.com/packages/SKYAPI/) on Microsoft's central repository for PowerShell content called the [PowerShell Gallery](https://docs.microsoft.com/en-us/powershell/scripting/gallery/overview). PowerShell comes with the [PowerShellGet module](https://docs.microsoft.com/en-us/powershell/scripting/gallery/overview), which is used to install packages from the PowerShell Gallery.

If you are running PowerShell 6 or higher, you have a usable version of PowerShellGet.
- PowerShell 6.0 shipped with version 1.6.0 of PowerShellGet.
- PowerShell 7.0 shipped with version 2.2.3 of PowerShellGet.

If you are running Windows PowerShell 5.1, you should install a newer version of PowerShellGet. More information from Microsoft is available [here](https://docs.microsoft.com/en-us/powershell/scripting/gallery/installing-psget). For best results, you should always install the latest supported version.

Run one of the following commands from the PowerShell console of the version of PowerShell you will be using the module under:

    <#
        Install the Latest Version in the Default Location
        In PowerShellGet 1.x versions, the default install location is AllUsers ($env:ProgramFiles\PowerShell\Modules), which requires elevation for install.
        In PowerShellGet versions 2.0.0 and above, the default is CurrentUser (PS Desktop: $home\Documents\WindowsPowerShell\Modules or PS Core: $home\Documents\PowerShell\Modules), which does not require elevation for install.
    #>
    Install-Module -Name SKYAPI

    # Specify the Location to Install
    Install-Module -Name SKYAPI -Scope AllUsers
    Install-Module -Name SKYAPI -Scope CurrentUser

    # Specify an Older Version Example
    Install-Module -Name SKYAPI -RequiredVersion 0.3.0

    # Update an Already Installed Module to the Latest Version
    Update-Module -Name SKYAPI

### Option 2: Manually Install Module Files
**Tip:** Run the following command from the version of PowerShell you plan to use to see your specific module install locations:
    
    $env:PSModulePath -split ';'

1. Clone or [download](https://github.com/Sekers/SKYAPI/archive/master.zip) the repo.
1. Since the file was downloaded from the internet, if necessary, unblock the ZIP file using Windows Explorer (right-click on the ZIP file and select Properties) or the [Unblock-File](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/unblock-file) cmdlet.
1. Copy the **SKYAPI** folder to the location you desire. Below are some example locations.
    - PowerShell Desktop (5.1)
        - Current User: [Environment]::GetFolderPath("MyDocuments")\WindowsPowerShell\Modules
        - All Users: $Env:ProgramFiles\WindowsPowerShell\Modules
    - PowerShell Core (6+)
        - Current User: [Environment]::GetFolderPath("MyDocuments")\PowerShell\Modules
        - All Users: $Env:ProgramFiles\PowerShell\Modules
        - All Users (Specific Version Example): $Env:ProgramFiles\PowerShell\7\Modules

# Configure SKYAPI PowerShell Module

## Configuration File

You will need to store a configuration file in a _secure_ location accessible by your application or script. It is a JSON file that looks similar to the following:

    {
        "api_subscription_key":  "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
        "client_id":  "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        "client_secret":  "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
        "redirect_uri":  "http://localhost:5000/auth/callback",
        "authorize_uri":  "https://app.blackbaud.com/oauth/authorize",
        "token_uri":  "https://oauth2.sky.blackbaud.com/token"
    }

1. Import the module, if necessary: `Import-Module SKYAPI`
2. Run the Set-SKYAPIConfig cmdlet (change your path): `Set-SKYAPIConfig -ConfigPath '.\Sample Usage Script\sky_api_config.json'`
    - If the file does not already exist, it will automatically be created.
    - You will be prompted to enter or update these values. You can also pass configuration values as parameters when running the cmdlet.
    - An optional `-Silent` parameter will allow you to silently set or update values without being prompted for manual entry.

## Tokens File

You will also need to authenticate your application using an account that has access to your organization's data. If using the School API, see the [School Endpoints](#school-endpoints) section for further information. Once authenticated, a tokens file will be stored in the _secure_ location of your choosing, accessible by your application or script. Make sure you run the authentication cmdlet as the principal (user account) that the script or application will run under, otherwise the application will not be able to decrypt the tokens file.

1. Import the module, if necessary: `Import-Module SKYAPI`
1. Run the Set-SKYAPIConfigFilePath cmdlet (change your path): `Set-SKYAPIConfigFilePath -Path "$env:USERPROFILE\SKYAPI\sky_api_config.json"`
1. Run the Set-SKYAPITokensFilePath cmdlet (change your path): `Set-SKYAPITokensFilePath -Path "$env:USERPROFILE\SKYAPI\skyapi_key.json"`
1. Run the Connect-SKYAPI cmdlet with the 'ForceReauthentication' parameter: `Connect-SKYAPI -ForceReauthentication`
    - You will be asked to authenticate using the desired Blackbaud account that has access to your organization's data. Your access and refresh tokens will be stored in the file path you peviously specified and updated as necessary. If the file does not already exist, it will automatically be created.
    - This is a one-time step unless the refresh token expires (currently [365 days since the last refresh](https://developer.blackbaud.com/skyapi/docs/authorization#token-expiration)). As long as your application connects to the SKY API at least once within the window, you can access the SKY API data indefinitely or until you disconnect the application.
    - If you need to clear the browser cache, you can do so with the 'ClearBrowserControlCache' parameter: `Connect-SKYAPI -ForceReauthentication -ClearBrowserControlCache` 

# Sample Script
    # Sample Blackbaud SKY API Module Usage Script
    
    # Import the Module.
    Import-Module SKYAPI
    
    <#
        Set the Necessary File Paths.
        Both These *MUST* Be Set Prior to Running Commands.
    #>
    Set-SKYAPIConfigFilePath -Path "$PSScriptRoot\sky_api_config.json" # The location where you placed your Blackbaud SKY API configuration file.
    Set-SKYAPITokensFilePath -Path "$env:USERPROFILE\SKYAPI\skyapi_key.json" # The location where you want the access and refresh tokens to be stored.

    # Connect to the API and authorize if necessary (1st run, etc.).
    Connect-SKYAPI

    # Now you are ready to run the cmdlets.
    Get-SchoolLevel

    # Most endpoints also support the 'ReturnRaw' switch parameter to return the original JSON response from the Blackbaud SKY API.
    Get-SchoolLevel -ReturnRaw

# Other Notes

## Security

* The Config JSON file (e.g., sky_api_config.json): Stored in plain text. This file contains sensitive information, such as your application secret, and should be kept secure and treated like a password.
* The Tokens JSON file (e.g., skyapi_key.json): Stored as a [System.Security.SecureString](https://social.technet.microsoft.com/wiki/contents/articles/4546.working-with-passwords-secure-strings-and-credentials-in-windows-powershell.aspx). This type is like the usual string, but its content is encrypted. It uses reversible encrypting so the password can be decrypted when needed, but _only by the principal that encrypted it_.

## Cmdlet Parameters

The majority of the SKYAPI module's cmdlets adhere to Microsoft's [Strongly Encouraged Development Guidelines](https://docs.microsoft.com/en-us/powershell/scripting/developer/cmdlet/strongly-encouraged-development-guidelines). However, for parameter names that are passed directly to the SKY API endpoints, rather than using Pascal Case we matched the endpoint's parameter naming (typically lowercase with underscores).

## Known SKY API Limitations

The [SKY API](https://developer.blackbaud.com/skyapi/apis) has some shortcomings. Especially for the [School API](https://developer.blackbaud.com/skyapi/apis/school), there are some known limitations.

- Get-SchoolSection* API endpoints only return Academic sections. You can retrieve basic information for Activity or Advisory sections using Get-SchoolActivityBySchoolLevel and Get-SchoolAdvisoryBySchoolLevel or, if you need more detailed information, by using the Get-SchoolList cmdlet. Don't forget to give the SKY API role(s) access to the list you are pulling data from if you use Get-SchoolList.
- Get-SchoolStudentEnrollment only lists the head teacher (no co-teachers) and only their first and last name (no user ID). You will need to pull the information using other Get-SchoolSection* cmdlets.

# Troubleshooting

**Issue:** I am receiving an error message similar to "you do not have access to this route" with an error code of "401".  
**Resolution:** The account you are connecting to the API with does not have the necessary access to retrieve the requested data. For example, when using the School API, you may need to give the Blackbaud account access to the "SKY API Data Sync", "Academic Group Manager", and "Advisory Group Manager" roles. See [School Endpoints](#school-endpoints) for more information. You can connect a different account by running Connect-SKYAPI again with the -ForceReauthentication and optionally the ClearBrowserControlCache switches.

**Issue:** When connecting to the API and the Microsoft Webview is being loaded, you receive an error message similar to "Add-Type : Could not load file or assembly" with an error code of "Exception from HRESULT: 0x80131515".  
**Resolution:** The SKYAPI module was installed manually by being downloaded from the internet. You need to unblock the downloaded ZIP file before copying over the module files to your installation directory. We recommend deleting the module file and following the [module installation instructions above](#installing-skyapi-powershell-module).