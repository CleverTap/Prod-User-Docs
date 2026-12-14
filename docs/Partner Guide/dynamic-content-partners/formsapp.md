---
title: forms.app
excerpt: >-
  Understand how to capture form submissions using CleverTap integration with
  forms.app.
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

[forms.app](https://forms.app/) is an intuitive online form builder that enables businesses to create customizable forms, surveys, and quizzes without coding. It supports hidden fields, conditional logic, and Zapier integrations, making it a powerful tool to capture actionable data. Forms can be embedded through an iframe or shared through links, enabling seamless integration into marketing campaigns. [Zapier](https://zapier.com/) is an automation platform that moves data between apps. A Zap is a single automated workflow in Zapier that starts with a trigger and then runs an action.

By integrating forms.app with CleverTap through Zapier, businesses can:

* **Collect Data Seamlessly**: Embed forms inside CleverTap campaigns (In-App, Email, or Web Popups) and capture user responses in real time.
* **Personalize Experiences**: Pass hidden parameters such as email or identity from CleverTap to tie responses back to user profiles.
* **Trigger Automated Workflows**: Log form submissions as events or update profiles in CleverTap to power segmentation and personalized campaigns.

The integration has two parts:

* **Embed the form in a CleverTap campaign:** Display the forms.app form inside a CleverTap In-App, Email, or Web Popup campaign. Users can then submit responses without leaving the app.
* **Sync submissions to CleverTap through Zapier:** Use a Zap to forward every submission to CleverTap in real time. Each submission arrives as a user profile update or as an event.

This document covers the following:

* [Prerequisites for Integration](#prerequisites-for-integration)
* [Set Up forms.app for Integration](#set-up-formsapp-for-integration)
* [Configure forms.app in CleverTap](#configure-formsapp-in-clevertap)
* [Sync forms.app Submissions to CleverTap](#sync-formsapp-submissions-to-clevertap)
* [FAQs](#faqs)
* [Next Steps](#next-steps)

# Prerequisites for Integration

Before setting up the integration, make sure you have the following accounts and access.

* Access to your *forms.app* account.
* Access to an active *Zapier* account.
* A CleverTap account with a valid `Account ID`, `Passcode`, and `Region`. Zapier needs these values to connect to your CleverTap account and send data through the CleverTap Application Programming Interface (API). To create a passcode, refer to [Create Account Passcode](https://developer.clevertap.com/docs/authentication#create-account-passcode).
* Permission to create In-App, Email, or Web Popup campaigns in CleverTap.

# Set Up forms.app for Integration

The following example captures a user rating and links the response to the user's CleverTap profile. You create a ratings form with a hidden email field, and then copy the form URL that carries the email.

1. Log in to your *forms.app dashboard* and create a simple ratings form to gather feedback about the user experience.
2. Add an *Email field*.
3. In the field settings, enable both *Get values from URL* and *Hidden Field*. This captures the user email through URL parameters.

<Image src="https://files.readme.io/c84c4af512b4795da40e6547ee04ddab301ade218689cd1820bb98b419d0474c-image.png" alt="Create Rating Form" align="center" caption="Create Rating Form" border={true} />

4. Copy the form URL under the *Get values from URL* option.

# Configure forms.app in CleverTap

A CleverTap campaign displays your forms.app form so that users can submit responses without leaving the app. The following steps embed the form in a campaign.

1. In the CleverTap dashboard, create a new [In-App Message](doc:create-message-in-app) campaign. You can also use [Email](doc:create-message-email) or [Web Popups](doc:create-message-web-popup) that support HyperText Markup Language (HTML).
2. In the *What* section, select a **Custom HTML Template** such as the *Interstitial* template.

<Image src="https://files.readme.io/bba3ad2b5f24447d2d31901ac4b17efe32de2cadc35424f7d8ad323841e5869f-image.png" alt="Custom HTML Templates" align="center" caption="Custom HTML Templates" border={true} />

3. Replace the code in the *Custom HTML* section with the URL snippet from step 4 of [Set Up forms.app for Integration](#set-up-formsapp-for-integration). In the following example, [Liquid tags](https://docs.clevertap.com/docs/liquid-tags) pass the email parameter from the CleverTap user profile to the form.

```html
<iframe 
 id="" 
 allowtransparency="true" 
 allowfullscreen="true" 
 allow="geolocation" 
 src="https://show.forms.app/form/68876c6dc2528d0002e54960#68876c32198cc1cb56bfefbf={{ Profile.Email | default: \"test@gmail.com\" }}" 
 frameborder="0" 
 style="width: 100vw; min-width:100%; height:600px; border:none;">
</iframe>
```

4. Click **Preview & Test** to verify that the form renders correctly.

<Image src="https://files.readme.io/23466c8a1cbfdf08b18ae6c858e0855db9b44954d4b35926b38d5387df25944d-19bdf2ad-0c92-4c32-bfde-6e4508a356e6.png" alt="Preview and Test" align="center" caption="Preview and Test" border={true} />

<Callout icon="🚧" theme="warn">
#### Publish the Campaign After the Zap

Publish the campaign only after you configure the [Create/Update User Profiles](#createupdate-user-profiles) or [Upload Event](#upload-event) Zap.
</Callout>

5. Publish the campaign after you complete the Zap setup in [Sync forms.app Submissions to CleverTap](#sync-formsapp-submissions-to-clevertap).

# Sync forms.app Submissions to CleverTap

Zapier acts as the automation bridge between forms.app and CleverTap. Whenever a user submits a survey response, Zapier captures the submission and forwards the data to CleverTap in real time. With this setup, you can:

* **Enrich or create user profiles** in CleverTap with the submitted attributes.
* **Track each submission as an event** for segmentation, analytics, and automated engagement campaigns.

The integration supports two options, depending on your use case:

* [Create/Update User Profiles](#createupdate-user-profiles)
* [Upload Event](#upload-event)

## Create/Update User Profiles

Consider an example where you want to sync details captured in forms.app with CleverTap to drive personalized engagement. Each new submission then updates the user's profile in CleverTap in real time.

1. Log in to the [Zapier dashboard](https://zapier.com/app/home) and click **+ Create Zap**. Zapier can connect different applications, such as forms.app.

<Image src="https://files.readme.io/830b60a9c8f926bca524bfae5fa8a9aa021dad3d7e712f438b95c0486994e000-image.png" alt="Create a Zap on Zapier Dashboard" align="center" caption="Create a Zap on Zapier Dashboard" border={true} />

2. Set up a Trigger so that the Zap runs whenever someone submits a new response:
   * Select *forms.app* from the App section. This starts the Zap when a trigger event occurs on forms.app.
   * Select *Trigger Event* from the dropdown list, and then select *New Form Submission* for this use case.
   * Select *Account* and sign in using your forms.app account credentials.

<Image src="https://files.readme.io/9bb4b5f4edf15d70f19d037733865c4674c862db68659a2d81cdd5e52cf30b70-2025-09-18_13-44-00_1.gif" alt="Set Up Trigger Event" align="center" caption="Set Up Trigger Event" border={true} />

3. Select the form or survey to use as the trigger.

<Image src="https://files.readme.io/3ae875e7b00dc64e27c3e87e25450f4b8f7a5e93346998e663bd77f63f6407b4-image.png" alt="Form Trigger" align="center" caption="Form Trigger" border={true} />

4. Click **Test Trigger**. This makes sure that the correct account is connected and the trigger is set up correctly. After you test the trigger, Zapier displays a sample of the most recent form responses.

<Image src="https://files.readme.io/5fd2aeff0817072b4bcb33205e23b4b63056e98ed44c6b7e24d7194b5b6bb445-429aaa45-1d98-4334-8c68-1ad766164de2.png" alt="Details of Pulled Records" align="center" width="65%" caption="Details of Pulled Records" border={true} />

5. Click **Continue with selected record**.
6. Set up the Action that runs whenever the trigger fires, so that each submission updates a CleverTap profile:
   * Select *CleverTap* from the *App* dropdown.
   * Select *Create/Update User Profile* from the *Action event* dropdown. This action creates a profile for a new submitter or updates the existing profile with the new information.
   * Select *Account* to connect the CleverTap account. The Zapier window opens. Enter the `Account ID`, the `Passcode`, and the `Region` from [Prerequisites for Integration](#prerequisites-for-integration).
   * Click **Continue** after you connect your account.

<Image src="https://files.readme.io/8869e2a1cbf9c0aebdb7b8eccfa5dc3171f093862ffb29535208ae368700faad-2025-09-18_13-49-02_1.gif" alt="Select the Action for Zap" align="center" caption="Select the Action for Zap" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, and vice versa.
</Callout>

7. Configure the Action. Map each forms.app field to the CleverTap field that stores it, as shown in the following table. The mapping decides which profile CleverTap updates and which attributes it saves.

| CleverTap Field | forms.app Field |
| --- | --- |
| Identity | Email or unique identifier from hidden fields |
| Object ID | Leave blank if Identity is provided |
| Creation Date | Submission timestamp |
| Profile Properties | Form responses in JavaScript Object Notation (JSON) format (for example: `{"name": "Alex", "email": "alex@example.com", "rating": 5}`) |

8. Click **Continue**.
9. Click **Test Step** to test the Zap after you map the fields.

<Image src="https://files.readme.io/577d4059c2ab5d94ca101e57af0a211d283959fcc408efefc45c7170276d69f3-image.png" alt="Test Zap" align="center" width="75%" caption="Test Zap" border={true} />

10. Click **Publish** to activate the Zap.
11. Publish the campaign that you created in [Configure forms.app in CleverTap](#configure-formsapp-in-clevertap). Users now receive an In-App message campaign as shown in the following image. Their responses reach CleverTap through Zapier.

<Image src="https://files.readme.io/69465862d2b58eda3bedc10e930c257b0a64ca09eb421430461e1ebf8bc847b4-604c3b5b-fb10-43b8-9aba-50286ce9ca95.png" alt="In-app message" align="center" width="35%" caption="In-App Message" border={true} />

## Upload Event

Consider an example in which you want to track survey submissions as events in CleverTap instead of updating user profiles. Every submission is then logged for analytics and segmentation.

1. Follow steps 1 through 4 in [Create/Update User Profiles](#createupdate-user-profiles) to set up forms.app as the trigger.
2. Set up the Action that runs whenever the trigger fires, so that each submission is logged as a CleverTap event:
   * Select *CleverTap* from the *App* dropdown.
   * Select *Upload Event* from the *Action event* dropdown.
   * Select *Account* to connect the CleverTap account. The Zapier window opens. Enter the `Account ID`, the `Passcode`, and the `Region` from [Prerequisites for Integration](#prerequisites-for-integration).
   * Click **Continue** after you connect your account.

<Image src="https://files.readme.io/6f055e87bf0dccdad506a64ef384f41daa95d924037889f5ad8273d4639170b6-2025-09-18_13-51-16_1.gif" alt="Select the Action for Zap" align="center" caption="Select the Action for Zap" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, and vice versa.
</Callout>

3. Configure the Action. Map each forms.app field to the CleverTap field that stores it, as shown in the following table. The mapping decides which user each event belongs to and which details CleverTap logs.

| CleverTap Field | forms.app Field |
| --- | --- |
| User ID | Email or unique identifier from hidden fields |
| Object ID | Leave blank if User ID is provided |
| Creation Date | Submission timestamp |
| Event Name | Choose a descriptive event name (for example: `"Feedback Submitted"` or `"Rating Captured"`) |
| Event Properties | Responses in JSON format (for example: `{"rating": 5, "comment": "Great app!"}`) |

4. Click **Continue**.
5. Click **Test Step** to test the Zap after you map the fields.
6. Click **Publish** to activate the Zap.
7. Publish the campaign that you created in [Configure forms.app in CleverTap](#configure-formsapp-in-clevertap). Each submission is now logged as an event in CleverTap.

<Image src="https://files.readme.io/16443ad907e1f3f0668d1b40fac6a0dd0795ea876a80ef28f360f842286062c3-image.png" alt="Verify Event Tracking in CleverTap" align="center" caption="Verify Event Tracking in CleverTap" border={true} />

# FAQs

### Q. Can I update profiles instead of uploading events?

Yes. Depending on your use case, you can choose either **Create/Update User Profile** or **Upload Event** as the action in Zapier. This gives you the flexibility to update CleverTap user attributes or log submissions as events.

### Q. Are submissions received before the Zap was published synced to CleverTap?

No. Zapier processes only new submissions received after the Zap is turned on. Earlier submissions remain available in forms.app. Publish the Zap before you publish the campaign so that no early submission is missed.

## Next Steps

After setting up the integration, you can extend your use of forms.app data in CleverTap in the following ways:

* Build Segments based on form-submission events or profile attributes to target specific sets of users.
* Create Journeys triggered by form-submission events to automate follow-up messaging.
