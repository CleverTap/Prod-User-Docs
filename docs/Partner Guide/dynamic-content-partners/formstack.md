---
title: Formstack
excerpt: >-
  Understand how to capture form submissions using CleverTap integration with
  Formstack.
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

[Formstack](https://www.formstack.com/) is a powerful online form-building and workflow automation platform that enables businesses to create custom forms, surveys, and data collection workflows without coding. It supports features such as conditional logic, hidden fields, payment integrations, and workflow automation. [Zapier](https://zapier.com/) is an automation platform that moves data between apps. A Zap is a single automated workflow in Zapier that starts with a trigger and then runs an action.

By integrating Formstack with CleverTap through Zapier, businesses can:

* **Capture Leads from Embedded Forms**: Embed Formstack forms in CleverTap campaigns (In-App Messages, Emails, or Web Popups). Then [create or update user profiles](#createupdate-user-profiles) in real time.
* **Personalize Feedback Workflows**: Use hidden fields to capture user details and map them to CleverTap profiles.
* **Trigger Automated Engagement**: Record submissions as events in CleverTap by uploading events through Zapier.

The integration has two parts:

* **Embed the form in a CleverTap campaign:** Display the Formstack form inside a CleverTap In-App, Email, or Web Popup campaign. Users can then submit responses without leaving the app.
* **Sync submissions to CleverTap through Zapier:** Use a Zap to forward every submission to CleverTap in real time. Each submission arrives as a user profile update or as an event.

This document covers the following:

* [Prerequisites for Integration](#prerequisites-for-integration)
* [Set Up Formstack for Integration](#set-up-formstack-for-integration)
* [Configure Formstack in CleverTap](#configure-formstack-in-clevertap)
* [Sync Formstack Submissions to CleverTap](#sync-formstack-submissions-to-clevertap)
* [FAQs](#faqs)
* [Next Steps](#next-steps)

# Prerequisites for Integration

Before setting up the integration, make sure you have the following accounts and access.

* Access to your *Formstack* account.
* Access to an active *Zapier* account.
* A CleverTap account with a valid `Account ID` and `Passcode`. Zapier needs both values to connect to your CleverTap account and send data through the CleverTap Application Programming Interface (API). To create a passcode, refer to [Create Account Passcode](https://developer.clevertap.com/docs/authentication#create-account-passcode).
* Permission to create In-App, Email, or Web Popup campaigns in CleverTap.

# Set Up Formstack for Integration

The following steps walk you through creating a Formstack form that captures user input, such as contact details, feedback, or preferences. You then copy the embed code that displays this form inside a CleverTap campaign.

1. Go to your *Formstack dashboard* and create a form. For this example, create a simple Contact Form.
2. Save the form.
3. Click the *Share* tab at the top.
4. Copy the **Website Embed** code snippet. You use it to display the form inside a CleverTap campaign.

<Image src="https://files.readme.io/02f27c66c84498aa010d2865549079bcf8805d2c96afbba3925f9f4a06704417-image.png" alt="Website Embed" align="center" caption="Website Embed" border={true} />

# Configure Formstack in CleverTap

A CleverTap campaign displays your Formstack form so that users can submit responses without leaving the app. The following steps embed the form in a campaign.

1. In the CleverTap dashboard, create a new [In-App Message](doc:create-message-in-app) campaign. You can also use [Email](doc:create-message-email) or [Web Popups](doc:create-message-web-popup) that support HyperText Markup Language (HTML).
2. In the *What* section, select a **Custom HTML Template** such as *Interstitial*.

<Image src="https://files.readme.io/bba3ad2b5f24447d2d31901ac4b17efe32de2cadc35424f7d8ad323841e5869f-image.png" alt="Custom HTML Templates" align="center" caption="Custom HTML Templates" border={true} />

3. Paste the Website Embed code from step 4 of [Set Up Formstack for Integration](#set-up-formstack-for-integration) into the *Custom HTML* editor.
4. Make sure the *Include JavaScript* option is enabled.

<Image src="https://files.readme.io/e697931a25121c9f43ba2287eaa18c8bb0f29f6771c5e835877404b9ebf42f33-7603fda7-d6be-4e0d-a4fe-fe1494527df0.png" alt="Preview and Test" align="center" caption="Preview and Test" border={true} />

5. Click **Preview & Test** to verify that the form renders correctly.

<Callout icon="🚧" theme="warn">
#### Publish the Campaign After the Zap

Publish the campaign only after you configure the [Create/Update User Profiles](#createupdate-user-profiles) or [Upload Event](#upload-event) Zap.
</Callout>

6. Publish the campaign after you complete the Zap setup in [Sync Formstack Submissions to CleverTap](#sync-formstack-submissions-to-clevertap).

# Sync Formstack Submissions to CleverTap

Zapier acts as the automation bridge between Formstack and CleverTap. Whenever a user submits a Formstack response, Zapier captures the submission and forwards the data to CleverTap in real time. With this setup, you can:

* **Enrich or create user profiles** in CleverTap with the submitted attributes.
* **Track each submission as an event** for segmentation, analytics, and automated engagement campaigns.

The integration supports two options, depending on your use case:

* [Create/Update User Profiles](#createupdate-user-profiles)
* [Upload Event](#upload-event)

## Create/Update User Profiles

Consider an example where you want to sync contact details captured in Formstack with CleverTap to enable personalized campaigns. Each new submission then updates user profiles in real time.

1. Log in to the [Zapier dashboard](https://zapier.com/app/home) and click **+ Create Zap**. Zapier can connect different applications, such as Formstack.

<Image src="https://files.readme.io/830b60a9c8f926bca524bfae5fa8a9aa021dad3d7e712f438b95c0486994e000-image.png" alt="Create a Zap on Zapier Dashboard" align="center" caption="Create a Zap on Zapier Dashboard" border={true} />

2. Set up a Trigger so that the Zap runs whenever someone submits a new response:
   * Select *Formstack* from the App section. This starts the Zap when a trigger event occurs on Formstack.
   * Select *Trigger Event* from the dropdown list, and then select *New Submission* for this use case.
   * Select *Account* and sign in using your Formstack account credentials.

<Image src="https://files.readme.io/44c9fa6df35f92d2ba8b43ec16127df92f923e6d7d18a9a40a514949da96fa08-2025-09-05_00-54-00_1.gif" alt="Set Up Trigger Event" align="center" caption="Set Up Trigger Event" border={true} />

3. Click **Test Trigger**. This makes sure that the correct account is connected and the trigger is set up correctly. After you test the trigger, Zapier displays a sample of the most recent form responses.

<Image src="https://files.readme.io/0cd8695f2eb3892763c04048540bd8902da133a2025be8161ac0229cef23890e-image.png" alt="Details of Pulled Records" align="center" width="50%" caption="Details of Pulled Records" border={true} />

4. Click **Continue with selected record**.
5. Set up the Action that runs whenever the trigger fires, so that each submission updates a CleverTap profile:
   * Select *CleverTap* from the *App* dropdown.
   * Select *Create/Update User Profile* from the *Action event* dropdown. This action creates a profile for a new submitter or updates the existing profile with the new information.
   * Select *Account* to connect the CleverTap account. The Zapier window opens. Enter the `Account ID` and the `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).
   * Click **Continue** after you connect your account.

<Image src="https://files.readme.io/2007e776ea6b55ae94e762b80b60bd9d22cbaf03c18490ee8546d4aa062244a6-2025-09-05_01-02-24_1.gif" alt="Select the Action for Zap" align="center" caption="Select the Action for Zap" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, and vice versa.
</Callout>

6. Configure the Action. Map each Formstack field to the CleverTap field that stores it, as shown in the following table. The mapping decides which profile CleverTap updates and which attributes it saves.

| CleverTap Field | Formstack Field |
| --- | --- |
| Identity | Email or unique user identifier |
| Object ID | Leave blank if Identity is provided |
| Creation Date | Submission date or timestamp |
| Profile Properties | Form responses in JavaScript Object Notation (JSON) format (for example, `name`, `email`, `rating`, `campaign ID`) |

7. Click **Continue**.
8. Click **Test Step** to test the Zap after you map the fields.

<Image src="https://files.readme.io/577d4059c2ab5d94ca101e57af0a211d283959fcc408efefc45c7170276d69f3-image.png" alt="Test Zap" align="center" width="65%" caption="Test Zap" border={true} />

9. Click **Publish** to activate the Zap.
10. Publish the campaign that you created in [Configure Formstack in CleverTap](#configure-formstack-in-clevertap). Users now receive the In-App Message campaign as shown in the following image. Their responses reach CleverTap through Zapier.

<Image src="https://files.readme.io/c79ba193af64541cf8e158e4dd8c8ea6cdb53ce0553631c9176e73476c481ef5-image.png" alt="In-app message" align="center" width="25%" caption="In-App Message" border={true} />

## Upload Event

Consider an example in which you want to track form submissions as events in CleverTap instead of updating user profiles. Every submission is then logged for analytics and segmentation.

1. Follow steps 1 through 4 in [Create/Update User Profiles](#createupdate-user-profiles) to set up Formstack as the trigger.
2. Set up the Action that runs whenever the trigger fires, so that each submission is logged as a CleverTap event:
   * Select *CleverTap* from the *App* dropdown.
   * Select *Upload Event* from the *Action event* dropdown.
   * Select *Account* to connect the CleverTap account. The Zapier window opens. Enter the `Account ID` and the `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).
   * Click **Continue** after you connect your account.

<Image src="https://files.readme.io/2007e776ea6b55ae94e762b80b60bd9d22cbaf03c18490ee8546d4aa062244a6-2025-09-05_01-02-24_1.gif" alt="Select the Action for Zap" align="center" width="75%" caption="Select the Action for Zap" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, and vice versa.
</Callout>

3. Configure the Action. Map each Formstack field to the CleverTap field that stores it, as shown in the following table. The mapping decides which user each event belongs to and which details CleverTap logs.

| CleverTap Field | Formstack Field |
| --- | --- |
| User ID | Email or unique user identifier |
| Event Name | Descriptive event name, such as "Form Submitted" or "Feedback Captured" |
| Creation Date | Submission timestamp |
| Event Properties | Responses in JSON format (for example, `answers`, `ratings`, `campaign reference`) |

4. Click **Continue**.
5. Click **Test Step** to test the Zap after you map the fields.
6. Click **Publish**. Every new form submission now appears in CleverTap as an event, enabling deeper analytics, segmentation, and campaign targeting.

# FAQs

### Q. Can I embed Formstack forms in Email or Web Popups?

Yes. You can embed Formstack forms in any CleverTap campaign that supports custom HTML, including Email, In-App Messages, and Web Popups.

### Q. Are submissions received before the Zap was published synced to CleverTap?

No. Zapier processes only new submissions received after the Zap is turned on. Earlier submissions remain available in Formstack. Publish the Zap before you publish the campaign so that no early submission is missed.

# Next Steps

After setting up the integration, you can extend your use of Formstack data in CleverTap in the following ways:

* Build Segments based on form-submission events or profile attributes to target specific sets of users.
* Create Journeys triggered by form-submission events to automate follow-up messaging.
