---
title: Formless
excerpt: >-
  Understand how to capture conversational form responses using CleverTap
  integration with Formless.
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

[Formless](https://formless.ai/) is a no-code, AI-powered form builder designed to create conversational and interactive forms that drive higher engagement. Unlike traditional static forms, Formless offers a chat-like experience that feels more natural to users. This makes it ideal for collecting feedback, generating leads, running surveys, or capturing event responses. [Zapier](https://zapier.com/) is an automation platform that moves data between apps. A Zap is a single automated workflow in Zapier that starts with a trigger and then runs an action.

By integrating Formless with CleverTap through Zapier, businesses can:

* **Capture User Inputs in Real Time**: Automatically sync user responses collected from Formless into CleverTap.
* **Update Profiles Dynamically**: Create or update user profiles based on form submissions.
* **Trigger Automated Journeys**: Start CleverTap Journeys, such as thank-you campaigns or escalation Journeys, immediately after form submissions.

The integration has two parts:

* **Embed the form in a CleverTap campaign:** Display the Formless form inside a CleverTap In-App or Web Popup campaign. Users can then submit responses without leaving the app.
* **Sync submissions to CleverTap through Zapier:** Use a Zap to forward every submission to CleverTap in real time. Each submission arrives as a user profile update or as an event.

This document covers the following:

* [Prerequisites for Integration](#prerequisites-for-integration)
* [Set Up Formless for Integration](#set-up-formless-for-integration)
* [Configure Formless in CleverTap](#configure-formless-in-clevertap)
* [Sync Formless Submissions to CleverTap](#sync-formless-submissions-to-clevertap)
* [FAQs](#faqs)
* [Next Steps](#next-steps)

# Prerequisites for Integration

Before setting up the integration, make sure you have the following accounts and access.

* Access to your *Formless* account.
* Access to an active *Zapier* account.
* A CleverTap account with a valid `Account ID` and `Passcode`. Zapier needs both values to connect to your CleverTap account and send data through the CleverTap Application Programming Interface (API). To create a passcode, refer to [Create Account Passcode](https://developer.clevertap.com/docs/authentication#create-account-passcode).
* Permission to create In-App or Web Popup campaigns in CleverTap.

# Set Up Formless for Integration

The following steps walk you through creating a form in Formless that captures *Name*, *Email*, and *Feedback*. You then copy the embed code that displays this form inside a CleverTap campaign.

1. Log in to your *Formless dashboard* and create a form that meets your requirements.
2. When the form is ready, go to the *Share* tab and select **Embed**.
3. Select **Full Screen**.
4. Copy the embed code snippet. You use it to display the form inside a CleverTap campaign.

<Image src="https://files.readme.io/5237b6c07f9bb06e315d41a6442e4d95c37c5716df84a2d937e05739bc7ef91d-Screen_Recording_2025-07-22_at_2.01.53_PM_1.gif" alt="Create a Form in Formless" align="center" caption="Create a Form in Formless" border={true} />

# Configure Formless in CleverTap

A CleverTap campaign displays your Formless form so that users can submit responses without leaving the app. The following steps embed the form in a campaign.

1. In the CleverTap dashboard, create a new [In-App Message](doc:create-message-in-app) campaign. You can also use [Web Popups](doc:create-message-web-popup) that support HyperText Markup Language (HTML).
2. In the *What* section, select a **Custom HTML Template** such as *Interstitial*.
3. Replace the code in the *Custom HTML* section with the snippet from step 4 of [Set Up Formless for Integration](#set-up-formless-for-integration).

<Image src="https://files.readme.io/85f9845a741ceb00d26f58a4d93183b2a7b250985569f08d1f87c167cde1c4fc-Screenshot_2025-07-22_at_2.20.13_PM.png" alt="Custom HTML Templates" align="center" caption="Custom HTML Templates" border={true} />

4. Add dynamic parameters to the form URL to capture user details. In the following example, `<form_link>` is the form URL from your embed snippet.

```html
<iframe width="100%" height="900px" src="<form_link>?name={{ Profile.name | default: \"NULL\" }}&email={{ Profile.Email | default: \"null@gmail.com\" }}"></iframe>
```

5. Use [Liquid tags](https://docs.clevertap.com/docs/personalize-message-webhooks#liquid-tags) to personalize your form with CleverTap profile attributes, such as name and email.

<Image src="https://files.readme.io/6c7574288365c19c75de243b7f65856bffb0ec6bb8c9cbb09bf83de06986052b-image.png" alt="Add Dynamic Parameters" align="center" caption="Add Dynamic Parameters" border={true} />

6. Click **Preview & Test** to verify that the form renders correctly.

<Callout icon="🚧" theme="warn">
#### Publish the Campaign After the Zap

Publish the campaign only after you configure the [Create/Update User Profiles](#createupdate-user-profiles) or [Upload Event](#upload-event) Zap.
</Callout>

7. Publish the campaign after you complete the Zap setup in [Sync Formless Submissions to CleverTap](#sync-formless-submissions-to-clevertap).

# Sync Formless Submissions to CleverTap

Zapier acts as the automation bridge between Formless and CleverTap. Whenever a user submits a survey response, Zapier captures the submission and forwards the data to CleverTap in real time. With this setup, you can:

* **Enrich or create user profiles** in CleverTap with the submitted attributes.
* **Track each submission as an event** for segmentation, analytics, and automated engagement campaigns.

The integration supports two options, depending on your use case:

* [Create/Update User Profiles](#createupdate-user-profiles)
* [Upload Event](#upload-event)

## Create/Update User Profiles

Consider an example where you want to sync details captured in Formless surveys with CleverTap to drive personalized engagement. Each new submission then updates the user's profile in CleverTap in real time.

1. Log in to the [Zapier dashboard](https://zapier.com/app/home) and click **+ Create Zap**. Zapier can connect different applications, such as Formless and CleverTap.

<Image src="https://files.readme.io/81d24bf2bb62b05403da728cf54af63674995a31f21a25485fac5d5a980c24d4-image.png" alt="Create a Zap on Zapier Dashboard" align="center" caption="Create a Zap on Zapier Dashboard" border={true} />

2. Set up a Trigger so that the Zap runs whenever someone submits a new response:
   * Select *Formless* from the App section.
   * Select *New Response* as the Trigger Event.
   * Connect your Formless account.

<Image src="https://files.readme.io/fbcee2d3e913013487fbf3dca2392a9b9149f4a02b2e1944e6298b3b2aee5612-2025-09-23_00-23-25_1.gif" alt="Set up a Trigger" align="center" caption="Set up a Trigger" border={true} />

3. Select the form or survey to use as the trigger.

<Image src="https://files.readme.io/e58bb0dfd18ac21f204ac4b1f5ceae516e22917623df0dc896794b7c11d56967-image.png" alt="Form Trigger" align="center" width="50%" caption="Form Trigger" border={true} />

4. Click **Test Trigger** to confirm that Zapier pulls the most recent responses.

<Image src="https://files.readme.io/7f1fcbc477ca8568c5367ec4bd8e4ac12f1efaa3c2b5e63178658c54c51ca4a8-image.png" alt="Details of Pulled Records" align="center" width="50%" caption="Details of Pulled Records" border={true} />

5. Set up the Action that runs when the trigger fires, so that each submission updates a CleverTap profile:
   * Select *CleverTap* from the *App* dropdown.
   * Select *Create/Update User Profile* as the *Action Event*. This action creates a profile for a new submitter or updates the existing profile with the new information.
   * Connect your CleverTap account using the `Account ID` and `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).

<Image src="https://files.readme.io/14f6131374828e1e0a577c3b53741886618f1d7e2b1b2051c89d3178764b67b2-2025-09-23_00-28-43_1.gif" alt="Set up the Action" align="center" caption="Set up the Action" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, or vice versa.
</Callout>

6. Configure the Action. Map each Formless field to the CleverTap field that stores it, as shown in the following table. The mapping decides which profile CleverTap updates and which attributes it saves.

| CleverTap Field | Formless Field |
| --- | --- |
| Identity | Formless user ID, email, or any unique identifier |
| Object ID | Leave blank if Identity is provided |
| Creation Date | Submission timestamp |
| Profile Properties | Responses in JavaScript Object Notation (JSON) format (for example: `{"name": "Alex", "email": "alex@example.com", "feedback": "Great!"}`) |

7. Click **Continue**.
8. Click **Test Step** to test the Zap after you map the fields.

<Image src="https://files.readme.io/77c60c125de8493c4ecd4684395029090dbf3869d90eff9044fff10d3b40884a-image.png" alt="Test Zap" align="center" width="65%" caption="Test Zap" border={true} />

9. Click **Publish** to activate the Zap.
10. Publish the campaign that you created in [Configure Formless in CleverTap](#configure-formless-in-clevertap).

<Image src="https://files.readme.io/0abfa1b352bd7b07519fd224919cab04d26b93c8a78f91d1f52e25105c5c994b-image.png" alt="In-App Message" align="center" width="35%" caption="In-App Message" border={true} />

## Upload Event

Consider an example in which you want to track Formless survey submissions as events in CleverTap instead of updating user profiles. Every submission is then logged for analytics, segmentation, and campaign triggers.

1. Repeat steps 1 through 4 in [Create/Update User Profiles](#createupdate-user-profiles) to set up Formless as the trigger.
2. Set up the Action so that each submission is recorded as an event in CleverTap:
   * Select *CleverTap* from the *App* dropdown.
   * Select *Upload Event* as the *Action Event*.
   * Connect your CleverTap account using the `Account ID` and `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).

<Image src="https://files.readme.io/6a7b22641feede47f819c4c0c81e5f959b874244f9468327c688faf242016c44-2025-09-23_00-32-25_1.gif" alt="Set up the Action" align="center" caption="Set up the Action" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, and vice versa.
</Callout>

3. Configure the Action. Map each Formless field to the CleverTap field that stores it, as shown in the following table. The mapping decides which user each event belongs to and which details CleverTap logs.

| CleverTap Field | Formless Field |
| --- | --- |
| User ID | Formless user ID or email |
| Object ID | Leave blank if User ID is provided |
| Creation Date | Submission timestamp |
| Event Name | Choose a descriptive event name (for example: `"Feedback Submitted"` or `"Survey Completed"`) |
| Event Properties | Responses in JSON format (for example: `{"name": "Alex", "email": "alex@example.com", "score": "5"}`) |

4. Click **Continue**.
5. Click **Test Step** to validate that the event is sent successfully to CleverTap.
6. Click **Publish** to activate the Zap.
7. Publish the campaign that you created in [Configure Formless in CleverTap](#configure-formless-in-clevertap). Each submission is now logged as an event in CleverTap, enabling segmentation and automated Journeys.

# FAQs

### Q. Can I use both profile updates and events together?

Yes. You can set up multiple Zaps, such as one to update user profiles and another to upload events. This way, you can enrich CleverTap profiles with attributes and log submissions for analytics and campaign triggers.

### Q. Are submissions received before the Zap was published synced to CleverTap?

No. Zapier processes only new submissions received after the Zap is turned on. Earlier submissions remain available in Formless. Publish the Zap before you publish the campaign so that no early submission is missed.

## Next Steps

After setting up the integration, you can extend your use of Formless data in CleverTap in the following ways:

* Build Segments based on form-submission events or profile attributes to target specific sets of users.
* Create Journeys triggered by form-submission events to automate follow-up messaging.
