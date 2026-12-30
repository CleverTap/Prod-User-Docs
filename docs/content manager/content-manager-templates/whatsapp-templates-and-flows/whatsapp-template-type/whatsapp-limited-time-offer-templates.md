---
title: Limited-Time Offer Templates
excerpt: >-
  Create a Limited-Time Offer WhatsApp template with an expiration timer for
  time-bound promotions.
deprecated: false
hidden: true
metadata:
  robots: index
---
# Overview

Limited-Time Offer (LTO) templates are designed for time-sensitive promotions that create a sense of urgency. Use them for flash sales, special discounts, or any offer that needs immediate attention and action from your customers.

<Callout icon="📘" theme="info">
  ### Availability

  LTO templates are available only with Marketing category templates. WhatsApp does not support LTO templates in the _Utility_ category, so keep this restriction in mind when you plan your campaigns.
</Callout>

<Image src="https://files.readme.io/cd2ade8-LTO_sample.png" alt="Limited Time Offer Message Components" align="center" width="50%" caption="Limited-Time Offer Message Components" border={true} />

This document covers the following:

- [Components](#components)
- [Create a Limited-Time Offer Template](#create-a-limited-time-offer-template)

## Components

LTO templates include the following components:

- **Header:** Optional, and supports only image and video.
- **Limited-Time Offer:** Optional, with the following sub-components:
  - **Offer Title:** Detailed offer text with a 16-character limit.
  - **Offer Expiration Timer:** Optional field that displays the offer's expiration details.
- **Body:** Mandatory, and supports up to 600 characters in text format.
- **Footer:** Optional, and supports a short line below the message.
- **Buttons:** Optional, and supports up to 10 buttons, including copy code, visit website CTA, call phone CTA, and quick reply buttons.

## Use Cases

Use cases for LTO templates include the following:

- **Flash Sales or Exclusive Discounts:** "Hi {{1}}, flash sale alert! Get {{2}} off your favorite picks. Offer ends in {{3}}."
- **Seasonal or Holiday Sales:** "Hi {{1}}, celebrate the season with {{2}} off your next order. Offer ends {{3}}."
- **Cart Abandonment Recovery:** "Hi {{1}}, you left {{2}} in your cart. Complete your purchase now and save {{3}} before the offer expires."

## Create a Limited-Time Offer Template

To create a Limited-Time Offer template in CleverTap, follow these steps:

1. Navigate to _Content Manager > Templates > WhatsApp_.

2. Select the required WABA account from the dropdown at the top of the page. The account list shows whether each account uses **WhatsApp Direct** or **WhatsApp Connect** as its provider type.

3. Click **Create Template**.
   <Image src="https://files.readme.io/434eb982164668c3c45f224b5d45785862b3263704bd8ceeaa6eebcb6e174221-whatsapp_template_cms.png" alt="WhatsApp templates list in Content Manager with the Create Template button" align="center" caption="Create WhatsApp Template - Content Manager" border={true} />

4. On the _Create New Template_ screen, select the _Marketing_ category and the **Limited Time Offer** template. LTO templates are available only with the Marketing category.

   <Image src="https://files.readme.io/4f682cbf3ab227eb3bd77c8299bcd3d2f286490c519b659db2ad45f64043e416-create_template_cms.png" alt="Create New Template screen with the category and template type options" align="center" caption="Limited Time Offer Template" border={true} />

5. After you select the template type and category, you land on the Template editor. The editor includes the **AskAI** panel (applicable only for WhatsApp Direct), which lets you create the template with AI instead of configuring the fields manually. To create the template with AI, refer to [WhatsApp Template Creator](doc:whatsapp-template-creator). To configure the template manually, continue with the following steps.

6. Enter the _Template Name_ and select a _Language_.

7. Under _Limited-Time Offer_, configure the offer component:

   - **Offer Title:** Enter a captivating heading for your promotional offer.
   - **Offer Expiration Timer:** (Optional) Select this checkbox to display a countdown timer that shows the user how much time is left before the offer expires. The timer is a non-customizable text string that updates in real time based on the time left for the offer.

   <Image src="https://files.readme.io/f3c7941-image.png" alt="Select Offer Expiration Timer" align="center" caption="Select Offer Expiration Timer" border={true} />

8. Under _Message_, enter the _Body_ text. For body text formatting: Select ![](https://files.readme.io/0e722c2b9160829fc9724e9497c493c9b3792fa7036998afc43dd3be1c26356b-EMOJI_icon.png) to insert emojis and select **B** for bold, **_I_** for italics, and **S** for strikethrough.

9. (Optional) Select the **Title** checkbox and choose _Image_ or _Video_. Under _Media Sample_, upload a file or select one from the Content Manager. The maximum file size is 5 MB, the supported file formats are png, jpeg, and jpg, and the recommended aspect ratio is 3:2.

10. (Optional) Select the **Footer** checkbox and enter a short line that appears below the message.

11. (Optional) Select the **Button** checkbox, click **+** to add a button, and configure the following for each button:
    - **Copy Code buttons:** You can include only 1 copy code button. When tapped, the code is copied to the customer's clipboard.
    - **Visit Website buttons:** You can add up to 2 buttons. Enter the _Button Name_, then select one of the following URL types:
      - **Static:** Use a static URL for redirection.
      - **Dynamic:** Provide the URL prefix (URL domain), and personalize the URL suffix for each user. For example, `https://www.clevertap.com/{{1}}`.
      - **Click Tracking:** Leverage CleverTap click tracking functionality to monitor details of users who clicked the URL. Enter the _Domain_ and a _Full URL_ sample for review, and personalize the URL for each user during campaign creation.
    - **Quick Reply buttons:** You can add up to 5 quick reply buttons. Brands commonly use these buttons to enable users to swiftly respond to WhatsApp messages without typing.
    - **Marketing Opt-Out button:** You can add 1 marketing opt-out button. This button sends an unsubscription keyword in quick reply format, making it easy for end users to opt out. Brands must handle these unsubscription flows properly to ensure end users opt out when they tap this button.

12. Click **Next**. The _Pricing_ step displays. To set a maximum price for this template, refer to [WhatsApp Template Pricing](doc:whatsapp-template-pricing).

13. Click **Send for Approval**.