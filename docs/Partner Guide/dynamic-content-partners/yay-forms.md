---
title: Yay! Forms
excerpt: >-
  Understand how to capture form submissions using CleverTap integration with
  Yay! Forms.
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

[Yay! Forms](https://yayforms.com/) is a user-friendly online form builder that enables businesses to create customizable forms without writing code. With features like conditional logic, hidden fields, and Zapier integrations, Yay! Forms makes it easy to collect user responses and feed them into your marketing workflows. [Zapier](https://zapier.com/) is an automation platform that moves data between apps. A Zap is a single automated workflow in Zapier that starts with a trigger and then runs an action.

By integrating Yay! Forms with CleverTap through Zapier, businesses can:

* **Collect Responses Seamlessly**: Embed forms inside CleverTap campaigns (In-App Messages, Emails, or Web Popups) and capture user data in real time.
* **Personalize Campaigns**: Pass identifiers, such as email or identity, via hidden fields or URL parameters to ensure accurate response mapping.
* **Trigger Automated Workflows**: Forward responses as CleverTap events or update user profiles to segment users and deliver personalized follow-up campaigns.

The integration has two parts:

* **Embed the form in a CleverTap campaign:** Display the Yay! Forms inside a CleverTap In-App, Email, or Web Popup campaign. Users can then submit responses without leaving the app.
* **Sync submissions to CleverTap through Zapier:** Use a Zap to forward every submission to CleverTap in real time. Each submission arrives as a user profile update or as an event.

<Callout icon="📘" theme="info">
#### Before You Begin

Complete your Yay! Forms account setup by referring to the [Yay! Forms Help Center](https://yayforms.com/help) before starting this integration.
</Callout>

This document covers the following:

* [Prerequisites for Integration](#prerequisites-for-integration)
* [Set Up Yay! Forms for Integration](#set-up-yay-forms-for-integration)
* [Configure Yay! Forms in CleverTap](#configure-yay-forms-in-clevertap)
* [Sync Yay! Forms Submissions to CleverTap](#sync-yay-forms-submissions-to-clevertap)
* [FAQs](#faqs)
* [Next Steps](#next-steps)

# Prerequisites for Integration

Before setting up the integration, make sure you have the following accounts and access.

* Access to your *Yay! Forms* account.
* Access to an active *Zapier* account.
* A CleverTap account with a valid `Account ID` and `Passcode`. Zapier needs both values to connect to your CleverTap account and send data through the CleverTap Application Programming Interface (API). To create a passcode, refer to [Create Account Passcode](https://developer.clevertap.com/docs/authentication#create-account-passcode).
* Permission to create In-App, Email, or Web Popup campaigns in CleverTap.

# Set Up Yay! Forms for Integration

The following steps walk you through creating a survey form in Yay! Forms that capture user input, such as contact details, feedback, or preferences. You then copy the HTML code that displays this form inside a CleverTap campaign.

1. Log in to your *Yay! Forms dashboard* and create a survey. For this example, create a simple rating form.
2. Save the form.
3. When the form is ready, go to the *Share* tab.
4. Under *Hidden Fields*, add the parameters you want to capture (for example, `email`).

<Image src="https://files.readme.io/0eb6c8ec1307085f9f7e774b45e7f8260d70d52537b163339bc9c13c6b380605-f07bc68a-915e-4304-9efa-a10630bd008c.png" alt="Create survey" align="center" caption="Create Survey" border={true} />

5. Copy the *HTML code* snippet. You use it to display the form inside a CleverTap campaign.

# Configure Yay! Forms in CleverTap

A CleverTap campaign displays your survey so that users can submit responses without leaving the app. The following steps embed the form in a campaign.

1. In the CleverTap dashboard, create a new [In-App Message](doc:create-message-in-app) campaign. You can also use [Email](doc:create-message-email) or [Web Popups](doc:create-message-web-popup) that support HyperText Markup Language (HTML).
2. In the *What* section, select a **Custom HTML Template** such as the *Interstitial* template.

<Image src="https://files.readme.io/bba3ad2b5f24447d2d31901ac4b17efe32de2cadc35424f7d8ad323841e5869f-image.png" alt="Custom HTML Templates" align="center" caption="Custom HTML Templates" border={true} />

3. Replace the existing code inside the *Custom HTML* section with the snippet from step 5 of [Set Up Yay! Forms for Integration](#set-up-yay-forms-for-integration).
4. Assign the value of the parameter `email` as `{{ Profile.Email | default: "test@gmail.com" }}`. For example:

```html
<iframe 
 src="https://yayforms.link/9KoVjV4?email={{ Profile.Email | default: "test@gmail.com" }}" 
 width="100%" 
 height="600" 
 frameborder="0">
</iframe>
```

5. Click **Preview & Test** to verify that the form renders correctly.

<Image src="https://files.readme.io/e99a5c6e7f02011691b5238b8bc1103d5d261de1e8d817a7c2f0b2bcc5921ee0-image.png" alt="Preview and Test" align="center" caption="Preview & Test" border={true} />

<Callout icon="🚧" theme="warn">
  #### Publish the Campaign after the Zap

  Publish the campaign only after you configure the [Create/Update User Profiles](#createupdate-user-profiles) or [Upload Event](#upload-event) Zap.
</Callout>

6. Publish the campaign after you complete the Zap setup in [Sync Yay! Forms Submissions to CleverTap](#sync-yay-forms-submissions-to-clevertap).

# Sync Yay! Forms Submissions to CleverTap

Zapier acts as the automation bridge between Yay! Forms and CleverTap. Whenever a user submits a survey response, Zapier captures the submission and forwards the data to CleverTap in real time. With this setup, businesses can:

* **Enrich or create user profiles** in CleverTap with the submitted attributes.
* **Track each submission as an event** for segmentation, analytics, and automated engagement campaigns.

The integration supports two options, depending on your use case:

* [Create/Update User Profiles](#createupdate-user-profiles)
* [Upload Event](#upload-event)

## Create/Update User Profiles

Consider an example where you want to sync details captured in Yay! Forms with CleverTap to drive personalized engagement. Each new submission then updates the user's profile in CleverTap in real time.

1. Log in to the [Zapier dashboard](https://zapier.com/app/home) and click **+ Create Zap**. Zapier can connect different applications, such as Yay! Forms.


<Image src="https://files.readme.io/830b60a9c8f926bca524bfae5fa8a9aa021dad3d7e712f438b95c0486994e000-image.png" alt="Create a Zap on Zapier Dashboard" align="center" caption="Create a Zap on the Zapier Dashboard" border={true} />

2. Set up a Trigger so that the Zap runs whenever someone submits a new response:
   * Select *Yay! Forms* from the App section. This starts the Zap when a trigger event occurs on Yay! Forms.
   * Select *Trigger Event* from the dropdown list, and then select *New Response* for this use case.
   * Select *Account* and sign in using your Yay! Forms account credentials.

<Image src="https://files.readme.io/7ed73f7b9d1f2f8b4ffe81cc4d8cf11e4975f5f7868638f127687b4a6cc34edb-2025-09-07_02-49-50_1.gif" alt="Set Up Trigger Event" align="center" caption="Set Up Trigger Event" border={true} />

3. Click **Test Trigger**. This makes sure that the correct account is connected and the trigger is set up correctly. After you test the trigger, Zapier displays a sample of the most recent form responses.

<Image src="https://files.readme.io/970962d65cfbf45812e450bbe826cc944ba688b230502ab7576bc7eff51f3a91-14fd61e6-427e-4537-afa3-0bb0bc4a5811.png" alt="Details of Pulled Records" align="center" width="75%" caption="Details of Pulled Records" border={true} />

4. Click **Continue with selected record**.
5. Set up the Action that runs whenever the trigger fires, so that each submission updates a CleverTap profile:
   * Select _CleverTap_ from the _App_ dropdown.
   * Select _Create/Update User Profile_ from the _Action event_ dropdown. This action creates a profile for a new submitter or updates the existing profile with the new information.
   * Select _Account_ to connect to CleverTap. The Zapier window opens. Enter the `Account ID` and the `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).
   * Click **Continue** after you connect your account.

<Image src="https://files.readme.io/dbaf9bcddeb7c69667c29b473dca07d5de3423053643231f54334958120ed03e-2025-09-07_02-59-41_1.gif" alt="Select the Action for Zap" align="center" caption="Select the Action for Zap" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, and vice versa.
</Callout>

6. Configure the Action. Map each Yay! Forms field to the CleverTap field that stores it, as shown in the following table. The mapping decides which profile CleverTap updates and which attributes it saves.

| CleverTap Field | Yay! Forms Field |
| --- | --- |
| Identity | Email or unique identifier from hidden fields |
| Object ID | Leave blank if Identity is provided |
| Creation Date | Submission timestamp |
| Profile Properties | Form responses in JavaScript Object Notation (JSON) format (for example: `{"name": "Alex", "email": "alex@example.com", "rating": 5}`) |

7. Click **Continue**.
8. Click **Test Step** to test the Zap after you map the fields.

<Image src="https://files.readme.io/577d4059c2ab5d94ca101e57af0a211d283959fcc408efefc45c7170276d69f3-image.png" alt="Test Zap" align="center" width="75%" caption="Test Zap" border={true} />

9. Click **Publish** to activate the Zap.
10. Publish the campaign that you created in [Configure Yay! Forms in CleverTap](#configure-yay-forms-in-clevertap). Users now receive an In-App message campaign as shown in the following image. Their responses reach CleverTap through Zapier.

<Image src="https://files.readme.io/79603fe7c956e3ee9802cd0adacc84ed7d048a717063199d7a9fd4c4812192ab-12756bd1-6c5b-4c53-bc18-7618dc8f1900.png" alt="In-app message" align="center" width="50%" caption="In-App Message" border={true} />

## Upload Event

Consider an example where you want to track survey submissions as events in CleverTap rather than updating user profiles. Every submission is then logged for analytics and segmentation.

1. Follow steps 1 through 4 in [Create/Update User Profiles](#createupdate-user-profiles) to set up Yay! Forms as the trigger.
2. Set up the Action that runs whenever the trigger fires, so that each submission is logged as a CleverTap event:
   * Select _CleverTap_ from the _App_ dropdown.
   * Select _Upload Event_ from the _Action event_ dropdown.
   * Select _Account_ to connect to CleverTap. The Zapier window opens. Enter the `Account ID` and the `Passcode` that you created in [Prerequisites for Integration](#prerequisites-for-integration).
   * Click **Continue** after you connect your account.

<Image src="https://files.readme.io/9f6f3a486286dfa35e969e2a3e9efe5a765eb415cfc94187dd6acccbf74c5193-2025-09-07_02-59-41_1.gif" alt="Select the Action for Zap" align="center" caption="Select the Action for Zap" border={true} />

<Callout icon="🚧" theme="warn">
#### Mapping Identity and Object ID

You can keep the Identity field blank if you provide an Object ID, and vice versa.
</Callout>

3. Configure the Action. Map each Yay! Forms field to the CleverTap field that stores it, as shown in the following table. The mapping decides which user each event belongs to and which details CleverTap logs.

| CleverTap Field | Yay! Forms Field |
| --- | --- |
| User ID | Email or unique identifier from hidden fields |
| Object ID | Leave blank if User ID is provided |
| Creation Date | Submission timestamp |
| Event Name | Choose a descriptive event name (for example: `"Feedback Submitted"` or `"Rating Captured"`) |
| Event Properties | Responses in JSON format (for example: `{"rating": 5, "comment": "Great app!"}`) |

4. Click **Continue**.
5. Click **Test Step** to test the Zap after you map the fields.
6. Click **Publish** to activate the Zap.
7. Publish the campaign that you created in [Configure Yay! Forms in CleverTap](#configure-yay-forms-in-clevertap). Each submission is now logged as an event in CleverTap.

# FAQs

### Q. Can I update profiles instead of uploading events?

Yes. Depending on your use case, you can select either **Create/Update User Profile** or **Upload Event** as the action in Zapier. This gives you the flexibility to update CleverTap user attributes or log submissions as events.

### Q. Are submissions received before the Zap was published synced to CleverTap?

No. Zapier processes only new submissions received after the Zap is turned on. Earlier submissions remain available in Yay! Forms. Publish the Zap before you publish the campaign so that no early submission is missed.

## Next Steps

After setting up the integration, you can extend your use of Yay! Forms data in CleverTap in the following ways:

* Build Segments based on form submission events or profile attributes to target specific user sets.
* Create Journeys triggered by form-submission events to automate follow-up messaging.
