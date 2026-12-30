---
title: Basic Templates
deprecated: false
hidden: true
metadata:
  robots: index
---
# Overview

Basic templates are designed for simplicity and quick setup. Use them when you send a single media item, a text body and footer, or a few buttons. These templates work well for straightforward messages without complex formatting.

This document covers the following:

- [Components](#components)
- [Create a Basic Template](#create-a-basic-template)

## Components

Basic templates include the following components:

- **Header:** Optional, and supports text, image, video, document, and location.
- **Body:** Mandatory, and supports up to 1024 characters in text format.
- **Footer:** Optional, and supports up to 60 characters.
- **Buttons:** Optional, and supports up to 10 buttons, including copy code, visit website CTA, call phone CTA, and quick reply buttons.

## Use Cases

Use cases for Basic templates include the following:

- **Order Confirmation:** "Dear {{1}}, your order {{2}} has been confirmed. Track your package via {{3}}."
- **Service Updates:** "Hello {{1}}, we've made improvements to our service. Stay tuned for enhanced experiences."
- **General Announcements:** "Exciting news, {{1}}! Explore our latest offerings and promotions. Don't miss out!"

## Create a Basic Template

To create a Basic template in CleverTap, follow these steps:

1. Navigate to _Content Manager > Templates > WhatsApp_.

2. Select the required WABA account from the dropdown at the top of the page. The account list shows whether each account uses **WhatsApp Direct** or **WhatsApp Connect** as its provider type.

3. Click **Create Template**.&#x20;
   <Image src="https://files.readme.io/434eb982164668c3c45f224b5d45785862b3263704bd8ceeaa6eebcb6e174221-whatsapp_template_cms.png" alt="WhatsApp templates list in Content Manager with the Create Template button" align="center" caption="Create WhatsApp Template - Content Manager" border={true} />

4. On the _Create New Template_ screen, select the appropriate category and the **Basic** template.&#x20;

   <Image src="https://files.readme.io/4f682cbf3ab227eb3bd77c8299bcd3d2f286490c519b659db2ad45f64043e416-create_template_cms.png" alt="Create New Template screen with the category and template type options" align="center" caption="Basic Template" border={true} />

5. After you select the template type and category, you land on the Template editor. The editor includes the **AskAI** panel (applicable only for WhatsApp Direct), which lets you create the template with AI instead of configuring the fields manually. To create the template with AI, refer to [WhatsApp Template Creator](doc:whatsapp-template-creator). To configure the template manually, continue with the following steps.&#x20;
   <Image src="https://files.readme.io/11121808c4a8416f829eefd25a401059565a195f378da9edddb94d3a4f1bb1dd-basic_template.png" alt="Example of a Basic template with a header, body, footer and buttons" align="center" caption="Basic Template" border={true} />

6. Enter the _Template Name_ and select a _Language_.

7. Under _Message_, enter the _Body_ text. For body text formatting: Select ![](https://files.readme.io/0e722c2b9160829fc9724e9497c493c9b3792fa7036998afc43dd3be1c26356b-EMOJI_icon.png) to insert emojis and select **B** for bold, **_I_** for italics, and **S** for strikethrough.

8. (Optional) Select the **Header** checkbox and choose a header type: _Title_, _Image_, _Video_, _Document_, or _Location_. For Title, enter the header text.

9. (Optional) Select the **Footer** checkbox and enter a short line that appears below the message.

10. (Optional) Select the **Button** checkbox, click **+** to add a button, and configure the following for each button:
    - **Copy Code buttons:** You can include only 1 copy code button. When tapped, the code is copied to the customer's clipboard.
    - **Visit Website buttons:** You can add up to 2 buttons. Enter the _Button Name_, then select one of the following URL types:
      - **Static:** Use a static URL for redirection.
      - **Dynamic:** Provide the URL prefix (URL domain), and personalize the URL suffix for each user. For example, `https://www.clevertap.com/{{1}}`.
      - **Click Tracking:** Leverage CleverTap click tracking functionality to monitor details of users who clicked the URL. Enter the _Domain_ and a _Full URL_ sample for review, and personalize the URL for each user during campaign creation.
    - **Quick Reply buttons:** You can add up to 5 quick reply buttons. Brands commonly use these buttons to enable users to swiftly respond to WhatsApp messages without typing.
    - **Marketing Opt-Out button:** You can add 1 marketing opt-out button. This button sends an unsubscription keyword in quick reply format, making it easy for end users to opt out. Brands must handle these unsubscription flows properly to ensure end users opt out when they tap this button.

11. If you selected the _Marketing_ category, click **Next**. The _Pricing_ step displays. To set a maximum price for this template, refer to [WhatsApp Template Pricing](doc:whatsapp-template-pricing).

12. Click **Send for Approval**.
