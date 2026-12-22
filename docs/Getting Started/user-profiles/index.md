---
title: User Profiles
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  title: ''
  description: ''
  robots: index
---
# Overview

After integrating our SDK, the platform creates a user profile for each person who launches your app or visits your website.

<Image src="https://files.readme.io/fb9b378-1_User_Profile.png" alt="1423" align="center" border={true} />

A CleverTap user profile has a set of default fields, such as email, phone number, and language. You can also extend the default user profile by adding custom fields that are specific to your business. 

> 👍 Custom Profile Field Example
>
> If you offer a subscription service in your app, you can create a custom profile field to track what type of plan the user purchased.

<Image src="https://files.readme.io/908f59f-2_User_properties.png" alt="685" align="center" border={true} />

The benefit of adding more information to a CleverTap user profile is the ability to:

* Create a user segment for people who have a specific profile property you define, then build a campaign to engage that segment.
* Personalize your campaign messaging with information.
* [Personalize your app](https://developer.clevertap.com/docs/app-personalization) based on information from that person's CleverTap user profile.

# User Profile Data Model

A CleverTap user profile consists of three parts:

* Identifiers: Each user profile is given a unique CleverTap ID. You can also add additional identifiers to recognize the user, such as email, phone number, Facebook ID, or a custom identifier.
* Properties: Information stored about the user, such as age, gender, device, and location. You can also extend the default user profile by adding custom fields that are specific to your business.
* Events: This is a log of actions taken by a user in your app, such as a product viewed, a video watched, or an item added to cart.

## User Profile Types

The CleverTap user profile type changes automatically depending on the information set in it. A user profile can only belong to one type.

* Anonymous: Anonymous profiles do not contain uniquely identifiable information about the user.
* Identified: Identified user profiles (also referred to as Addressable profiles) can be reached either via email or push notifications. They contain uniquely identifiable information, such as email addresses or user IDs.

### User Scenarios for Anonymous Profiles

When tracking anonymous profiles, CleverTap aims to retain as many guest events as possible. The following scenarios explain how anonymous profiles are logged in the system.

**Scenario 1**\
Anonymous user X performs event A from desktop A > Logs in > Performs event B.

**Scenario 2**\
The same user now uses a separate browser and performs event A anonymously > Logs in (as the same user) > Performs event B. Event B will be mapped to this user X. 

In scenario 2, all events that occur before the user identifies themselves are mapped to an anonymous profile. All events post-login are mapped to user X and are visible on the profile. As a best-case scenario, the platform shows all the events on the same user X except that any events done in anonymous mode are shown in gray; these grayed-out events will not be considered for analytics or segmentation. Events before the login event will not be remapped to user X because they occur in anonymous mode.

Since the user has performed the events anonymously, we consider this user as a different user, even though this is mapped to an already existing identified profile.

# Updating the User Profile

Adding user properties to your profiles can help you enrich your user data, better segment your audience, and hyper-personalize your messages. CleverTap provides several methods for updating user profile properties. By leveraging these methods, businesses can effectively engage with users and drive growth. The following are the different ways to update user profile properties on the CleverTap dashboard:

* [Update User Profile via SDK](doc:user-profiles#update-user-profile-via-sdk)
* [Update User Profile via API](doc:user-profiles#update-user-profile-via-api)
* [Upload CSV File](doc:user-profiles#upload-csv-file) 
* [Import User Profiles via SFTP](doc:user-profiles#import-user-profiles-via-sftp)
* [Track an Event from the SDK](doc:user-profiles#track-an-event-from-sdk)

## Update User Profile via SDK

You can use the CleverTap SDK to update user profiles and further enrich them to send personalized campaigns. The `Onuserlogin` method is used to identify individual users on a device. However, if additional user properties such as gender and date of birth are required, the profiles can be updated using the `profilePush` method.

For more information, refer to [Update User Profile via SDK](https://developer.clevertap.com/docs/concepts-user-profiles#updating-the-user-profile).

## Update User Profile via API

You can also update user profile properties using CleverTap's RESTful API. The API allows you to update user profiles at scale. To do so, use the CleverTap API to update the user profile property. The CleverTap server receives the update and applies it to the respective user profile.

For more information, refer to [Upload User Profile API](https://developer.clevertap.com/docs/upload-user-profiles-api).

## Upload CSV File

This feature helps update user profile properties in bulk. CSV upload is a manual process that requires users to upload data directly from their local system to the CleverTap dashboard as a CSV file.

To learn more, refer to [CSV Upload](doc:csv-upload).

## Import User Profiles via SFTP

With CleverTap's Imports via SFTP feature, you can update user profile properties by importing the file to the SFTP server. SFTP import is an automated process that updates user profile properties at regular intervals, such as daily or weekly, without manual intervention.

To learn more, refer to [Imports via SFTP](https://developer.clevertap.com/docs/imports-via-sftp).

## Track an Event from SDK

With CleverTap events, you can track every action users take in your app or on your website. After the event is triggered, the user profile is automatically updated with the latest property value. The CleverTap server receives the event and updates the user profile property.

For more information, refer to [Update User Profile](https://developer.clevertap.com/docs/events#custom-events).

# Mark a User Profile as a Test Profile

CleverTap provides a test user profile feature to update the user profile to a test profile. This feature helps with the following:

* Test messages (including personalized messages) before sending them to the target audience
* Test user segmentation

To mark a particular user profile as a test profile:

1. Select the required profile from the *Find People* page.
2. Select *Mark as test profile* from the *Profile* page.

<Image src="https://files.readme.io/ede8cf9-Test_Profile.png" alt="Mark as Test Profile" align="center" border={true} />

When we mark the user profile as a Test profile, the CleverTap server receives the event and updates the user profile with an additional property, `ct_is_test_user`, with the value `Yes`. The `ct_is_test_user` property is of type String.

## Exclude Users from the Control Group

You can exclude specific users from being placed in a control group by selecting the **Exclude user from all control groups** setting in their user profile.

This setting ensures that the selected users are always included in campaigns and never placed in control groups for A/B tests or split delivery experiments.

> 📘 Limit
>
> You can exclude up to 20 profiles using this setting.

This feature ensures that certain high-priority users or test accounts receive all campaign variations without exclusion.

<Image alt="Exclude Users from Control Groups" align="center" border={true} src="https://files.readme.io/592b966226b6bc53ffcfb96a69570c8b9cd3b51efd3466b287fd474ebaaf8f04-image.png">
  Exclude Users from Control Groups
</Image>

# Engage a Device

The Device Fields tab lists the devices associated with a user profile. You can send a message directly to a specific device from this tab. This allows you to reach a single device with a mobile or web push notification without creating a campaign.

<Callout icon="📘" theme="info">
  ### Availability

  Engage a Device is available only with the new user profile experience.
</Callout>

## Before You Begin

* Ensure the new user profile experience is enabled for your account.
* Ensure you have permission to send messages to devices. If you do not have access, the dashboard displays the message "You don't have permission to send a message to this device."

## Send a Message to a Device

To send a message to a device:

1. Go to the user profile of the user you want to engage.
2. Click the _Device Fields_ tab.
3. Locate the device you want to engage, then click **Engage** to confirm.
4. On the full-screen engage page, select the message type:
   * **Mobile push**: Select a push template to use for the message.
   * **Web push**: Configure the web push message.
5. Review the message and click **Send Action.**

The following table describes the supported message types:

| Message Type | Description                                                    |
| ------------ | -------------------------------------------------------------- |
| Mobile push  | Sends a push notification to the device using a push template. |
| Web push     | Sends a web push notification to the device.                   |

# System User Properties

System user properties are derived from user information your application receives after integrating the CleverTap SDK.

<Image src="https://files.readme.io/722dc07-Test_user_Segments.png" alt="1188" align="center" border={true} />

The following are the system user properties available in CleverTap:

* Name
* Email
* Identity
* Phone
* Gender
* DOB
* Timezone
* MSG-email
* MSG-push
* MSG-sms 
* MSG-whatsapp

> 📘 Calculating Age
>
> If the `birthday` or `DOB`is available as a profile property, CleverTap automatically calculates the age for the user profile.

Using _Age_, you can create and target segments, such as all users aged 25 to 30.

<Image src="https://files.readme.io/63927fe-Screenshot_2019-10-22_at_6.26.26_PM.png" alt="1934" align="center" border={true} />

## Reserved Custom User Property for Promotion Users

If your account has the Promotion add-on, CleverTap adds the reserved custom property `ct_loyalty_ledger` to your user profiles after you enable the user property setting for a wallet. CleverTap updates this property automatically when a user's loyalty activity changes. You cannot create, edit, or overwrite it through the API, SDK, dashboard, or CSV upload. The property is nested. It uses 1 of the 5 root keys available for nested properties in your account and counts toward the 256-custom-user-property limit.

The following image shows the reserved custom user property:&#x20;

<Image src="https://files.readme.io/5b83b3812a50ed8dd126e702dfa646cc413aace2438227b27052b68006142bfa-image.png" alt="Reserved Custom User Property" align="center" caption="Reserved Custom User Property" border={true} />

The following table describes the loyalty property:

| Property            | User Property Type | Description                                                                                                                                                                                   |
| ------------------- | ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ct_loyalty_ledger` | Nested             | Stores the user's loyalty ledger. Each wallet has its own branch, identified by the wallet ID. CleverTap adds this property only after you enable the user property flag at the wallet level. |

## Loyalty Ledger Data Points

The following table lists the data points that CleverTap stores for each wallet under `ct_loyalty_ledger`:

| Data point             | Type                  | Description                                                                                                                                         |
| ---------------------- | --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `active_points`        | Float                 | The current active balance of the wallet.                                                                                                           |
| `points_expiring_soon` | Float                 | The sum of points in the nearest expiry group.                                                                                                      |
| `earliest_expiry_date` | Date (epoch, seconds) | The expiry date of the nearest expiry group, in the account time zone. CleverTap writes this value only when the user has points that are expiring. |
| `net_credited_points`  | Float                 | The total credited points minus the total reversed points.                                                                                          |
| `net_redeemed_points`  | Float                 | The total redeemed points minus the total refunded points.                                                                                          |
| `expired_points`       | Float                 | The total points that have expired to date.                                                                                                         |

### Loyalty Ledger Behavior

The following points describe how CleverTap stores and updates loyalty ledger data:

- CleverTap updates a wallet each time the ledger changes (credit, debit, reversal, refund, or expiry) and stores the latest value.
- `net_credited_points` and `net_redeemed_points` can decrease after a reversal or refund. A segment that filters on these values can lose users later.
- `points_expiring_soon` and `earliest_expiry_date` always describe the nearest expiry group. Values are accurate to wallet rounding rules.
- A user has a wallet branch only after the wallet's first loyalty activity. Users without activity have no wallet keys.
- You can sync up to 3 wallets per account.

# Encrypt User Profile Data

You can encrypt your PII data to meet your security and audit requirements. Currently, you can encrypt this data on the schema page.

<Image alt="View Encrypted Profile Data" align="center" border={true} src="https://files.readme.io/6f55235803684c1f6dc6de7e964d7c46e6aa01b0052ded01adfe47de33d4c2f7-image.png">
  View Encrypted Profile Data
</Image>

# FAQs

This section provides answers to some commonly asked questions about User Profiles.

### What is the difference between a User not reachable and a Profile not reachable error?

These errors mean the following:

**User not reachable**: This error is raised when the qualifying device is unreachable on the selected communication channel. For example, if a user performs a qualifying action on the web for a mobile push live campaign.

**Profile not reachable**: This error occurs when the qualifying profile is unreachable via the selected communication channel. For example, a user blocks push notifications on iOS but qualifies for a campaign. This user does not receive the campaign and is marked as a non-reachable profile.

### What is a Duplicate Platform ID error?

The _Duplicate Platform ID_ error occurs in one of the following scenarios:

* When a single token is assigned to multiple profiles, both profiles qualify for the campaign. CleverTap sends the notification to the first qualifying profile, and the other profile is marked as a _Duplicate Platform ID_.
* When the same mobile number is assigned to multiple profiles, they qualify for the campaign. Only one profile receives the notification; the other profiles are marked as a _Duplicate Platform ID_.
