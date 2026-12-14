---
title: Jotform
excerpt: >-
  Understand how to capture form submissions using CleverTap integration with
  Jotform.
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

[Jotform](https://www.jotform.com/) is a versatile online form builder that helps businesses collect user data, leads, feedback, and documents. [Zapier](https://zapier.com/) is an automation platform that moves data between apps. A Zap is a single automated workflow in Zapier that starts with a trigger and then runs an action. By integrating Jotform with CleverTap through Zapier, businesses can:

* **Sync User Data Automatically**: Send Jotform submissions to CleverTap without manual intervention.
* **Update or Create Profiles Instantly**: Keep user information such as name, email, and preferences up to date.
* **Trigger Automated Campaigns**: Start CleverTap Journeys in response to form submissions or document signings.
* **Enhance Targeting and Personalization**: Enrich CleverTap profiles with form data for better segmentation.

This allows marketers to update user profiles, log events, and trigger personalized engagement campaigns in real time.

The integration has a required part and an optional part:

* **Sync submissions to CleverTap through Zapier (Required):** Create a Jotform form and use a Zap to forward every submission to CleverTap in real time.
* **Embed the form in a CleverTap campaign (Optional):** Display the Jotform form inside a CleverTap In-App or Web Popup campaign. Users can submit it without leaving your app or site.

<Callout icon="📘" theme="info">
  #### Support for Integration

  This integration is managed and continuously improved by Jotform. The CleverTap and Jotform integration has undergone stringent testing to ensure that it works as expected. For any questions or issues, contact Jotform for support and resolution.
</Callout>

This document covers the following:

* [Prerequisites for Integration](#prerequisites-for-integration)
* [Set Up Jotform for Integration](#set-up-jotform-for-integration)
* [Sync Jotform Submissions to CleverTap](#sync-jotform-submissions-to-clevertap)
* [Configure Jotform in CleverTap](#configure-jotform-in-clevertap)
* [FAQs](#faqs)
* [Next Steps](#next-steps)

# Prerequisites for Integration

Before setting up the integration, ensure the following accounts and access are available.

* Access to your *Jotform* account.
* Access to an active *Zapier* account.
* A CleverTap account with a valid `Account ID` and `Passcode`. CleverTap requires both values as request headers on every Application Programming Interface (API) call, so Zapier needs them to connect to your account. To create a passcode, refer to [Create Account Passcode](https://developer.clevertap.com/docs/authentication#create-account-passcode).
* Permission to create In-App or Web Popup campaigns in CleverTap (required only to embed the form in a campaign).

# Set Up Jotform for Integration

The following steps walk you through creating an onboarding form in Jotform that captures *Name*, *Email*, and *Preferences*. Each submission of this form is the data that Zapier later sends to CleverTap.

1. Log in to your *Jotform dashboard*.
2. Click **+ Create Form**.
3. Select a form type, such as *Start From Scratch* or *Use Template*.
4. Customize your form fields as needed.
5. Click **Publish** to make the form live. A published form can receive submissions, which is what the Zap in the next section listens for.

<Image src="https://files.readme.io/190399e6cc6b7a01c2bf5927a8d51d2dc5773a9f3e14ed0976bd32a37c98f52d-Screen_Recording_2025-07-14_at_2.18.45_PM_1.gif" alt="Create a Form in Jotform" align="center" caption="Create a Form in Jotform" border={true} />

# Sync Jotform Submissions to CleverTap

Zapier acts as the automation bridge between Jotform and CleverTap. Whenever a user submits a form or signs a document, Zapier captures the submission and forwards it to CleverTap. This helps automate user management and campaign triggers.

## Create a Zap in Zapier

Connecting Jotform to CleverTap requires a two-part Zap. The Jotform trigger detects each new submission. The CleverTap action writes the data to a user profile.

1. Log in to the [Zapier dashboard](https://zapier.com/app/home) and click **+ Create Zap**.
2. Set up the Trigger:
   * Select *Jotform* as the Trigger App.
   * Select *New Submission* as the Trigger Event.
   * Connect your Jotform account and follow the on-screen instructions to authenticate.
   * Select the form you created in [Set Up Jotform for Integration](#set-up-jotform-for-integration). The Zap listens for submissions of this form only.

<Image src="https://files.readme.io/4f6b2ccf174a3a0b5055c327c2232c899295ce7f99d21420433c42e8825d9ca3-2025-10-06_11-02-45_1.gif" alt="Set up the Jotform Trigger" align="center" caption="Set Up Jotform Trigger" border={true} />

3. Click **Test Trigger**. This ensures that the correct account is connected and the trigger is set up correctly. After you test the trigger, Zapier fetches the most recent responses of the form.
4. Set up the Action:
   * Select _CleverTap_ as the Action App.
   * Select _Create/Update User Profile_ from the **Action event** dropdown. This action creates a profile for a new submitter or updates the existing profile with the new information.
   * Select _Account_ to connect to CleverTap. The Zapier window opens. Enter the `Account ID` and the `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).
5. Click **Continue** after you successfully connect your account.

<Image src="https://files.readme.io/f0cf2f86c09089d9993dd29b8ca95ff5c2fff6f8e467dfccf3a2733f40ff5bca-2025-10-05_12-26-06_1.gif" alt="Select the Action for Zap" align="center" caption="Select Action for Zap" border={true} />

6. Configure the Action. Map each Jotform field to the CleverTap field that stores it, as shown in the following table. The mapping decides which profile CleverTap updates and which attributes it saves.

<Callout icon="📘" theme="info">
  #### Mapping Identity and Object ID

  You can keep the Identity field blank if you provide an Object ID, or vice versa.
</Callout>

| CleverTap Field | Jotform Field |
| --- | --- |
| Identity | Jotform user ID, email, or any unique identifier |
| Object ID | Leave blank if Identity is provided |
| Creation Date | Form submission timestamp |
| Profile Properties | Responses in JavaScript Object Notation (JSON) format (for example: `{"name": "Alex", "email": "alex@example.com", "preferences": "Product updates"}`) |

7. Click **Continue**.
8. Click **Test Step** to test the Zap after you map the fields.
9. Click **Publish Zap** to activate the workflow. Every new form submission now creates or updates the corresponding user profile in CleverTap. You can confirm the result on the profile in the CleverTap dashboard.

<Image src="https://files.readme.io/636844348adc7589790c52e54183e37b00157fdc1ab5d2ee1ea7a07c1252013e-image.png" alt="Verify User Profile in CleverTap" align="center" width="75%" caption="Verify User Profile in CleverTap" border={true} />

## Upload Event

Consider an example in which you want to track form submissions as events in CleverTap instead of updating user profiles. Every submission is then logged for analytics and segmentation.

1. Follow steps 1 through 3 in [Create a Zap in Zapier](#create-a-zap-in-zapier) to set up Jotform as the trigger.
2. Set up the Action:
   * Select _CleverTap_ as the Action App.
   * Select _Upload Event_ from the **Action event** dropdown. This action logs each submission as an event in CleverTap.
   * Select _Account_ to connect to CleverTap. The Zapier window opens. Enter the `Account ID` and the `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).
3. Click **Continue** after you successfully connect your account.
4. Configure the Action. Map each Jotform field to the CleverTap field that stores it, as shown in the following table. The mapping decides which user each event belongs to and which details CleverTap logs.

| CleverTap Field | Jotform Field |
| --- | --- |
| User ID | Jotform user ID, email, or any unique identifier |
| Event Name | Descriptive event name, such as "Form Submitted" or "Survey Completed" |
| Creation Date | Form submission timestamp |
| Event Properties | Responses in JSON format (for example: `{"name": "Alex", "preferences": "Product updates"}`) |

5. Click **Continue**.
6. Click **Test Step** to test the Zap after you map the fields.
7. Click **Publish Zap** to activate the workflow. Every new form submission now appears in CleverTap as an event. You can use these events for analytics, segmentation, and campaign targeting.

# Configure Jotform in CleverTap

Businesses can display Jotform forms inside CleverTap **In-App** or **Web Popup** campaigns. To do so, use Custom HyperText Markup Language (HTML) templates, which accept an embed code to display the form within the campaign.

<Callout icon="📘" theme="info">
  #### Optional Step

  This section is optional. Complete it only if you want to display the Jotform form inside a CleverTap campaign. The Zapier sync in [Sync Jotform Submissions to CleverTap](#sync-jotform-submissions-to-clevertap) works independently of this step.
</Callout>

1. Copy the URL or embed code from your Jotform dashboard after you create and publish the form. For more information, refer to [Set Up Jotform for Integration](#set-up-jotform-for-integration).
2. In the CleverTap dashboard, create a new [In-App Message](/docs/create-message-in-app) campaign that supports HTML.
3. In the *What* section, select a **Custom HTML Template** such as *Blank Template*.
4. Replace the content with your Jotform embed code. The `src` value is the URL of your form. The value in the following example is a sample, so replace it with your own.

```html
<iframe
src="https://form.jotform.com/251941814280456"
width="100%"
height="800"
frameborder="0"
style="border:none;"
allowfullscreen>
</iframe>
```

5. Click **Preview and Test** to verify that the form renders correctly within the campaign.

<Callout icon="📘" theme="info">
  #### Publish the Zap Before the Campaign

  Zapier forwards only the submissions that users make after the Zap is published. Publish the Zap before you publish this campaign so that no early submission is missed.
</Callout>

6. Publish the campaign to display the form to users. Users can now enter data by using this form, and each submission reaches CleverTap through the Zap.

<Image src="https://files.readme.io/e7acef3170b249d289806b962ab5da4b411e8eb4864bb94ac219a1e6f939c7e5-image.png" alt="Embed Jotform in CleverTap Campaign" align="center" caption="Embed Jotform in CleverTap Campaign" border={true} />

# FAQs

### Q. Can I log form submissions as events instead of updating profiles?

Yes. Instead of *Create/Update User Profile*, use the *Upload Event* action in the Zapier Action step. Zapier then logs each Jotform submission as an event in CleverTap (for example: `Form Submitted`, `Survey Completed`). For the steps, refer to [Upload Event](#upload-event).

### Q. Can I use Jotform responses to trigger CleverTap Journeys?

Yes. After Jotform data reaches CleverTap, you can use **Events** or **User Properties** as entry triggers in your CleverTap Journeys for targeted automation.

### Q. Do I need to embed the Jotform form in a CleverTap campaign?

No. Embedding the form in a campaign is optional. The Zapier sync works for any submission of the Jotform form that you select in the Zap trigger.

### Q. Are submissions received before the Zap was published synced to CleverTap?

No. Zapier processes only new submissions received after the Zap is turned on. Earlier submissions remain available in Jotform.

# Next Steps

After setting up the integration, you can extend your use of Jotform data in CleverTap in the following ways:

* Build Segments based on form submission events or profile attributes to target specific user sets.
* Create Journeys triggered by form-submission events to automate follow-up messaging.
