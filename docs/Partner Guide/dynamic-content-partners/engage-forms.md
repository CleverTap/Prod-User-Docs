---
title: Engage Forms
excerpt: >-
  Understand how to capture form submissions using CleverTap integration with
  Engage Forms.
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

Engage Forms is a no-code form builder that enables businesses to create and share interactive forms, surveys, and quizzes. With flexible embedding and integration support, it enables fast user data collection across channels. [Zapier](https://zapier.com/) is an automation platform that moves data between apps. A Zap is a single automated workflow in Zapier that starts with a trigger and then runs an action.

By integrating Engage Forms with CleverTap through Zapier, businesses can:

* **Capture User Details Seamlessly**: Embed forms into CleverTap campaigns (In-App Messages, Emails, or Web Popups). Then [create or update user profiles](#createupdate-user-profiles) in real time.
* **Drive Personalization at Scale**: Sync user responses to CleverTap instantly and use them to segment audiences or trigger workflows.
* **Collect Feedback and Leads**: Log submission events in CleverTap to analyze responses and power automated engagement.

The integration has two parts:

* **Embed the form in a CleverTap campaign:** Display the Engage Forms form inside a CleverTap In-App, Email, or Web Popup campaign. Users can then submit responses without leaving the app.
* **Sync submissions to CleverTap through Zapier:** Use a Zap to forward every submission to CleverTap in real time. Each submission arrives as a user profile update or as an event.

This document covers the following:

* [Prerequisites for Integration](#prerequisites-for-integration)
* [Set Up Engage Forms for Integration](#set-up-engage-forms-for-integration)
* [Configure Engage Forms in CleverTap](#configure-engage-forms-in-clevertap)
* [Sync Engage Forms Submissions to CleverTap](#sync-engage-forms-submissions-to-clevertap)
* [FAQs](#faqs)
* [Next Steps](#next-steps)

# Prerequisites for Integration

Before setting up the integration, make sure you have the following accounts and access.

* Access to your *Engage Forms* account.
* Access to an active *Zapier* account.
* A CleverTap account with a valid `Account ID` and `Passcode`. Zapier needs both values to connect to your CleverTap account and send data through the CleverTap Application Programming Interface (API). To create a passcode, refer to [Create Account Passcode](https://developer.clevertap.com/docs/authentication#create-account-passcode).
* Permission to create In-App, Email, or Web Popup campaigns in CleverTap.

# Set Up Engage Forms for Integration

The following steps walk you through creating an Engage Forms form that captures user input, such as contact details, feedback, or preferences. You then activate the form and copy the HTML snippet that displays it inside a CleverTap campaign.

1. Log in to your *Engage Forms dashboard* and create a form. For this example, create a simple Contact Form that collects Name and Email ID.
2. Save the form. The following image shows the form creation screen in Engage Forms.

<Image src="https://files.readme.io/bcd89f55d7154c2de13289eb57959b04cead8667ab2204af1a033596d8cbf5cb-image.png" alt="Create Form" align="center" caption="Create Form" border={true} />

3. Click the *Share* tab.
4. Mark the form as **Active**. The following image shows the *Share* tab.

<Image src="https://files.readme.io/abc6a05ec26c0e3afdbe15ca3e7e46c6775923576d43347a47fb5b9057737fd5-782e7e5e-461a-4787-a179-99bffaa4ab87.png" alt="Share and Active Form" align="center" caption="Share and Active Form" border={true} />

5. Copy the provided HTML snippet in the *Embed Engagement* section.

<Image src="https://files.readme.io/7ec6d9949ca0d7413256ce0b528aaa1c2db8caebdbdd03b82132a8333ecb7933-image.png" alt="Embed Engagement" align="center" caption="Embed Engagement" border={true} />

By activating and embedding your form, you prepare it for CleverTap campaigns.

# Configure Engage Forms in CleverTap

A CleverTap campaign displays your Engage Forms form so that users can submit responses without leaving the app. The following steps embed the form in a campaign.

1. In the CleverTap dashboard, create a new [In-App Message](doc:create-message-in-app) campaign. You can also use [Email](doc:create-message-email) or [Web Popups](doc:create-message-web-popup) that support HyperText Markup Language (HTML).
2. In the *What* section, select a **Custom HTML Template** such as *Interstitial*.

<Image src="https://files.readme.io/bba3ad2b5f24447d2d31901ac4b17efe32de2cadc35424f7d8ad323841e5869f-image.png" alt="Custom HTML Templates" align="center" caption="Custom HTML Templates" border={true} />

3. Replace the code in the *Custom HTML* editor with the snippet from step 5 of [Set Up Engage Forms for Integration](#set-up-engage-forms-for-integration).
4. Make sure the *Include JavaScript* option is enabled.

<Image src="https://files.readme.io/e3e6a5daea1f5f567ba9b11de1bb59a6c750f4fad56f74ca48512ad606841813-image.png" alt="Preview and Test" align="center" caption="Preview and Test" border={true} />

5. Click **Preview & Test** to verify that the form renders correctly.

<Callout icon="🚧" theme="warn">
#### Publish the Campaign After the Zap

Publish the campaign only after you configure the [Create/Update User Profiles](#createupdate-user-profiles) or [Upload Event](#upload-event) Zap.
</Callout>

6. Publish the campaign after you complete the Zap setup in [Sync Engage Forms Submissions to CleverTap](#sync-engage-forms-submissions-to-clevertap).

# Sync Engage Forms Submissions to CleverTap

Zapier acts as the automation bridge between Engage Forms and CleverTap. Whenever a user submits an Engage Forms response, Zapier captures the submission and forwards the data to CleverTap in real time. With this setup, you can:

* **Enrich or create user profiles** in CleverTap with the submitted attributes.
* **Track each submission as an event** for segmentation, analytics, and automated engagement campaigns.

The integration supports two options, depending on your use case:

* [Create/Update User Profiles](#createupdate-user-profiles)
* [Upload Event](#upload-event)

## Create/Update User Profiles

Consider an example where you want to sync details captured in Engage Forms with CleverTap to drive personalized engagement. Each new submission then updates the user's profile in CleverTap in real time.

1. Log in to the [Zapier dashboard](https://zapier.com/app/home) and click **+ Create Zap**. Zapier can connect different applications, such as Engage Forms.

<Image src="https://files.readme.io/830b60a9c8f926bca524bfae5fa8a9aa021dad3d7e712f438b95c0486994e000-image.png" alt="Create a Zap on Zapier Dashboard" align="center" caption="Create a Zap on Zapier Dashboard" border={true} />

2. Set up a Trigger so that the Zap runs whenever someone submits a new response:
   * Select *Engage Forms* from the App section. This starts the Zap when a trigger event occurs on Engage Forms.
   * Select *Trigger Event* from the dropdown list, and then select *New Form* for this use case.
   * Select *Account* and sign in using your Engage Forms account credentials.

<Image src="https://files.readme.io/44c9fa6df35f92d2ba8b43ec16127df92f923e6d7d18a9a40a514949da96fa08-2025-09-05_00-54-00_1.gif" alt="Set Up Trigger Event" align="center" caption="Set Up Trigger Event" border={true} />

3. Click **Test Trigger**. This makes sure that the correct account is connected and the trigger is set up correctly. After you test the trigger, Zapier displays a sample of the most recent form responses.

<Image src="https://files.readme.io/c64583b4649865c3059b3adb00738aa635b8bd4367adc7d0da36fbeb27362930-svsvscvsv.png" alt="Details of Pulled Records" align="center" caption="Details of Pulled Records" border={true} />

4. Click **Continue with selected record**.
5. Set up the Action that runs whenever the trigger fires, so that each submission updates a CleverTap profile:
   * Select *CleverTap* from the *App* dropdown.
   * Select *Create/Update User Profile* from the *Action event* dropdown. This action creates a profile for a new submitter or updates the existing profile with the new information.
   * Select *Account* to connect the CleverTap account. The Zapier window opens. Enter the `Account ID` and the `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).
   * Click **Continue** after you connect your account.

<Image src="https://files.readme.io/6c1d337e77c0065877db7a400c6cdae01a55b96874d89a71a32a4d1bc2645005-2025-09-05_20-55-22_1.gif" alt="Select the Action for Zap" align="center" caption="Select the Action for Zap" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, and vice versa.
</Callout>

6. Configure the Action. Map each Engage Forms field to the CleverTap field that stores it, as shown in the following table. The mapping decides which profile CleverTap updates and which attributes it saves.

| CleverTap Field | Engage Forms Field |
| --- | --- |
| Identity | Email or unique user identifier |
| Object ID | Leave blank if Identity is provided |
| Creation Date | Submission date or timestamp |
| Profile Properties | Form responses in JavaScript Object Notation (JSON) format (for example, `name`, `email`, `campaign source`) |

7. Click **Continue**.
8. Click **Test Step** to test the Zap after you map the fields.

<Image src="https://files.readme.io/577d4059c2ab5d94ca101e57af0a211d283959fcc408efefc45c7170276d69f3-image.png" alt="Test Zap" align="center" width="75%" caption="Test Zap" border={true} />

9. Click **Publish** to activate the Zap.
10. Publish the campaign that you created in [Configure Engage Forms in CleverTap](#configure-engage-forms-in-clevertap). Users now receive the In-App Message campaign as shown in the following image. Their responses reach CleverTap through Zapier.

<Image src="https://files.readme.io/41a496c5abb031c28c58d6d17d97cd870b5fb932d9886f6eb4751780433d5423-fff.png" alt="In-App Message" align="center" width="35%" caption="In-App Message" border={true} />

## Upload Event

Consider an example in which you want to track form submissions as events in CleverTap instead of updating user profiles. Every submission is then logged for analytics and segmentation.

1. Follow steps 1 through 4 in [Create/Update User Profiles](#createupdate-user-profiles) to set up Engage Forms as the trigger.
2. Set up the Action that runs whenever the trigger fires, so that each submission is logged as a CleverTap event:
   * Select *CleverTap* from the *App* dropdown.
   * Select *Upload Event* from the *Action event* dropdown.
   * Select *Account* to connect the CleverTap account. The Zapier window opens. Enter the `Account ID` and the `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).
   * Click **Continue** after you connect your account.

<Image src="https://files.readme.io/6c1d337e77c0065877db7a400c6cdae01a55b96874d89a71a32a4d1bc2645005-2025-09-05_20-55-22_1.gif" alt="Select the Action for Zap" align="center" caption="Select the Action for Zap" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, and vice versa.
</Callout>

3. Configure the Action. Map each Engage Forms field to the CleverTap field that stores it, as shown in the following table. The mapping decides which user each event belongs to and which details CleverTap logs.

| CleverTap Field | Engage Forms Field |
| --- | --- |
| User ID | Email or unique user identifier |
| Event Name | Descriptive event name, such as "Form Submitted" or "Feedback Captured" |
| Creation Date | Submission timestamp |
| Event Properties | Responses in JSON format (for example, `answers`, `ratings`, `campaign reference`) |

4. Click **Continue**.
5. Click **Test Step** to test the Zap after you map the fields.
6. Click **Publish**.
7. Publish the campaign that you created in [Configure Engage Forms in CleverTap](#configure-engage-forms-in-clevertap).

Users can now submit form responses, which reach CleverTap through Zapier. Every new form submission now appears in CleverTap as an event, enabling deeper analytics, segmentation, and campaign targeting.

# FAQs

### Q. Can I embed Engage Forms in Email or Web Popups?

Yes. The integration works with any CleverTap campaign that supports custom HTML, including **Email**, **Web Popups**, and **In-App Messages**.

### Q. Are submissions received before the Zap was published synced to CleverTap?

No. Zapier processes only new submissions received after the Zap is turned on. Earlier submissions remain available in Engage Forms. Publish the Zap before you publish the campaign so that no early submission is missed.

# Next Steps

After setting up the integration, you can extend your use of Engage Forms data in CleverTap in the following ways:

* Build Segments based on form-submission events or profile attributes to target specific sets of users.
* Create Journeys triggered by form-submission events to automate follow-up messaging.
