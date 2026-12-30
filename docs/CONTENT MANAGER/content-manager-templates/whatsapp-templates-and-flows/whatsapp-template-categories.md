---
title: WhatsApp Template Categories
excerpt: >-
  Understand WhatsApp template categories, and create a template from Layouts or
  Pre-built templates.
deprecated: false
hidden: true
metadata:
  robots: index
---
# Overview

WhatsApp organizes every template into a category that determines its structure, its use case, and its Meta review requirements.

<Callout icon="📘" theme="info">
  ### Template Category Selection

  CleverTap BSP (WhatsApp Direct) users can select a category during template creation for Meta review, which ensures content alignment. This feature is specific to CleverTap BSP.<br />For external providers, template creation happens in the WhatsApp provider's own dashboard, so category selection is not available during template configuration in the CleverTap dashboard.
</Callout>

Creating a WhatsApp template starts with the same navigation and account selection, whether you build from Layouts or from Pre-built.

1. Navigate to _Content Manager > Templates > WhatsApp_.

2. Select the required WABA account from the dropdown at the top of the page. The account list shows whether each account uses **WhatsApp Direct** or **WhatsApp Connect** as its provider type.

3. Click **Create Template**.&#x20;
   <Image src="https://files.readme.io/4213c84db15d9efce300ca035f6efbd4f6f7616171ec376f2f9bb54e475ae489-create_template123.png" alt="WhatsApp templates list with the Create Template button" align="center" caption="Create Template" border={true} />

<br />

When you create a new WhatsApp template, you start from one of two entry points: Layouts or Pre-built. Layouts group templates by Marketing, Utility, and Authentication categories, and Pre-built provides ready-made template structures for common messaging use cases. This document covers the following:

- [Layouts](#layouts)
  - [Marketing Categories](#marketing-categories)
  - [Utility Categories](#utility-categories)
  - [Authentication Categories](#authentication-categories)
- [Pre-built](#pre-built)&#x20;

## Layouts

Layouts let you build a WhatsApp template from scratch by selecting a category that matches your use case.

### Marketing Categories

WhatsApp provides the most flexible marketing templates. These templates enable businesses to achieve various goals, from generating awareness to driving sales.

- **Awareness:** Introduce new products or services.
- **Sales:** Promote general offers, coupons, or sales events.
- **Retargeting:** Re-engage customers who visit your website or app.

### Utility Categories

Utility templates are triggered by a user action or request. They must include details about the active or ongoing transaction, account, subscription, or interaction to which they relate. For example, an order confirmation must contain an order number.

- **Opt-In Management on WhatsApp:** Confirm opt-in or opt-out preferences.
- **Order Management:** Confirm, update, or cancel orders with specific details.
- **Account Alerts or Updates:** Send important account updates and alerts.
- **Feedback Surveys:** Collect feedback on orders or interactions.

### Authentication Categories

Authentication templates deliver a one-time verification code that confirms a user's identity. They are triggered during login, account recovery, or a sensitive transaction. For example, a login verification message must contain a one-time passcode.

- **Login Verification:** Confirm a login attempt with a one-time passcode.
- **Account Recovery:** Verify identity during a password reset or account recovery.
- **Transaction Verification:** Confirm a sensitive transaction with a verification code.

WhatsApp supports three ways to deliver the verification code from an Authentication template: zero-tap, one-tap autofill, and copy code. For configuration steps, sample values, and form fields, see the Authentication Template document under WhatsApp Template Types.

## Pre-built

<Callout icon="📘" theme="info">
  ### Note

  Pre-built templates are available only for WhatsApp Direct accounts. WhatsApp Connect accounts do not support Pre-built templates.
</Callout>

Pre-built templates provide ready-made WhatsApp template structures for common messaging use cases so that you do not need to start from scratch.

The templates include predefined components such as structure, placeholders, and formatting. You can customize the content and configure supported fields as required before saving the template. For more information about WhatsApp message templates and their structure, refer to <Anchor target="_blank" href="https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-library">Meta's documentation</Anchor>.

### Create a Template From Pre-built Templates

Creating a template from Pre-built Templates requires a predefined structure that you customize before sending it for approval.

1. On the _Create New Template_ screen, click **Pre-built**.
2. Click a template card, such as **Order Confirmation**.

You can filter the templates by language from the panel on the left of the _Pre-built Templates_ gallery. English is selected by default.

After you select a template, CleverTap opens the template editor with the predefined content populated.

- The template structure, category, and components are populated based on the selected template.
- Placeholders and formatting are populated by default.
- You can update sample values and the template name in CleverTap.

Proceed using the same editor flow described in Create a WhatsApp Message.

## Next Steps

After you choose a template category, you configure the template structure based on its type.

<Cards>
  <Card title="WhatsApp Template Types" href="doc:whatsapp-template-type">
    Learn about Basic, Limited-Time Offer, Carousel, and Authentication template structures.
  </Card>
</Cards>