---
title: Drag’n Survey
excerpt: >-
  Understand how to capture survey responses using CleverTap integration with
  Drag’n Survey.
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

[Drag’n Survey](https://www.dragnsurvey.com/) is an online survey platform that enables businesses to design, distribute, and analyze surveys with ease. With its drag-and-drop interface and customizable templates, businesses can quickly create forms, quizzes, and polls without coding. Surveys can be embedded in websites, emails, or apps and integrated with platforms like Zapier for automation. [Zapier](https://zapier.com/) is an automation platform that moves data between apps. A Zap is a single automated workflow in Zapier that starts with a trigger and then runs an action.

By integrating Drag’n Survey with CleverTap through Zapier, businesses can:

* **Capture Leads Seamlessly**: Create surveys in Drag’n Survey and use them in CleverTap campaigns (In-App, Email, or Web Popups). Then [create or update user profiles](#createupdate-user-profiles).
* **Run Quick Polls and Feedback Campaigns**: Collect preferences directly inside your app and sync them to CleverTap.
* **Automate Personalized Engagement**: Upload survey responses to CleverTap as events to trigger workflows and segment audiences.

The integration has two parts:

* **Embed the survey in a CleverTap campaign:** Display the Drag’n Survey survey inside a CleverTap In-App, Email, or Web Popup campaign. Users can then submit responses without leaving the app.
* **Sync responses to CleverTap through Zapier:** Use a Zap to forward every response to CleverTap in real time. Each response arrives as a user profile update or as an event.

<Callout icon="📘" theme="info">
#### Before You Begin

Complete your Drag’n Survey account setup by referring to the [Drag’n Survey Help Center](https://www.dragnsurvey.com/en/faq) before starting this integration.
</Callout>

This document covers the following:

* [Prerequisites for Integration](#prerequisites-for-integration)
* [Set Up Drag’n Survey for Integration](#set-up-dragn-survey-for-integration)
* [Configure Drag’n Survey in CleverTap](#configure-dragn-survey-in-clevertap)
* [Sync Drag’n Survey Responses to CleverTap](#sync-dragn-survey-responses-to-clevertap)
* [FAQs](#faqs)
* [Next Steps](#next-steps)

# Prerequisites for Integration

Before setting up the integration, make sure you have the following accounts and access.

* Access to your *Drag’n Survey* account.
* Access to an active *Zapier* account.
* A CleverTap account with a valid `Account ID` and `Passcode`. Zapier needs both values to connect to your CleverTap account and send data through the CleverTap Application Programming Interface (API). To create a passcode, refer to [Create Account Passcode](https://developer.clevertap.com/docs/authentication#create-account-passcode).
* Permission to create In-App, Email, or Web Popup campaigns in CleverTap.

# Set Up Drag’n Survey for Integration

The following steps walk you through creating a survey form that captures user input, such as contact details, feedback, or preferences. You then copy the HTML widget that displays the survey inside a CleverTap campaign.

1. Log in to your *Drag’n Survey dashboard* and create a survey. For this example, create a simple survey form that collects Name and Email ID.
2. Save the survey.

<Image src="https://files.readme.io/cddb9c8213dda15e2bf368868c32dfd3d051e92a4f5a0f27687baf405c972996-5a743436-8291-4043-8ee6-427d72515fa8_1.png" alt="Create survey" align="center" caption="Create Survey" border={true} />

3. From the available distribution options, select *HTML Widget*.

<Image src="https://files.readme.io/de013ffdb51add9e5492d72adfc0e49f5c586bb2fc62ae09f18e2bcc0b9c5449-ffffe.png" alt="Distribution Options" align="center" caption="Distribution Options" border={true} />

4. Set the *Height* and *Width* of the survey as required.

<Image src="https://files.readme.io/9842b0174cea33e87ddad7ffacf46b02eaf1a4a563cc7eab413f897533c03dad-image.png" alt="Set HTML Widget" align="center" caption="Set HTML Widget" border={true} />

5. Click **Create Collector**. Drag’n Survey then gives you an *HTML code* snippet.
6. Click **Copy Link** to copy the *HTML Widget*. You use it to configure the CleverTap campaign.

<Image src="https://files.readme.io/35f9c8421764d2691ab3dc8bc64dba5ba6792d7969eb908f11f7170f30dbcd76-24484df8-dfba-49a5-92e3-df81ac2a74cb.png" alt="Copy HTML Widget" align="center" caption="Copy HTML Widget" border={true} />

# Configure Drag’n Survey in CleverTap

A CleverTap campaign displays your survey so that users can submit responses without leaving the app. The following steps embed the survey in a campaign.

1. In the CleverTap dashboard, create a new [In-App Message](doc:create-message-in-app) campaign. You can also use [Email](doc:create-message-email) or [Web Popups](doc:create-message-web-popup) that support HyperText Markup Language (HTML).
2. In the *What* section, select a **Custom HTML Template** such as *Interstitial*.

<Image src="https://files.readme.io/bba3ad2b5f24447d2d31901ac4b17efe32de2cadc35424f7d8ad323841e5869f-image.png" alt="Custom HTML Templates" align="center" caption="Custom HTML Templates" border={true} />

3. Replace the code in the *Custom HTML* section with the snippet from step 6 of [Set Up Drag’n Survey for Integration](#set-up-dragn-survey-for-integration).

<Image src="https://files.readme.io/a75b60da1b5d304aa941ed69ba847ad73443e7d0b76af6f97bd235cdc01862d6-ff.png" alt="Preview and Test" align="center" caption="Preview and Test" border={true} />

4. Click **Preview & Test** to verify that the survey renders correctly.

<Callout icon="🚧" theme="warn">
#### Publish the Campaign After the Zap

Publish the campaign only after you configure the [Create/Update User Profiles](#createupdate-user-profiles) or [Upload Event](#upload-event) Zap.
</Callout>

5. Publish the campaign after you complete the Zap setup in [Sync Drag’n Survey Responses to CleverTap](#sync-dragn-survey-responses-to-clevertap).

# Sync Drag’n Survey Responses to CleverTap

Zapier acts as the automation bridge between Drag’n Survey and CleverTap. Whenever a user submits a survey response, Zapier captures the submission and forwards the data to CleverTap in real time. With this setup, you can:

* **Enrich or create user profiles** in CleverTap with the submitted attributes.
* **Track each submission as an event** for segmentation, analytics, and automated engagement campaigns.

The integration supports two options, depending on your use case:

* [Create/Update User Profiles](#createupdate-user-profiles)
* [Upload Event](#upload-event)

## Create/Update User Profiles

Consider an example where you want to sync details captured in Drag’n Survey with CleverTap to drive personalized engagement. Each new submission then updates the user's profile in CleverTap in real time.

1. Log in to the [Zapier dashboard](https://zapier.com/app/home) and click **+ Create Zap**. Zapier can connect different applications, such as Drag’n Survey.

<Image src="https://files.readme.io/830b60a9c8f926bca524bfae5fa8a9aa021dad3d7e712f438b95c0486994e000-image.png" alt="Create a Zap on Zapier Dashboard" align="center" caption="Create a Zap on Zapier Dashboard" border={true} />

2. Set up a Trigger so that the Zap runs whenever someone submits a new response:
   * Select *Drag’n Survey* from the App section. This starts the Zap when a trigger event occurs on Drag’n Survey.
   * Select *Trigger Event* from the dropdown list, and then select *Respondent Answers* for this use case.
   * Select *Account* and sign in using your Drag’n Survey account credentials.

<Image src="https://files.readme.io/969d43e1da5e8eb667c1d6bb5dfdd95bd2b2d3d82b8941a85c8b7e2b3be0d424-2025-09-06_00-31-06_1.gif" alt="Set Up Trigger Event" align="center" caption="Set Up Trigger Event" border={true} />

3. Click **Test Trigger**. This makes sure that the correct account is connected and the trigger is set up correctly. After you test the trigger, Zapier displays a sample of the most recent responses to the form.

<Image src="https://files.readme.io/450b58edd50593f6d1851f5ed7d20abc0ccd9a407a0f4d8a3443706540da4e20-71d1b985-a5ee-4d5c-ba30-a1a609842bcd.png" alt="Details of Pulled Records" align="center" caption="Details of Pulled Records" border={true} />

4. Click **Continue with selected record**.
5. Set up the Action that runs whenever the trigger fires, so that each submission updates a CleverTap profile:
   * Select *CleverTap* from the *App* dropdown.
   * Select *Create/Update User Profile* from the *Action event* dropdown. This action creates a profile for a new submitter or updates the existing profile with the new information.
   * Select *Account* to connect the CleverTap account. The Zapier window opens. Enter the `Account ID` and the `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).
   * Click **Continue** after you connect your account.

<Image src="https://files.readme.io/7e0701457b948af7de4d344701fd624dac25edbbb286e66d781f3ec1aace5eb5-2025-09-06_00-36-34_1.gif" alt="Select the Action for Zap" align="center" caption="Select the Action for Zap" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, and vice versa.
</Callout>

6. Configure the Action. Map each Drag’n Survey field to the CleverTap field that stores it, as shown in the following table. The mapping decides which profile CleverTap updates and which attributes it saves.

| CleverTap Field | Drag’n Survey Field |
| --- | --- |
| Identity | Email or unique user identifier |
| Object ID | Leave blank if Identity is provided |
| Creation Date | Submission date or timestamp |
| Profile Properties | Form responses in JavaScript Object Notation (JSON) format (for example, `name`, `email`, `campaign source`) |

7. Click **Continue**.
8. Click **Test Step** to test the Zap after you map the fields.

<Image src="https://files.readme.io/577d4059c2ab5d94ca101e57af0a211d283959fcc408efefc45c7170276d69f3-image.png" alt="Test Zap" align="center" caption="Test Zap" border={true} />

9. Click **Publish** to activate the Zap. Users can now submit form responses, which reach CleverTap through Zapier.
10. Publish the campaign that you created in [Configure Drag’n Survey in CleverTap](#configure-dragn-survey-in-clevertap). Users now receive the In-App Message campaign as shown in the following image. Their responses reach CleverTap through Zapier.

<Image src="https://files.readme.io/1c76356e4acf261ad4bde75d73305be880e5b506f921aa56010ce24a85dfbd65-652bd61a-a9df-4c51-9658-ccbec2e9a776.png" alt="In-App Message" align="center" width="35%" caption="In-App Message" border={true} />

## Upload Event

Consider an example in which you want to track form submissions as events in CleverTap instead of updating user profiles. Every submission is then logged for analytics and segmentation.

1. Follow steps 1 through 4 in [Create/Update User Profiles](#createupdate-user-profiles) to set up Drag’n Survey as the trigger.
2. Set up the Action that runs whenever the trigger fires, so that each submission is logged as a CleverTap event:
   * Select *CleverTap* from the *App* dropdown.
   * Select *Upload Event* from the *Action event* dropdown.
   * Select *Account* to connect the CleverTap account. The Zapier window opens. Enter the `Account ID` and the `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).
   * Click **Continue** after you connect your account.

<Image src="https://files.readme.io/bd19b886cdda636b6c77860fb646d6f8c475b3558171e5da7b455eb95fa26383-2025-09-06_00-36-34_1.gif" alt="Select the Action for Zap" align="center" caption="Select the Action for Zap" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, and vice versa.
</Callout>

3. Configure the Action. Map each Drag’n Survey field to the CleverTap field that stores it, as shown in the following table. The mapping decides which user each event belongs to and which details CleverTap logs.

| CleverTap Field | Drag’n Survey Field |
| --- | --- |
| User ID | Email or unique user identifier |
| Event Name | Descriptive event name, such as "Form Submitted" or "Feedback Captured" |
| Creation Date | Submission timestamp |
| Event Properties | Responses in JSON format (for example, `answers`, `ratings`, `campaign reference`) |

4. Click **Continue**.
5. Click **Test Step** to test the Zap after you map the fields.
6. Click **Publish** to activate the Zap.
7. Publish the campaign that you created in [Configure Drag’n Survey in CleverTap](#configure-dragn-survey-in-clevertap).

Users can now submit form responses, which reach CleverTap through Zapier. Every new survey response now appears in CleverTap as an event, enabling deeper analytics, segmentation, and campaign targeting.

<Image src="https://files.readme.io/6df0d273fbae48921af841cc8eb7a67667b76c4bcba536c24b61f8874efdaaa3-image.png" alt="Verify on the CleverTap dashboard" align="center" caption="Verify on the CleverTap dashboard" border={true} />

# FAQs

### Q. Can I use both profile updates and events together?

Yes. You can set up multiple Zaps: one to update user profiles and another to upload events. This way, you can enrich CleverTap profiles with attributes and log submissions for analytics and campaign triggers.

### Q. Are submissions received before the Zap was published synced to CleverTap?

No. Zapier processes only new submissions received after the Zap is turned on. Earlier submissions remain available in Drag’n Survey. Publish the Zap before you publish the campaign so that no early submission is missed.

# Next Steps

After setting up the integration, you can extend your use of Drag’n Survey data in CleverTap in the following ways:

* Build Segments based on survey-response events or profile attributes to target specific sets of users.
* Create Journeys triggered by survey-response events to automate follow-up messaging.
