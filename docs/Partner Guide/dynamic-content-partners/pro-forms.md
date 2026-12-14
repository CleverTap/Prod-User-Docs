---
title: pro-Forms
excerpt: >-
  Understand how to capture form submissions using CleverTap integration with
  pro-Forms.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# Overview

[pro-Forms](https://pro-forms.co.uk/) is a versatile online form builder designed for lead capture, surveys, and customer data collection. With its customizable form templates and sharing options, pro-Forms enables businesses to collect user data across multiple touchpoints. [Zapier](https://zapier.com/) is an automation platform that moves data between apps. A Zap is a single automated workflow in Zapier that starts with a trigger and then runs an action.

By integrating pro-Forms with CleverTap through Zapier, businesses can:

* **Capture Leads Seamlessly**: Automatically sync user data collected from pro-Forms into CleverTap.
* **Update Profiles in Real Time**: Create or update user profiles in response to form submissions.
* **Trigger Automated Campaigns**: Start CleverTap Journeys, such as welcome campaigns, immediately after form submissions.
* **Enrich Profiles for Segmentation**: Add specific form responses (for example, webinar sign-ups or content downloads) to CleverTap profiles to improve targeting.

The integration has two parts:

* **Embed the form in a CleverTap campaign:** Display the pro-Forms form inside a CleverTap In-App, Email, or Web Popup campaign. Users can then submit responses without leaving the app.
* **Sync submissions to CleverTap through Zapier:** Use a Zap to forward every submission to CleverTap in real time. Each submission arrives as a user profile update or as an event.

This document covers the following:

* [Prerequisites for Integration](#prerequisites-for-integration)
* [Set Up pro-Forms for Integration](#set-up-pro-forms-for-integration)
* [Configure pro-Forms in CleverTap](#configure-pro-forms-in-clevertap)
* [Sync pro-Forms Submissions to CleverTap](#sync-pro-forms-submissions-to-clevertap)
* [FAQs](#faqs)
* [Next Steps](#next-steps)

# Prerequisites for Integration

Before setting up the integration, make sure you have the following accounts and access.

* Access to your *pro-Forms* account.
* Access to an active *Zapier* account.
* A CleverTap account with a valid `Account ID` and `Passcode`. Zapier needs both values to connect to your CleverTap account and send data through the CleverTap Application Programming Interface (API). To create a passcode, refer to [Create Account Passcode](https://developer.clevertap.com/docs/authentication#create-account-passcode).
* Permission to create In-App, Email, or Web Popup campaigns in CleverTap.

## Set Up pro-Forms for Integration

The following steps walk you through creating a form in pro-Forms that captures *Name*, *Email*, and *Preferences*. You then copy the code that embeds this form in a CleverTap campaign.

1. Log in to your _pro-Forms dashboard_ and create a form that meets your requirements.
2. When the form is ready, go to the _Publish_ tab and click **Share** as iframe.
3. Copy the code snippet that appears. Use it to embed the form inside a CleverTap campaign.

<Image src="https://files.readme.io/b0ba445433f57f5f342dbe1e042d19c4b38a7638a3d44678de7dc3bd69830a2c-image.png" alt="Create a Form in pro-Forms" align="center" caption="Create Form in pro-Forms" border={true} />

# Configure pro-Forms in CleverTap

A CleverTap campaign displays your pro-Forms form so that users can submit responses without leaving the app. The following steps embed the form in a campaign.

1. In the CleverTap dashboard, create a new [In-App Message](doc:create-message-in-app) campaign. You can also use [Email](doc:create-message-email) or [Web Popups](doc:create-message-web-popup) that support HyperText Markup Language (HTML).
2. In the *What* section, select a *Custom HTML Template* such as the Interstitial template.

<Image src="https://files.readme.io/bba3ad2b5f24447d2d31901ac4b17efe32de2cadc35424f7d8ad323841e5869f-image.png" alt="Custom HTML Templates" align="center" caption="Custom HTML Templates" border={true} />

3. Replace the existing code inside the *Custom HTML* section with the snippet from step 3 of [Set Up pro-Forms for Integration](#set-up-pro-forms-for-integration).
4. In the snippet, change the form source URL from `HTTP` to the `HTTPS` version that pro-Forms gives you.

```html
<iframe width="100%" height="900px" src="https://web.pro-forms.co.uk/onlineForms/entry.phtml?code=qwot2arm"></iframe>
```

5. Click **Preview & Test** to verify that the form renders correctly.

<Image src="https://files.readme.io/c5d8ce035166f5b7cbdbb3777479247c5c44707ab8bfe6883e537afda4da5a11-6f8a53b1-6b07-4a09-9742-9712c34badd5.png" alt="Preview and Test" align="center" width="75%" caption="Preview & Test" border={true} />

<Callout icon="🚧" theme="warn">
#### Publish the Campaign After the Zap

Publish the campaign only after you configure the [Create/Update User Profiles](#createupdate-user-profiles) or [Upload Event](#upload-event) Zap.
</Callout>

6. Publish the campaign after you complete the Zap setup in [Sync pro-Forms Submissions to CleverTap](#sync-pro-forms-submissions-to-clevertap).

# Sync pro-Forms Submissions to CleverTap

Zapier acts as the automation bridge between pro-Forms and CleverTap. Whenever a user submits a survey response, Zapier captures the submission and forwards the data to CleverTap in real time. With this setup, you can:

* **Enrich or create user profiles** in CleverTap with the submitted attributes.
* **Track each submission as an event** for segmentation, analytics, and automated engagement campaigns.

The integration supports two options, depending on your use case:

* [Create/Update User Profiles](#createupdate-user-profiles)
* [Upload Event](#upload-event)

## Create/Update User Profiles

Consider an example where you want to sync details captured in pro-Forms with CleverTap to drive personalized engagement. Each new submission then updates the user's profile in CleverTap in real time.

1. Log in to the [Zapier dashboard](https://zapier.com/app/home) and click **+ Create Zap**. Zapier can connect different applications, such as pro-Forms.

<Image src="https://files.readme.io/830b60a9c8f926bca524bfae5fa8a9aa021dad3d7e712f438b95c0486994e000-image.png" alt="Create a Zap on Zapier Dashboard" align="center" caption="Create Zap on Zapier Dashboard" border={true} />

2. Set up a Trigger so that the Zap runs whenever someone submits the form:
   * Select *pro-Forms* from the App section. This starts the Zap when a trigger event occurs on pro-Forms.
   * Select *Trigger Event* from the dropdown list, and then select *New Submission* for this use case.
   * Select *Account* and sign in using your pro-Forms account credentials.

<Image src="https://files.readme.io/0c3b75f63f564279c7d38df93dc61d79018ff901788ae756784a667b52a2cc06-2025-09-18_17-04-06_1.gif" alt="Set Up Trigger Event" align="center" caption="Set Up Trigger Event" border={true} />

3. Select the form or survey to use as the trigger.

<Image src="https://files.readme.io/d66e9c17b9eeb04a45de4231281e17bd92f165a2ce3ac6aba6d8f682450c809a-2cf14213-b843-425f-9358-b2d0cda9b890.png" alt="Form Trigger" align="center" caption="Form Trigger" border={true} />

4. Click **Test Trigger**. This makes sure that the correct account is connected and the trigger is set up correctly. After you test the trigger, Zapier displays a sample of the most recent form responses.

<Image src="https://files.readme.io/c039f6489499f193a231985d97f03e7758d570d82ec308f6968b2a5fb370b289-d7776e4f-1912-449d-be5b-9587863f786a.png" alt="Details of Pulled Records" align="center" width="50%" caption="Details of Pulled Records" border={true} />

5. Click **Continue with selected record**.
6. Set up the Action that runs whenever the trigger fires, so that each submission updates a CleverTap profile:
   * Select _CleverTap_ from the _App_ dropdown.
   * Select _Create/Update User Profile_ from the _Action event_ dropdown. This action creates a profile for a new submitter or updates the existing profile with the new information.
   * Select _Account_ to connect to CleverTap. The Zapier window opens. Enter the `Account ID` and the `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).
   * Click **Continue** after you connect your account.

<Image src="https://files.readme.io/c6fbe69e56e1972aba0455efb9f8768c374ef44047a2e361c0b25284e71d104c-2025-09-18_17-06-50_1.gif" alt="Select the Action for Zap" align="center" caption="Select the Action for Zap" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, and vice versa.
</Callout>

7. Configure the Action. Map each pro-Forms field to the CleverTap field that stores it, as shown in the following table. The mapping decides which profile CleverTap updates and which attributes it saves.

| CleverTap Field | pro-Forms Field |
| --- | --- |
| Identity | pro-Forms user ID field, email, or any unique identifier |
| Object ID | Leave blank if Identity is provided |
| Creation Date | Submission timestamp |
| Profile Properties | Responses in JavaScript Object Notation (JSON) format (for example: `{"name": "Alex", "email": "alex@example.com", "interests": "Webinars"}`) |

8. Click **Continue**.
9. Click **Test Step** to test the Zap after you map the fields.

<Image src="https://files.readme.io/577d4059c2ab5d94ca101e57af0a211d283959fcc408efefc45c7170276d69f3-image.png" alt="Test Zap" align="center" caption="Test Zap" border={true} />

10. Click **Publish**.
11. Publish the campaign that you created in [Configure pro-Forms in CleverTap](#configure-pro-forms-in-clevertap). Users now receive the In-App message campaign as shown in the following image. Their responses reach CleverTap through Zapier.

<Image src="https://files.readme.io/2da1e39f60927e66be00a066f6c307ef3e71371904cf97c5136003b40dcf89be-89eecb01-a0cc-4ab3-863f-a9bb63cdde83.png" alt="In-app message" align="center" width="35%" caption="In-App Message" border={true} />

## Upload Event

Consider an example where you want to track form submissions as events in CleverTap rather than updating user profiles. Every submission is then logged for analytics and segmentation.

1. Follow steps 1 through 4 in [Create/Update User Profiles](#createupdate-user-profiles) to set up pro-Forms as the trigger.
2. Set up the Action that runs whenever the trigger fires, so that each submission is logged as a CleverTap event:
   * Select *CleverTap* from the *App* dropdown.
   * Select *Upload Event* from the *Action event* dropdown.
   * Select *Account* to connect the CleverTap account. The Zapier window opens. Enter the `Account ID` and the `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).
   * Click **Continue** after you connect your account.

<Image src="https://files.readme.io/d5f8075b5818961947893bad492ef236aa53ca1f47a49cab450daf1019e0d334-2025-09-18_17-08-30_1.gif" alt="Select the Action for Zap" align="center" caption="Select the Action for Zap" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, and vice versa.
</Callout>

3. Configure the Action. Map each pro-Forms field to the CleverTap field that stores it, as shown in the following table. The mapping decides which user each event belongs to and which details CleverTap logs.

| CleverTap Field | pro-Forms Field |
| --- | --- |
| User ID | pro-Forms user ID field or email |
| Object ID | Leave blank if User ID is provided |
| Creation Date | Submission timestamp |
| Event Name | Choose a descriptive event name (for example: `"Form Submitted"` or `"Webinar Registered"`) |
| Event Properties | Responses in JSON format (for example: `{"name": "Alex", "email": "alex@example.com", "topic": "AI Trends 2025"}`) |

4. Click **Continue**.
5. Click **Test Step** to test the Zap after you map the fields.
6. Click **Publish**.
7. Publish the campaign that you created in [Configure pro-Forms in CleverTap](#configure-pro-forms-in-clevertap). Each submission is now logged as an event in CleverTap.

<Image src="https://files.readme.io/199d02e55f52aadadebfdc8c1d6721d73ad7a60ad94c41f13ee6bab98b56bbc7-7542bfb1-e958-47ca-b3ba-621fb586bd86.png" alt="Verify Event Tracking in CleverTap" align="center" caption="Verify Event Tracking in CleverTap" border={true} />

# FAQs

### Q. Can I use both profile updates and events together?

Yes. You can set up multiple Zaps: one to update user profiles and another to upload events. This way, you can enrich CleverTap profiles with attributes and log submissions for analytics and campaign triggers.

### Q. Are submissions received before the Zap was published synced to CleverTap?

No. Zapier processes only new submissions received after the Zap is turned on. Earlier submissions remain available in pro-Forms. Publish the Zap before you publish the campaign so that no early submission is missed.

## Next Steps

After setting up the integration, you can extend your use of pro-Forms data in CleverTap in the following ways:

* Build Segments based on form submission events or profile attributes to target specific user sets.
* Create Journeys triggered by form-submission events to automate follow-up messaging.
