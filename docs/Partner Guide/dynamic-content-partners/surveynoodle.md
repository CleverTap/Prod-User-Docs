---
title: SurveyNoodle
excerpt: >-
  Understand how to capture survey responses using CleverTap integration with
  SurveyNoodle.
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

[SurveyNoodle](https://surveynoodle.com/) is an online survey creation and distribution platform that enables businesses to design, share, and collect responses from surveys across multiple channels. It offers an intuitive interface for building forms, quizzes, and polls without coding, along with powerful response analytics. With flexible embedding options, SurveyNoodle can be integrated into websites, apps, and third-party platforms, making it a versatile tool for gathering customer feedback, lead information, and market insights. [Zapier](https://zapier.com/) is an automation platform that moves data between apps. A Zap is a single automated workflow in Zapier that starts with a trigger and then runs an action.

By integrating SurveyNoodle with CleverTap through Zapier, businesses can:

* **Capture User Details Seamlessly**: Create surveys in SurveyNoodle and use them in CleverTap campaigns (In-App, Email, or Web Popups). Then [create or update user profiles](#createupdate-user-profiles).
* **Collect Feedback Directly in Campaigns**: Embed SurveyNoodle surveys inside CleverTap campaigns to capture user responses in real time.
* **Automate Data Sync**: Use Zapier to forward survey responses to CleverTap as user profile updates or as events for personalization and segmentation.

The integration has two parts:

* **Embed the survey in a CleverTap campaign:** Display the SurveyNoodle survey inside a CleverTap In-App, Email, or Web Popup campaign. Users can then submit responses without leaving the app.
* **Sync responses to CleverTap through Zapier:** Use a Zap to forward every response to CleverTap in real time. Each response arrives as a user profile update or as an event.

<Callout icon="📘" theme="info">
#### Before You Begin

Complete your SurveyNoodle account setup by referring to [SurveyNoodle Support](https://support.surveynoodle.com/) before starting this integration.
</Callout>

This document covers the following:

* [Prerequisites for Integration](#prerequisites-for-integration)
* [Set Up SurveyNoodle for Integration](#set-up-surveynoodle-for-integration)
* [Configure SurveyNoodle in CleverTap](#configure-surveynoodle-in-clevertap)
* [Sync SurveyNoodle Responses to CleverTap](#sync-surveynoodle-responses-to-clevertap)
* [FAQs](#faqs)
* [Next Steps](#next-steps)

## Prerequisites for Integration

Before setting up the integration, make sure you have the following accounts and access.

* Access to your *SurveyNoodle* account.
* Access to an active *Zapier* account.
* A CleverTap account with a valid `Account ID` and `Passcode`. Zapier needs both values to connect to your CleverTap account and send data through the CleverTap Application Programming Interface (API). To create a passcode, refer to [Create Account Passcode](https://developer.clevertap.com/docs/authentication#create-account-passcode).
* Permission to create In-App, Email, or Web Popup campaigns in CleverTap.

## Set Up SurveyNoodle for Integration

The following steps walk you through creating a survey that captures user input, such as contact details, feedback, or preferences. You then copy the HTML code snippet that displays the survey inside a CleverTap campaign.

1. Log in to your *SurveyNoodle dashboard* and create a survey. For this example, create a simple survey form.
2. Save the survey.

<Image src="https://files.readme.io/4ae8eb7b914179592ff92a6112c91371801077f74d8c1c3d78acc2d37a87d4ac-Screenshot_2025-08-13_at_2.07.53_PM-20250813-083756.png" alt="Create survey" align="center" caption="Create Survey" border={true} />

3. Go to *Embed Survey* to view the HyperText Markup Language (HTML) code snippet.
4. Copy the HTML code snippet. You use it to configure the CleverTap campaign.

<Image src="https://files.readme.io/fd61c2a37d8404efe6858f0df2ae9e77a5f1603afa87301c3fb260b5ec4be71b-Screen_Recording_2025-08-13_at_2.10.00_PM_1.gif" alt="Copy HTML Code" align="center" caption="Copy HTML Code" border={true} />

## Configure SurveyNoodle in CleverTap

A CleverTap campaign displays your survey so that users can submit responses without leaving the app. The following steps embed the survey in a campaign.

1. In the CleverTap dashboard, create a new [In-App Message](doc:create-message-in-app) campaign. You can also use [Email](doc:create-message-email) or [Web Popups](doc:create-message-web-popup) that support HTML.
2. In the *What* section, select a **Custom HTML Template** such as *Interstitial*.

<Image src="https://files.readme.io/bba3ad2b5f24447d2d31901ac4b17efe32de2cadc35424f7d8ad323841e5869f-image.png" alt="Custom HTML Templates" align="center" caption="Custom HTML Templates" border={true} />

3. Replace the code in the *Custom HTML* section with the snippet from step 4 of [Set Up SurveyNoodle for Integration](#set-up-surveynoodle-for-integration).

<Image src="https://files.readme.io/8edaf48711f41f6b38bc14971da6b7647adf8d2a989950374bc9f7e5b86541e4-86e1e5d3-74ad-4352-b124-83d5ec5e9ac0.png" alt="Preview and Test" align="center" caption="Preview and Test" border={true} />

4. Click **Preview & Test** to verify that the survey renders correctly.

<Callout icon="🚧" theme="warn">
#### Publish the Campaign After the Zap

Publish the campaign only after you configure the [Create/Update User Profiles](#createupdate-user-profiles) or [Upload Event](#upload-event) Zap.
</Callout>

5. Publish the campaign after you complete the Zap setup in [Sync SurveyNoodle Responses to CleverTap](#sync-surveynoodle-responses-to-clevertap).

## Sync SurveyNoodle Responses to CleverTap

Zapier acts as the automation bridge between SurveyNoodle and CleverTap. Whenever a user submits a survey response, Zapier captures the submission and forwards the data to CleverTap in real time. With this setup, you can:

* **Enrich or create user profiles** in CleverTap with the submitted attributes.
* **Track each submission as an event** for segmentation, analytics, and automated engagement campaigns.

The integration supports two options, depending on your use case:

* [Create/Update User Profiles](#createupdate-user-profiles)
* [Upload Event](#upload-event)

### Create/Update User Profiles

Consider an example where you want to sync details captured in SurveyNoodle with CleverTap to drive personalized engagement. Each new submission then updates the user's profile in CleverTap in real time.

1. Log in to the [Zapier dashboard](https://zapier.com/app/home) and click **+ Create Zap**. Zapier can connect different applications, such as SurveyNoodle.

<Image src="https://files.readme.io/830b60a9c8f926bca524bfae5fa8a9aa021dad3d7e712f438b95c0486994e000-image.png" alt="Create a Zap on Zapier Dashboard" align="center" caption="Create a Zap on Zapier Dashboard" border={true} />

2. Set up a Trigger so that the Zap runs whenever someone submits a new response:
   * Select *SurveyNoodle* from the App section. This starts the Zap when a trigger event occurs on SurveyNoodle.
   * Select *Trigger Event* from the dropdown list, and then select *New Survey Answer* for this use case.
   * Select *Account* and sign in using your SurveyNoodle account credentials.

<Image src="https://files.readme.io/acccdd8091bf5c40bf49b936964ad911de13f18d2c80f38f760f3bfd9667092e-2025-09-06_12-49-55_1.gif" alt="Set Up Trigger Event" align="center" caption="Set Up Trigger Event" border={true} />

3. Click **Test Trigger**. This makes sure that the correct account is connected and the trigger is set up correctly. After you test the trigger, Zapier displays a sample of the most recent responses to the form.

<Image src="https://files.readme.io/d1d4a215289e1d42445488f4390086ae1fd035433e003ee98fdcaeb7a34e62c5-751096c9-2655-4b4c-bab4-0d3ac64f3930_1.png" alt="Details of Pulled Records" align="center" caption="Details of Pulled Records" border={true} />

4. Click **Continue with selected record**.
5. Set up the Action that runs whenever the trigger fires, so that each submission updates a CleverTap profile:
   * Select *CleverTap* from the *App* dropdown.
   * Select *Create/Update User Profile* from the *Action event* dropdown. This action creates a profile for a new submitter or updates the existing profile with the new information.
   * Select *Account* to connect the CleverTap account. The Zapier window opens. Enter the `Account ID` and the `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).
   * Click **Continue** after you connect your account.

<Image src="https://files.readme.io/b62f0bd05ba38200bba2111412d5cf0cc417e5e9165ad24eaeff67f3dce6e264-2025-09-06_12-54-46_1.gif" alt="Select the Action for Zap" align="center" caption="Select the Action for Zap" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, and vice versa.
</Callout>

6. Configure the Action. Map each SurveyNoodle field to the CleverTap field that stores it, as shown in the following table. The mapping decides which profile CleverTap updates and which attributes it saves.

| CleverTap Field | SurveyNoodle Field |
| --- | --- |
| Identity | Email or unique user identifier |
| Object ID | Leave blank if Identity is provided |
| Creation Date | Submission date or timestamp |
| Profile Properties | Form responses in JavaScript Object Notation (JSON) format (for example, `name`, `email`, `campaign source`) |

7. Click **Continue**.
8. Click **Test Step** to test the Zap after you map the fields.

<Image src="https://files.readme.io/577d4059c2ab5d94ca101e57af0a211d283959fcc408efefc45c7170276d69f3-image.png" alt="Test Zap" align="center" caption="Test Zap" border={true} />

9. Click **Publish** to activate the Zap.
10. Publish the campaign that you created in [Configure SurveyNoodle in CleverTap](#configure-surveynoodle-in-clevertap). Users now receive the In-App Message campaign as shown in the following image. Their responses reach CleverTap through Zapier.

<Image src="https://files.readme.io/81abacb22ee43cd05700cecd65d75260943b43fac52af16d3e5d220a4aa0dca7-9cd2108e-137c-4636-905b-6f711b27d9a1.png" alt="In-App Message" align="center" width="35%" caption="In-App Message" border={true} />

### Upload Event

Consider an example in which you want to track survey submissions as events in CleverTap instead of updating user profiles. Every submission is then logged for analytics and segmentation.

1. Follow steps 1 through 4 in [Create/Update User Profiles](#createupdate-user-profiles) to set up SurveyNoodle as the trigger.
2. Set up the Action that runs whenever the trigger fires, so that each submission is logged as a CleverTap event:
   * Select *CleverTap* from the *App* dropdown.
   * Select *Upload Event* from the *Action event* dropdown.
   * Select *Account* to connect the CleverTap account. The Zapier window opens. Enter the `Account ID` and the `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).
   * Click **Continue** after you connect your account.

<Image src="https://files.readme.io/5e4a1918fb775baafbe76491e8b47b0aee9eb75c3c4cf048d7154836eb5031c5-2025-09-06_12-59-12_1.gif" alt="Select the Action for Zap" align="center" caption="Select the Action for Zap" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, and vice versa.
</Callout>

3. Configure the Action. Map each SurveyNoodle field to the CleverTap field that stores it, as shown in the following table. The mapping decides which user each event belongs to and which details CleverTap logs.

| CleverTap Field | SurveyNoodle Field |
| --- | --- |
| User ID | Email or unique user identifier |
| Event Name | Descriptive event name, such as "Form Submitted" or "Feedback Captured" |
| Creation Date | Submission timestamp |
| Event Properties | Responses in JSON format (for example, `answers`, `ratings`, `campaign reference`) |

4. Click **Continue**.
5. Click **Test Step** to test the Zap after you map the fields.
6. Click **Publish** to activate the Zap.
7. Publish the campaign that you created in [Configure SurveyNoodle in CleverTap](#configure-surveynoodle-in-clevertap).

Users can now submit form responses, which reach CleverTap through Zapier. Every new survey response now appears in CleverTap as an event, enabling deeper analytics, segmentation, and campaign targeting.

<Image src="https://files.readme.io/d5ad478c5b2945c7ba3196b8d1cf94a76ae5aca344b90bee1591a6a5107df1f8-99db3877-182b-4da3-9e3d-c0b7aa031fd2.png" alt="Verify on the CleverTap dashboard" align="center" caption="Verify on the CleverTap dashboard" border={true} />

## FAQs

### Q. Can I use both profile updates and events together?

Yes. You can set up multiple Zaps: one to update user profiles and another to upload events. This way, you can enrich CleverTap profiles with attributes and log submissions for analytics and campaign triggers.

### Q. Are submissions received before the Zap was published synced to CleverTap?

No. Zapier processes only new submissions received after the Zap is turned on. Earlier submissions remain available in SurveyNoodle. Publish the Zap before you publish the campaign so that no early submission is missed.

## Next Steps

After setting up the integration, you can extend your use of SurveyNoodle data in CleverTap in the following ways:

* Build Segments based on survey-response events or profile attributes to target specific sets of users.
* Create Journeys triggered by survey-response events to automate follow-up messaging.