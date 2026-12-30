---
title: Authentication Templates
deprecated: false
hidden: true
metadata:
  robots: index
---
# Overview

Authentication templates deliver a one-time verification code that confirms a user's identity. Use them during login, account recovery, or a sensitive transaction. For example, a login verification message must contain a one-time passcode.

<Callout icon="📘" theme="info">
  ### Availability

  Authentication templates are available only for WhatsApp Direct accounts. Template creation for external providers occurs in their WhatsApp provider's dashboard.
</Callout>

This document covers the following:

- [Components](#components)
- [Delivery Methods](#delivery-methods)
- [Create an Authentication Template](#create-an-authentication-template)

## Components

Authentication templates include the following components:

- **Body:** The verification code message delivered to the user. The message format is fixed: `{{1}} is your verification code.`
- **Security Recommendation:** Optional. Appends "For your security, do not share this code." to the message body.
- **Code Expiry Time:** Optional. Appends "Expires in {{}} minutes." to the message body. After the code expires, the autofill button is disabled.
- **CTA Button:** Determined by the delivery method selected. Displays as an autofill prompt or a copy-code button.

## Use Cases

Use cases for Authentication templates include the following:

- **Login Verification:** "{{1}} is your verification code. For your security, do not share this code."
- **Account Recovery:** "{{1}} is your verification code to reset your password. This code expires in {{2}} minutes."
- **Transaction Verification:** "{{1}} is your verification code to confirm this transaction. Do not share this code with anyone."

## Delivery Methods

WhatsApp supports three ways for a user to use the verification code from an Authentication template. For more details on how each method works, refer to [Meta's Authentication template documentation](https://developers.facebook.com/docs/whatsapp/business-management-api/authentication-templates).

- **Zero-tap auto-fill:** The verification code is filled in automatically with no action needed from the user. Requires app setup.

  > _Example: "292873 is your verification code."_
  > The code fills into the app silently, the user sees no prompt and takes no action.

- **One-tap auto-fill:** Displays a prompt asking the user to confirm. The code fills in when they tap the **Autofill** button. Requires app setup.

  > _Example: "292873 is your verification code. For your security, do not share this code. Expires in 10 minutes."_
  > An **Autofill** button appears below the message. The user taps it once to confirm, and the code fills into the app.

- **Copy code:** Displays a **Copy code** button. The user taps it to copy the verification code to their clipboard, then pastes it manually into the app. Does not require app setup.

  > _Example: "292873 is your verification code. For your security, do not share this code. Expires in 10 minutes."_
  > A **Copy code** button appears below the message. The user taps it, switches to the app, and pastes the code manually.

## Create an Authentication Template

To create an Authentication template in CleverTap, follow these steps:

1. Navigate to _Content Manager > Templates > WhatsApp_.
2. Select the required WABA account from the dropdown at the top of the page.

3. Click **Create Template**.
   <Image src="https://files.readme.io/434eb982164668c3c45f224b5d45785862b3263704bd8ceeaa6eebcb6e174221-whatsapp_template_cms.png" alt="WhatsApp templates list in Content Manager with the Create Template button" align="center" caption="Create WhatsApp Template - Content Manager" border={true} />
4. On the _Create New Template_ screen, select the **Authentication** category and choose a delivery method: **Zero-tap auto-fill**, **One-tap auto-fill**, or **Copy code**.

   <Image src="https://files.readme.io/4f682cbf3ab227eb3bd77c8299bcd3d2f286490c519b659db2ad45f64043e416-create_template_cms.png" alt="Create New Template screen with the category and template type options" align="center" caption="Authentication Template" border={true} />

5. Enter the _Template Name_ and select a _Language_.
6. If you selected **Zero-tap auto-fill** or **One-tap auto-fill**, select the **Agree** checkbox to confirm that your use of autofill complies with [WhatsApp's Business Terms of Service](https://www.whatsapp.com/legal/business-terms) and that your customers have consented to the code being autofilled on their behalf. This checkbox is mandatory for these delivery methods and CleverTap blocks submission until you select it.
7. If you selected **Zero-tap auto-fill** or **One-tap auto-fill**, complete the _App Setup_ section:
   - Enter the _Package Name_ and _App Signature Hash_ for each app that should support autofill:
     - **Package Name:** Your Android app's package identifier, found in your app's `AndroidManifest.xml` or `build.gradle` file, for example `com.example.app`.
     - **App Signature Hash:** The hash of your app's signing certificate. You can retrieve this from the **App Signing** section of the Google Play Console, or generate it using Android's `keytool` utility. For the exact steps, refer to [Meta's autofill setup documentation](https://developers.facebook.com/docs/whatsapp/business-management-api/authentication-templates#app-setup).
   - Click **Add App** to register more than one app.
8. Under _Content_, configure the optional message add-ons:
   - Select **Security Recommendation** to append "For your security, do not share this code." to the message.
   - Select **Code Expiry Time** and enter the number of minutes before the code expires. After the code expires, WhatsApp disables the autofill button.
9. Review the message in the _Preview_ panel, then click **Send for Approval**.

<Callout icon="📘" theme="info">
  ### Template Builder Agent

  The Template Builder Agent is not available for Authentication templates.
</Callout>