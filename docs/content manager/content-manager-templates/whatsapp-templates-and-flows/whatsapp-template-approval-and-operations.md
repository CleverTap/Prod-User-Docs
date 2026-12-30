---
title: Template Approval and Operations
excerpt: >-
  Learn how Meta reviews WhatsApp templates, and how to edit, clone, import, and
  test them in CleverTap.
deprecated: false
hidden: true
metadata:
  robots: index
---
## Overview

After you create a WhatsApp template, you submit it to Meta for approval, and you can manage the template from the CleverTap dashboard throughout its lifecycle.

This document covers the following:

- [Template Approval Process](#template-approval-process)
- [Template Operations](#template-operations)
- [Test a Message Template](#test-a-message-template)

## Template Approval Process

After you create your template, you can submit it for approval. It can take up to 24 hours to approve the template. After Meta approves your template, a notification appears in your WhatsApp Manager, and Meta emails your Business Manager admins. In addition, CleverTap changes the status of your template on the dashboard.

After the status is updated to approved, you can send messages to your users. Click the refresh button to view the latest status of your template.

## Template Operations

You can edit a template and add or remove a language or other information. However, note the following:

- Templates can be edited only once every 24 hours.
- You cannot edit a template that is being reviewed.
- If you edit a template, all the campaigns and journeys using this template are stopped.

If you delete a template, all the campaigns and journeys using this template are stopped.

### Edit, Delete, or Refresh Templates

To edit or delete an existing template:

1. Navigate to _Content Manager > Templates > WhatsApp_ and select the required WABA account.

2. Select any template and click the ellipsis icon adjacent to it.

3. Click **Overview** and then perform the desired operation.

   <Image src="https://files.readme.io/d3d9f9e48704a227e442a9bcc267240dcedda8944873e6776f0d1cb842e53206-overview.png" alt="Template Overview" align="center" width="45%" caption="Template Overview" border={true} />

4. Similarly, select **Refresh Status** from the ellipsis menu to refresh the approval status of an existing template.

### Clone Templates

Template cloning allows you to reuse an existing WhatsApp template without recreating it from scratch. You can clone a template to the same WhatsApp Business Account (WABA) or to a different WABA, as long as it is configured with _WhatsApp Direct_. The cloned template is created as a new template under the selected WABA and follows the standard approval process described in the [Template Approval Process](#template-approval-process) section.

To clone an existing template:

1. Navigate to _Content Manager&#x20;_>_&#x20;Templates&#x20;_>_&#x20;WhatsApp_ and select the WABA account that contains the template you want to clone. The WABA must use _WhatsApp Direct_ as its provider type.
2. From the list of templates, select the template you want to reuse and click the ![](https://files.readme.io/01a229fb7482b62579be2f4fe48a5b7ca09a75f00687b65530ce4b00eb7623c2-ellipsis.png) icon adjacent to it.
3. Click **Clone**. The _Clone Template_ editor opens with the original template details pre-populated.
4. In the _Clone Template_ editor:
   - Enter a new _Template Name_. The name must be unique within the target WABA.
   - Under _Select WABA_, choose the WABA that will hold the cloned template. You can select the same WABA or a different WABA configured under WhatsApp Direct.
   - Review and, if required, edit the template content:
     - Update the _Header_, _Body_, _Footer_, _Buttons_, _Language_, and _Sample Content_ as needed.
     - The template type (for example, Basic, Limited-Time Offer, or Carousel) cannot be changed for the cloned template. To use a different template type, create a new template instead of cloning.
5. After you finish reviewing and updating the cloned template, click **Done** to submit it.

### Import Templates

Importing templates replaces the templates stored in CleverTap for a WhatsApp Business Account (WABA) with the templates that currently exist in Meta, so CleverTap shows their latest content and approval statuses.

<Callout icon="🚧" theme="warn">
  ### Import Replaces All Templates in the Account

  Import deletes every template stored in CleverTap for the selected WABA, whatever its status, and then imports the templates from Meta. This includes templates that you created in CleverTap and that do not exist in Meta. Templates with a Flow button are not changed. Settings that you set only in CleverTap, such as the maximum price, can be lost, so check them after the import. Import cannot be undone.
</Callout>

<Callout icon="🚧" theme="warn">
  ### Template Import Availability

  The **Import Template** button is available for WhatsApp Direct and for Generic WhatsApp providers. For Direct, CleverTap imports templates of every status. For Generic providers, CleverTap imports only approved templates. For all other providers, you must recreate templates separately within their interfaces.
</Callout>

To import templates from Meta, follow these steps:

1. Navigate to _Content Manager > Templates > WhatsApp_ and select the required WABA account.

2. Click **Import Template**. The _Import Template_ window opens.

3. Read the message in the window. It confirms that CleverTap replaces the templates in this account, and that the import does not affect running or scheduled campaigns and journeys.

4. Click **Import**. CleverTap replaces your templates with the templates from Meta and emails you a list of your previous templates as a CSV file.

The CSV file is a reference copy with each template's name, language, header, body, footer, and buttons. It does not include the status, maximum price, TTL, or click tracking domain, and CleverTap does not restore templates from it.

<Callout icon="📘" theme="info">
  ### Impact of Template Import on Failing WhatsApp Campaigns

  Importing templates does not automatically resolve errors or issues related to the existing WhatsApp campaigns or journeys. These campaigns and journeys continue to fail until you manually update the imported template in the affected campaign's _What_ section.

  To address campaign failures resulting from template-related errors, follow these steps:

  1. Identify the specific campaign or journey that is encountering the error.
  2. Access the _What_ section of the campaign or the specific journey node.
  3. Edit the campaign or journey and select the specific imported templates.
  4. Save and publish the changes, and check that the campaigns and journeys use the updated templates.
</Callout>

<Callout icon="📘" theme="info">
  ### Track Button Clicks

  Check the URL defined to track the button clicks in the Meta dashboard. For example, _ct1.io.//_{{1}}. This URL is imported with the template in the CleverTap dashboard. This link cannot be updated later.
</Callout>

## Test a Message Template

You can send a test message using the saved templates from the CleverTap dashboard as follows:

1. From the template list, click the ellipsis icon below the required template and click **Send Test**.

   <Image src="https://files.readme.io/30e94225e48e3f4120643d16af7ce367f9bfc211aa2bf19b9759d865810e4d9e-overview.png" alt="Select Send Test" align="center" width="40%" caption="Select Send Test" border={true} />

2. Select the test profiles or manually enter the mobile number to which you want to send the message, and click **Send Test**.

   <Image src="https://files.readme.io/fbf00f7-test_template.png" alt="Preview and Test" align="center" caption="Preview and Test" border={true} />

The success or failure response is displayed on the dashboard. If the message is not delivered, you can copy the response payload and share it with the CleverTap team to debug the issue, as shown in the following figure.

<Image src="https://files.readme.io/878b541-send_test_rendering.jpg" alt="Send Test Rendering Sample" align="center" width="80%" caption="Test Template" border={true} />