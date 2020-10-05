# Introduction

PowerShell Module for the [Blackbaud SKY API](https://developer.blackbaud.com/skyapi/). 

# API Endpoints

At present, this module is focused on retrieving information from the Blackbaud SKY API [School API](https://developer.blackbaud.com/skyapi/apis/school). However, this module has been built so that other SKY API endpoints can easily be added in.

Future releases will add support for data creation, updates, and deletions.

## Currently Supported SKY API Endpoints

See the sidebar for a list of supported Blackbaud SKY API endpoints.

# Getting Started

## Create a Blackbaud Application

Creating a Blackbaud application produces a unique set of credentials that is used during your authorization process. You should create a separate application for each PowerShell application or script you write that uses the SKYAPI PowerShell module. You can also create an app specifically for use in your personal command-line shell.

1. Sign up for a Blackbaud developer account at [https://developer.blackbaud.com/signup/](https://developer.blackbaud.com/signup/).
    - We **highly** recommend that you create a Blackbaud account specifically for Blackbaud SKY API development and not use an account tied to a specific person. Ex. skyapi.developer@myorganization.edu.
1. Find and _securely_ document your [subscription key](https://developer.blackbaud.com/skyapi/support/faq#subscription-keys) by going to [https://developer.blackbaud.com/subscriptions/](https://developer.blackbaud.com/subscriptions/). Just use the primary subscription key unless you plan to implement a key rotation schedule.
1. Create a new application for your project by going to [https://developer.blackbaud.com/apps/](https://developer.blackbaud.com/apps/).
    1. Application name: Name for your application (or script).
    1. Application details: Description of the application.
    1. Organization name: The name of your organization
    1. Application logo: Optional logo when you or others authenticate the application.
    1. Application website URL: Your organization's website or another URL specific to your application.
1. From the new application, document your application ID (OAuth client_id). This is the unique identifier for the application and connects the application to your or customer environments. The value is _not_ sensitive.
1. From the new application, document your application secret (OAuth client_secret). This is a sensitive value that is used when requesting an access token to call SKY API during the authorization process. Just like subscription keys, the application secret should be kept secure and treated like a password.
1. From the new application, add the following redirect URI: http://localhost:5000/auth/callback

## Installing the SKYAPI PowerShell Module

## Create a Blackbaud Developer Account

## Create a Blackbaud Project App

## Configure SKYAPI PowerShell Module