---
title: Notify
excerpt: >-
  Learn how to set up and manage Notify campaigns to send real-time
  transactional messages across Email, SMS, WhatsApp, and Push from a single
  setup.
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
# Overview

Notify is CleverTap's transactional messaging solution built for time-sensitive, user-specific communications such as OTPs, payment alerts, order confirmations, and password reset notifications. Notify delivers messages quickly through real-time API triggers across Email, SMS, WhatsApp, and Push, all from a single setup.

<Callout icon="📘" theme="info">
  ### Public Beta

  Notify is available in public beta as part of a separate add-on. To enable it, contact your Customer Success Manager.

  The feature is currently available for the following providers:

  - **Email:&#x20;**&#x49;nfobip (with the Advanced Email Add-on), SendGrid
  - **SMS:** Generic and Infobip (with the SMS Direct Add-on)
  - **WhatsApp:&#x20;**&#x44;irect (CleverTap BSP), Generic
</Callout>

# Video Tutorial

You can watch the following video to learn more about Notify.

<HTMLBlock>{`
<div style="position: relative; padding-bottom: 56.25%; height: 0; border-radius: 0;
box-shadow: 0 15px 40px rgba(63,58,79,.3); overflow: hidden; min-width:320px">
<iframe src="https://clevertap.portal.trainn.co/share/WlZsiRC6d7xy6LYPAHy9LA/embed?autoplay=false"
frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen
allow="autoplay; fullscreen"
style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"></iframe>
</div>
`}</HTMLBlock>

# Use Cases

Notify is ideal for delivering critical transactional messages across multiple touchpoints. The following use cases show how Notify enables real-time communication to enhance user experience, strengthen security, and ensure operational clarity:

- **OTP Delivery for Login/Authentication**
  Send time-sensitive OTPs to users to verify identity or enable secure login. For example, a user tries to log in to a banking app and receives a 6-digit OTP via SMS, email, WhatsApp, or a push notification on their registered device.

- **Order Confirmation and Receipts**
  Confirm purchases or bookings immediately by sending transactional messages with order summaries. For example:

  - After placing an order on an online grocery app, the user receives a confirmation via email and WhatsApp simultaneously.
  - A travel booking site sends an order summary via email, SMS, or a push notification after successful payment.

- **Payment Success and Failure Notifications**
  Inform users in real time about the status of their transactions to prevent confusion and avoid duplicate payments. For example:

  - A credit card user receives an email and WhatsApp notification confirming the successful payment. A user who prefers the mobile app receives a push notification with the transaction amount.
  - In the event of a failed transaction, the user receives an SMS and an email stating that the payment was unsuccessful, with guidance on next steps. The app also sends a push notification that opens the payment retry screen.

- **Account and Password Reset Links**
  Send secure password reset or account recovery links to users requesting access recovery. For example:

  - When users click **Forgot Password** on a social media platform, they immediately receive an email, SMS, or push notification with a password reset link that expires in 10 minutes.
  - Users trying to change their registered contact details receive a verification link via email or SMS to confirm the change.

- **Security Notifications**
  Alert users instantly about critical changes to their accounts to detect and prevent unauthorized access. For example, when a user logs in on a new device, the system sends an email, SMS, WhatsApp, or push notification to the user's existing device.

- **Real-Time Delivery and Ride Updates**
  Keep users informed about time-critical status changes without requiring them to open the app. For example:

  - A food delivery app sends a push notification when the delivery partner is 2 minutes away.
  - A ride-hailing app sends a push notification with the driver's name and vehicle number after the driver accepts the ride.

- **In-App Transaction Approvals**
  Send a push notification that asks the user to approve a sensitive action. For example, a banking app sends a push notification when a user adds a new payee, and the notification opens the approval screen when the user taps it.

- **Booking and Appointment Reminders**
  Remind users about upcoming events so they do not miss them. For example, an airline app sends a push notification 3 hours before departure with the gate and boarding time, or a clinic app sends a reminder about tomorrow's appointment.

- **Low Balance and Usage Alerts**
  Alert users when an account reaches a threshold that needs action. For example, a wallet app sends a push notification when the balance falls below a set amount, and the notification opens the top-up screen.

# Create Notify Campaign

Trigger transactional messages in real time in response to specific user actions.

To create a Notify campaign, perform the following steps:

1. Go to _Notify_ from the CleverTap dashboard and click **Create Notify Campaign**. The _Notify Setup_ dialog opens.

2. On the Channel step, select a channel and click **Continue**.

The following image shows the Channel Setup:

<Image src="https://files.readme.io/7a81d186ac7138c4708252e5cefcf9c7b79377e01f3b64c269914cc1e4ef5ef4-image.png" align="center" caption="Channel Setup" border={true} />


3. Enter the campaign Name and click **Continue**. The Campaign Setup page opens.&#x20;
4. Set up the channel you want to send through. For more information, refer to [Set Up Channel]()​.
5. To send through more than one channel, click **Add Channel** to add more channels from the _Campaign Setup_ page.&#x20;

   The following image shows the _Add Channel&#x20;_&#x6F;ption:

   <Image src="https://files.readme.io/740a157add142e63b087268a0943ef839c9011d430eb182a38d6514f956109a1-image.png" align="center" caption="Add Channel" border={true} />

## Set Up Channel

Configure the provider and message content for each channel you selected. The
_Channel Setup_ page shows a separate section for each selected channel.

<Tabs>
  <Tab title="Email">
    1. Select the email provider from the **Service Provider** dropdown. You can also
       add a new provider by clicking **Add**. For more information, refer to [Email Provider Setup](doc:email_providers_operations).

    2. Under _Message type_, select how you want to send your email:
       - **Single message**: Sends the same email to all users.
       - **By User Property**: Sends different email variants based on a user profile<br />property. For example, you can send different campaign messages to users based on the value of the _Preferred Language_ user property. Select the property from the dropdown that appears inline.

         <Callout icon="📘" theme="info">
           #### Private Beta

           The email campaign via user property option is currently released in Private Beta. To enable it, contact your Customer Success Manager.
         </Callout>

         You can select only string-type user properties for variant mapping. At the time of delivery, CleverTap reads each user's profile, identifies the selected property value, and automatically sends the matching variant.

         For more information, refer to [Send User Property-Based Email Variants](doc:notify-email#send-user-property-based-email-variants).

         <Image src="https://files.readme.io/6368a86b89032012b372c2b9ce82ec6d38928b24f6ed4cfd80c9945d292e11ac-image.png" align="center" caption="Select Message Type" border={true} />


         <Callout icon="📘" theme="info">
           #### Missing User Property Value

           If the value does not match any configured variant, or if the property is not set on the profile, CleverTap sends the default variant instead.
         </Callout>

    3) Click **Preview** on a channel card to see how the message looks.

    4) **Create Message** under _Content_. The email editor opens. If you selected **By user property**, create the default email and an email variant for each property value.

    5) Select a template or create your own, draft the message, and enter the _Sender Details_. For more information, refer to [Email Editor](doc:create-message-email).

       You can personalize messages in two ways:

       - **User Property Personalization**: Uses profile properties, for example, `{{Profile.name | default:"Shopper"}}`.
       - **Notify API Parameter Personalization**: Uses real-time values passed in the API request payload. Include a `notifyFields` object in the request body with the key-value pairs to inject into the message. For example, if your payload includes `"notifyFields": {"orderID": "ORD-9821"}`, reference it in the message as `{{Notify.orderID | default:"Order number not available"}}`. For more information, refer to [Notify API](doc:notify-api).

         <Image src="https://files.readme.io/d34920cd1b30c2068170f97cd284dea5f5e249c716fa5190bcd6105c1db65816-image.png" align="center" caption="Personalization Keys for Notify" border={true} />


    6) To add CC or BCC recipients, expand _Sender Details_ and select the _CC/BCC&#x20;_&#x63;heckbox. Enter the recipient addresses. You can use user property personalization in these fields.

       <Image src="https://files.readme.io/7eaddb7e6ce95592b2d9332eab2b032c88f79de823672c590c334e6eb2836059-2026-11-02_17-23-25_1.gif" align="center" caption="Provide CC/BCC Recipients" border={true} />


       <Callout icon="📘" theme="info">
         #### CC/BCC Billing

         Emails sent to CC and BCC recipients count toward your Notify volume quota and are billed accordingly. For example, if an email goes to one primary recipient, with two CC recipients and one BCC recipient, this counts as four emails toward your quota.
       </Callout>

    7) Click **Done** to return to the _Channel Setup_ screen.

    8) Click **Preview & Test** to review how your email renders and send a test message to an internal recipient. In the _Send test_ tab, select one or more users under _Select Test Profiles_. If your message uses user property personalization, each recipient receives the test message with the values from their own profile. If you add a recipient only by email address, without selecting a profile, the test message uses the default values.

    9) Email addresses that you enter manually in the _Email Address_ field receive the default values.
  </Tab>

  <Tab title="SMS">
    1. Select the SMS provider from the _Service Provider_ dropdown. You can also add a new provider by clicking **Add**. For more information, refer to [SMS Provider Setup](doc:sms-provider-operations).

    <Callout icon="📘" theme="info">
      #### Note

      - If your account has no SMS provider configured, an error is returned and you<br />cannot proceed. Contact your account administrator to configure an SMS provider.
      - If a Twilio provider is selected, an error is returned as Twilio is not<br />supported for Notify SMS in the current release.
    </Callout>

    2. Under _Message type_, select _Single message_ to send the same SMS to all users.

    <Callout icon="📘" theme="info">
      #### Supported Message Type

      By User Property (variant configuration based on a user profile property) is<br />not supported for SMS Notify in the current release. SMS Notify supports<br />Single message only.
    </Callout>

    <Image src="https://files.readme.io/8d4341ef2be647ef853c45d24950b9ae312692fa377be63e8db5def35c63a344-image.png" align="center" caption="Select Message" border={true} />


    3. Click **Create Message** under _Content_. The SMS composer opens.

    4. In the **Message** field, compose your SMS. The character and segment counter below the field shows the current count and number of SMS segments, for example, `0/160, 0 SMS`.

    <Callout icon="📘" theme="info">
      #### SMS Character Limits

      - A standard SMS segment supports up to 160 characters for GSM-7 encoding (Latin<br />characters).&#x20;
      - If your message contains Unicode characters such as accented<br />characters, Arabic, Hindi, or emojis, the per-segment limit drops to 70<br />characters.&#x20;
      - For multi-segment Unicode messages, each segment supports up to 67<br />characters. The character counter in the composer reflects these limits<br />automatically as you type.
    </Callout>

    5. You can personalize your SMS in two ways:
       - **User Property Personalization**: Uses profile properties, for example,
         `{{Profile.name | default:"Customer"}}`.
       - **Notify API Parameter Personalization**: Uses real-time values passed in the
         API request payload, for example, `{{Notify.otp | default:"OTP not available"}}`.
         For more information, refer to [Notify API](doc:notify-api).

    <Callout icon="📘" theme="info">
      #### SMS Preview

      Preview is not available for the SMS channel. Use **Preview & Test** to send a
      test message to an internal recipient for validation.
    </Callout>

    6. Click **Done** to return to the _Channel Setup_ screen.

    7. Click **Preview & Test** to send a test message to an internal recipient for
       validation.

    <Callout icon="📘" theme="info">
      #### SMS Segments and Link Shortening

      The segment count shown in the composer is an estimate. The final count may
      vary at send time due to personalization or link shortening. If you use link
      shortening, each shortened URL typically reduces to 12–14 characters. However,
      if you use a branded domain or custom URL schema, the final character length may
      differ and affect the total number of SMS segments.
    </Callout>
  </Tab>

  <Tab title="WhatsApp">
    1. Select the WhatsApp provider from the _Service Provider_ dropdown. You can<br />also add a new provider by clicking **Add**. For more information, refer to<br />[WhatsApp Provider Setup](doc:whatsapp-provider-operations).

    <Image src="https://files.readme.io/85f5570221fe54ded9f5e0bf852d515456e080410a9bffbbeea41fae8bcc8a06-image.png" align="center" caption="Select Message Type" border={true} />


    3. Under _Content_, click **Create Message**. The WhatsApp composer opens.&#x20;

    4. Select a WhatsApp template and compose the message body. You can personalize your message in two ways:
       - **User Property Personalization**: Uses profile properties, for example,<br />`{{Profile.name | default:"Customer"}}`.
       - **Notify API Parameter Personalization**: Uses real-time values passed in the
         API request payload, for example,
         `{{Notify.orderID | default:"Order number not available"}}`. For more
         information, refer to [Notify API](doc:notify-api).

    5. Click **Done** to return to the _Campaign Setup_ screen.

    6. Click **Preview & Test** to send a test message to an internal recipient for
       validation.
  </Tab>

  <Tab title="Push">
    1. Review the platforms next to _Integrated platforms_. This line is read-only and shows which platforms are configured for your app, for example, FCM and iOS. If a platform is missing, click **Add platforms** under _Available platforms_ to open the push settings. For more information, refer to [Set Up Mobile Push](https://docs.clevertap.com/docs/setup-push-notification). At least one platform must be configured to publish the campaign.
    2. If your account has [more than one app](doc:multi-app), select the app from the **App** dropdown. CleverTap sends the message with the credentials and device tokens of the selected app. If you change the app after you create the message, CleverTap asks you to confirm and re-validates the notification channel.

    The following image shows the Push channel setup showing Integrated platforms:

    ![](https://files.readme.io/aa93d44398b72462fb420386f4d6c3ccda97f99b45681f2eede3c038ccdca89c-image.png)

    3. Under _Delivery settings_, configure how CleverTap delivers the message to the device. The following table describes the available settings:

    | Setting          | Description                                                                                                                                                                                                                                                                                                   |
    | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | Operating System | Select Android, iOS, or Both (default).                                                                                                                                                                                                                                                                       |
    | Device reach     | Select **Last active device** (default) to send the message only to the device that the user used last, or **All active devices** to send it to every eligible device on the user profile. This setting applies to requests that use `identity`. A request that uses a device token targets only that device. |
    | Time to live     | The time for which CleverTap tries to deliver the message. If the device is not reachable within this time, the message expires and is not delivered. The default is 1 hour. You can set a value from 1 minute to 7 days.                                                                                     |

    4. Under _Message type_, click **Create Message** to create a push notification to all users.

    5. Click **Create Message** under _Content_. The Push Editor opens on the Standard template. Select a template or create your own, and then enter the message. For more information, refer to [Push Notification Editor](doc:PLACEHOLDER).

       - Title and Message are required.
       - For Android, Notification channel and Summary text are required.
       - Under Android Options, **Delivery priority** sets the priority of the message. Select High or Normal.
       - Under iOS Options, **Interruption level** sets how the message interrupts the user. Select Active (default), Time Sensitive, or Passive. Apple reviews the use of Time Sensitive, so use it only for time-critical content such as OTPs and security alerts.
       - Each template shows the minimum SDK version it needs. On older SDK versions, the device shows the Standard layout.

    <Callout icon="📘" theme="info">
      ### Features Not Available in Notify Push

      The Push Editor in Notify does not include A/B and multivariate tests, control groups, DND, frequency caps, conversion goals, App Inbox copy, RenderMax, and Post-Action Webhook.
    </Callout>

    6. You can personalize your push notification in two ways:

       - **User Property Personalization**: Uses profile properties, for example, `{{Profile.name | default:"Customer"}}`.
       - **Notify API Parameter Personalization**: Uses real-time values passed in the API request payload, for example, `{{Notify.orderID | default:"Order number not available"}}`. For more information, refer to [Notify API](doc:notify-api).

    <Callout icon="📘" theme="info">
      ### Personalization in Token Requests

      A request that uses a device token has no user profile, so Profile placeholders cannot resolve. In such requests, CleverTap uses the `default` value of the placeholder. Add a `default` value to every Profile placeholder in the message. Otherwise, you cannot publish the campaign.
    </Callout>

    7. Click **Done** to return to the _Campaign Setup_ screen.

    8. Click **Preview & Test** to send a test message to an internal recipient. The test message uses the campaign's delivery settings.

    <Callout icon="📘" theme="info">
      ### Opt-Out Settings

      Notify push notifications do not honor the push opt-out flag on the user profile, because Notify sends transactional messages.
    </Callout>
  </Tab>
</Tabs>

## Simultaneous Channel Delivery

Simultaneous delivery allows you to send a transactional message across multiple channels from a single Notify campaign. When CleverTap receives a single API request for the campaign, it sends the message to all active channels simultaneously. Each channel has its own service provider and message content, and all channels share one Notify ID.

For example, a payment confirmation campaign includes Email and SMS channels. When your system triggers the campaign with a single API request, the user receives confirmation via email and SMS simultaneously.

With simultaneous delivery, you can do the following:

- Reach users on more than one channel without creating a separate campaign for each channel.
- Trigger all channels with one Notify API request.
- Pause a channel without stopping the campaign, for example, to temporarily stop sending SMS.
- Track the stats for each channel separately.

<Callout icon="📘" theme="info">
  #### Channels in a Campaign

  A campaign can include each channel only once. For example, you can add one Email channel, one SMS channel, and one WhatsApp channel, but you cannot add a second Email channel. A simultaneous delivery campaign can therefore have up to three channels. The channels you can add depend on the channels enabled for your account.
</Callout>

The following image shows a campaign with simultaneous channels in the Campaign Setup:

<Image src="https://files.readme.io/2565cd8f09b336b8392a9ea70c7c348ef4b689d695b80e5f6ae9f725a48d7c9d-2026-12-23_18-45-47_1.gif" align="center" caption="Simultaneous Channels" border={true} />

### Pause or Resume Channel

You can pause and resume channels in a running Notify campaign that uses simultaneous delivery across multiple channels. While a channel is paused, CleverTap does not send messages through that channel, even if the Notify API request includes the details for it. The other active channels continue to send. To start sending through the paused channel again, resume it.

To pause a channel, perform the following steps:

1. Open the running campaign and click **Edit**.
2. On the channel card, click the <img src="https://files.readme.io/13688d03707193e5b3f6cfbf8b654a4a29348e46434c43583aaba8d0b378689a-Pause_icon.png" valign="middle" height=“30”> icon and click **Pause** to confirm your action.
3. Click **Publish** to apply the change.

To resume a channel, click the <img src="https://files.readme.io/25794e1cc03eb3ea9b4f88bd4625f0c9fe8905223ed38fbf256a3ba1391f965d-Resume_icon.png" valign="middle" height=“30”> icon for the paused channel, and then click **Publish**.

A paused channel does not record new stats while it is paused.&#x20;

The following image shows the Pause channel option:


<Image src="https://files.readme.io/ece3ff7e12716d2593605159c876cedeb23098e3980a8f9179bc5ae9e4968167-2026-11-19_19-31-57_1.gif" align="center" caption="Pause Channel" border={true} />

<Callout icon="📘" theme="info">
  #### Note

  At least one channel must stay active. If a campaign has only one channel, the pause option is not available. To pause sending, stop triggering the API requests for that campaign.
</Callout>

## Generate Notify ID

After configuring your channels, click **Generate** to create the Notify ID that triggers your campaign. In the **Generate Notify ID** dialog, click **Generate** to confirm.

Once generated, copy the Notify ID from the **Code** tab and use it in the [Notify API](doc:notify-api) request to trigger the campaign.


<Image src="https://files.readme.io/7ff4f33d736d5f7b44e2d35b173b1f46178eddb1762a7d3507367d927b980fa7-image.png" align="center" width="65%" caption="Generate Notify ID" border={true} />

<Callout icon="📘" theme="info">
  #### Frequency Cap, DND, and Blocklist Behavior

  Notify messages are exempt from CleverTap's global frequency caps and DND settings. However, if a recipient's contact details are on a DND list or blocklist maintained by the service provider or carrier, delivery may still fail. These restrictions are enforced by the provider or carrier and are outside CleverTap's control. In such cases, the request is recorded as failed with an appropriate failure reason.
</Callout>

# Notify Campaign States

A Notify campaign can be in one of the following states:

- **Draft**: The campaign has been saved but not yet published.
- **Running**: Published and ready to receive Notify API triggers.
- **Stopped**: The campaign is manually stopped and no longer accepts requests. If you stop the campaign, all sending stops, and you must create a new campaign to resume sending. Requests sent to a stopped campaign fail with the Inactive Notify ID error.

# Manage Notify Campaign

After creating a Notify campaign, you can view and manage all your campaigns from the _Notify_ page.


<Image src="https://files.readme.io/31c7b5b5e6314add13ec89487e3b0dd913adc389035fdda431b826da3ff24137-image.png" align="center" caption="Notify Listing" border={true} />

The following table describes the columns available in the listing view.

| Column Name        | Description                                                                                                                  |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| Name               | The title of the Notify campaign, along with its unique Notify ID.                                                           |
| Channel            | The communication channels configured for the campaign.                                                                      |
| Status             | The current state of the campaign: Draft, Running, or Stopped.                                                               |
| Start date         | The date and time when the campaign was created.                                                                             |
| Created by         | The email ID of the dashboard user who created the campaign.                                                                 |
| Requests Received  | The number of API requests that CleverTap receives for the campaign, combined across all its channels.                       |
| Requests Processed | The number of requests that CleverTap successfully processes and sends to a service provider, across all its channels.       |
| Requests Failed    | The number of requests that fail during processing or while sending to a service provider, combined across all its channels. |

From this page, you can perform the following actions:

- [View Notify Campaign](doc:notify-1#view-notify-campaign)
- [Edit Notify Campaign](doc:notify-1#edit-notify-campaign)
- [Filter Notify Campaigns](doc:notify-1#edit-notify-campaign)
- [Edit Columns](doc:notify-1#edit-columns)

## View Notify Campaign

Click any campaign from the _Notify List_ page to view it.&#x20;

The following image shows the Notify campaign:

<Image src="https://files.readme.io/8011f27e41a9bb5efaee696b3f07665d39b56ae0a7fd5ba6b602be6ac5ec849f-image.png" align="center" caption="View Notify Campaign" border={true} />

The campaign opens with the following tabs:

- **Overview**: Displays a summary of the campaign setup, including the selected providers, message type, and message content for each channel. Click **Preview** on a channel card to see how the message looks. For Email campaigns that use By User Property, the preview opens the first variant, and you can select another variant from the dropdown at the top of the preview. Preview is available for the Email and WhatsApp channels only.
- **Code**: Displays the Notify ID and a sample JSON for your Notify API request. Use this tab to copy the Notify ID to trigger the message via the Notify API.
- **Stats**: Displays a comprehensive view of campaign performance. For more information, refer to [Notify Stats](doc:notify-stats).
- **Logs**: Displays a per-message delivery log for the campaign. For more information, refer to [Notify Logs](doc:notify-logs).

## Edit Notify Campaign

You can edit a _Running_ or _Draft_ Notify campaign.

- **Draft**: Changes are saved to the existing campaign, and the Notify ID remains unchanged. You can add or remove channels if the campaign has multiple channels.
- **Running**: You can edit the message content, change the service provider, add channels, and pause or resume channels. You cannot remove a channel or change the message type of an Email channel. Once you publish, the changes apply to new messages, and the Notify ID remains unchanged.

<Callout icon="📘" theme="info">
  #### Changing the Service Provider

  If you change the service provider of an SMS or WhatsApp channel, CleverTap resets the message content to the default after your confirmation.
</Callout>

## Filter Notify Campaigns

Use the **Filters** panel on the Notify dashboard to narrow results and quickly find the campaigns you need.


<Image src="https://files.readme.io/ceddc0c65c70e1069d67d575940d2eb0ca7c8b86a2525d227a524b61e740ac15-image.png" align="center" caption="Filter Notify Campaign" border={true} />

You can toggle between **Active** and **Archived** campaigns:

- **Active**: Includes campaigns in Running, Draft, or Stopped states.
- **Archived**: Includes campaigns you have archived for reference. To make changes
  to an archived campaign, unarchive it first.

You can filter campaigns by:

- **Status**: Available for Active campaigns only. Not shown when the _Archived_ tab is selected.
- **Time Period**: Select a date range to filter campaigns by creation date.
- **Created By**: Filter campaigns by the email ID of the dashboard user who created the campaign. The default view shows campaigns created by all users.
- **Channels**: Filter campaigns by the configured channels: Email, SMS, or WhatsApp. A campaign with more than one channel appears when you select any one of its channels. The default view shows campaigns for all channels.

## Edit Columns

The _Edit Columns_ option allows you to customize which columns appear in the campaign listing and in what order. The following image shows the _Edit Column Order_ page:&#x20;

The following image shows how to edit columns:


<Image src="https://files.readme.io/3717dbdccaef936df60d70ca25cd1a227099110554daed1f6838e5048733ea03-2026-11-19_19-11-31_1.gif" align="center" caption="Edit Columns" border={true} />