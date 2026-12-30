---
title: Carousel Templates
deprecated: false
hidden: true
metadata:
  robots: index
---
# Overview

Carousel templates let you send a single message with up to 10 dynamic cards that recipients scroll through horizontally. Use them to showcase multiple products, services, or pieces of content in one message.

<Image src="https://files.readme.io/f710556-WhatsApp_carousel_graphic_2x.png" alt="Carousel Template" align="center" width="78%" caption="Carousel Template" border={true} />

This document covers the following:

- [Components](#components)
- [Create a Carousel Template](#create-a-carousel-template)

## Components

Carousel templates include the following components:

- **Message Bubble:** Provides context and information about your products or services, with a 1024-character limit.
- **Carousel Cards:** Up to 10 cards per template, each with the following components:
  - **Card Header:** An image or video. All cards in a template must use the same media type.
  - **Card Body:** Up to 160 characters that complement the card header with key information.
  - **Card Buttons:** Up to 2 buttons per card. Button types must stay consistent across all cards.

## Use Cases

Use cases for Carousel templates include the following:

- **Product Showcase:** "Hi {{1}}, check out our latest {{2}} collection. Swipe through top picks curated just for you."
- **Menu Highlights:** "Hi {{1}}, craving something new? Explore our top menu picks below and order in a tap."
- **Investment Portfolio Showcase:** "Hi {{1}}, explore investment options tailored to your goals. Swipe to compare top strategies."

## Create a Carousel Template

To create a Carousel template in CleverTap, follow these steps:

1. Navigate to _Content Manager > Templates > WhatsApp_.

2. Select the required WABA account from the dropdown at the top of the page. The account list shows whether each account uses **WhatsApp Direct** or **WhatsApp Connect** as its provider type.

3. Click **Create Template**.
   <Image src="https://files.readme.io/434eb982164668c3c45f224b5d45785862b3263704bd8ceeaa6eebcb6e174221-whatsapp_template_cms.png" alt="WhatsApp templates list in Content Manager with the Create Template button" align="center" caption="Create WhatsApp Template - Content Manager" border={true} />

4. On the _Create New Template_ screen, select the appropriate category and the **Carousel** template.

   <Image src="https://files.readme.io/4f682cbf3ab227eb3bd77c8299bcd3d2f286490c519b659db2ad45f64043e416-create_template_cms.png" alt="Create New Template screen with the category and template type options" align="center" caption="Carousel Template" border={true} />

5. After you select the template type and category, you land on the Template editor. The editor includes the **AskAI** panel (applicable only for WhatsApp Direct), which lets you create the template with AI instead of configuring the fields manually. To create the template with AI, refer to [WhatsApp Template Creator](doc:whatsapp-template-creator). To configure the template manually, continue with the next steps.

6. Enter the _Template Name_ and select a _Language_.

7. Under _Message Bubble_, enter the context of your campaign in the _Body_ field (maximum 1024 characters). You can format the text, insert emojis, and click **Add Variable** to personalize the message.

8. Under _Carousel Card_, select the _Media Type_ as **Image** or **Video**. All cards in the template use the same media type.

9. Click **+** to add cards. You can add up to 10 cards as per your use case.

10. Configure each card as follows:
    - Under _Media Sample_, upload the media file based on your selected media type, or select one from the Content Manager. The maximum file size is 5 MB, the supported file formats are png, jpeg, and jpg, and the recommended aspect ratio is 3:2.
    - Enter the body text under the _Body_ field (maximum 160 characters).
    - Add up to 2 buttons. The buttons you select remain consistent across all cards. For each button, configure the following:
      - Select the button _Type_: _Copy Code Offer_ (maximum 1), _Visit Website_ (maximum 2), or _Call Phone Number_ (maximum 1).
      - Enter the _Button Name_ (maximum 25 characters) based on the on-click action you define. For example, if you add a button with the click action of Visit Website, you can add the button text **Shop Now**.
      - For Visit Website buttons, select the URL type as _Static_, _Dynamic_, or _Click Tracking_, and enter the URL.

11. If you selected the _Marketing_ category, click **Next**. The _Pricing_ step displays. To set a maximum price for this template, refer to [WhatsApp Template Pricing](doc:whatsapp-template-pricing).

12. Click **Send for Approval**.