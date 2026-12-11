---
title: Schema
excerpt: Learn how to add, describe, mask, and manage your events and properties.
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

A schema is a framework for maintaining, organizing, and structuring your data. It enforces rules that protect data integrity, so you avoid data quality issues later. Schema standardizes your data before you begin using it, saving manual effort and reducing tracking costs over time.

The _Schema&#x20;_&#x70;age provides a single place to manage your events and user properties, with System and Custom views for each. It enforces standardization of incoming data and prevents duplication or corruption, so your campaigns, journeys, and analytics work from accurate data.

On the Schema page, you can do the following:

- **Generate descriptions with AI**. CleverAI suggests a description for each custom event, event property, and user property. You can accept, dismiss, or edit the suggestion so your team understands every data point without having to write each description from scratch.
- **View which properties are masked**. The Masked column shows Yes or No for each property, so you can identify masked properties at a glance.
- **Customize the table**. You choose which columns to show and in what order, search by name, and filter the list. You see details such as type, status, data retention period, data points, and creation date at a glance.
- **Discard and restore**. The discard confirmation explains the impact before you act: active engagements that use the item stop, and you can restore it after 24 hours.
- **Act in bulk**. Select multiple items to define, discard, or restore them, mask or encrypt properties, link events to user properties, or set the data retention policy for events, all in one step.
- **Export your data**. You can download events or events with their properties as a CSV file, and download user properties with a single click.

# AI Schema Descriptions

CleverTap uses AI to write clear, consistent descriptions for your custom events, event properties, and user properties. CleverTap also uses these descriptions in AI features such as Prompt-to-Segmentation, Prompt-to-Analytics, and Prompt-to-Journeys, so accurate descriptions improve the results that you get from them.

You can generate descriptions for a single item or for all your items at once. AI-generated descriptions appear with a <img src=https://files.readme.io/91d3ae5016ebe18ffb514c40cb85fd5f9b2ec52301c9a276d3d5cdb0f7fa4a67-image.png valign=“middle” height=“25”> icon in the Description column.

## Generate a Description for a Single Item

To generate a description for one custom event, event property, or user property, perform the following steps:

1. Go to _Settings_ > _Schema_ and open the relevant tab, for example, _Events_ > _Custom_.
2. On the row of the item, click **Add Description**. For an event property, first click **View Properties** for the event.
3. In the description dialog, review the suggestion under _Suggested_.
4. Click **Accept** to use the suggestion, or **Dismiss** to discard it and write your own.
5. Edit the text if needed. A description can have up to 280 characters.
6. Click **Save**.

CleverTap also shows a suggestion when you click the description field while adding an event or property.

## Generate Descriptions in Bulk

To generate descriptions for all your custom events and properties at once, perform the following steps:

1. Go to _Settings_ > _CleverAI_ > _Agents_.
2. Select **AI Schema** and make sure the agent is enabled.
3. Under _Schema Description_, click **Generate**.

While CleverTap generates the descriptions, the status shows _Generating_. Click _Go to Schema&#x20;_&#x70;age to view or review the descriptions. A banner on the _Schema_ page indicates that CleverTap is generating descriptions. Items that do not yet have a description show _Not generated yet_.

For more information, refer to the following sections:

- [AI Schema Descriptions for Custom Events](doc:schema#ai-schema-descriptions-for-custom-events)
- [AI Schema Descriptions for Event Properties](doc:schema#ai-schema-descriptions-for-event-properties)
- [AI Schema Descriptions for User Properties](doc:schema#ai-schema-descriptions-for-user-properties)

## Filter by Description Status

Use the Description Status filter to find events or properties based on how their description was created and whether an AI-generated description still needs your review. For example, you can list every event that has no description, or review all AI-generated descriptions waiting for approval.

The Description Status filter is available on the following tabs:

- **Events:&#x20;**&#x43;ustom and Composite
- **Event properties:&#x20;**&#x43;ustom and Composite
- **User properties:** Custom

### Apply the Filter

1. Open th&#x65;_&#x20;Filter_ panel.
2. Under _Description_ _Status_, select one or more options.
3. Click **Apply**.

### Description Status Options

The following table describes each option in the _Description Status_ filter.

| Option                        | Description                                                                                                                       |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Manually Added                | The item has a description. This includes descriptions that you wrote or edited, and AI-generated descriptions that you reviewed. |
| No Description                | The item has no description. The Description column shows "Not generated yet".                                                    |
| AI-Generated - Reviewed       | An AI-generated description exists, and you reviewed and saved it without changes.                                                |
| AI-Generated - Pending Review | CleverTap generated the description using AI, and it is awaiting your review.                                                     |

## Review AI-Generated Descriptions

After CleverTap generates the descriptions, review each one on the _Schema_ page. Click **Review Description** on the row of the item to save or edit the description.

The following image shows the _Review Description_ option:

<Image src="https://files.readme.io/9e4f82a1235eeadd8d2bb641ef064f3c1743b19c048552ed4a7ae7e4c873925b-2026-12-01_20-23-22_1.gif" align="center" caption="Review Description" border={true} />

Items with the _AI-Generated - Pending Review_ status display a **Review Description** button. To review a description:

1. Filter the list b&#x79;_&#x20;AI-Generated - Pending Review_.
2. Click **Review Description** for an item.
3. Review the description. Edit it if needed.
4. Click **Save**.

The following table describes the status after you save.

| Action                               | Resulting Status        |
| ------------------------------------ | ----------------------- |
| Save the description without changes | AI-Generated - Reviewed |
| Edit the text and save               | Manually Added          |

Closing the review window without saving keeps the item in _Pending Review_.

# Events

You can view your events under _Settings > Schema > Events_. This page displays all the events you are working with and lets you edit or discard them, search for them, and filter them.

The _Events_ schema has six tabs:

- [Custom events](https://docs.clevertap.com/docs/schema#section-custom-events)
- [System events](https://docs.clevertap.com/docs/schema#section-system-events)
- [Conversion event](https://docs.clevertap.com/docs/schema#section-conversion-event)
- [Qualifying event](https://docs.clevertap.com/docs/schema#section-qualifying-event)
- [Alias Property](doc:schema#alias-property)
- [Composite Events](doc:composite-events)

# System Events

System events are tracked automatically. CleverTap can configure system events, enabling businesses to monitor and analyze user actions within the application. However, some businesses may not immediately need certain system events, resulting in potentially avoidable expenses. CleverTap allows businesses to configure those unused system events, providing a seamless process to address this issue.

## Configure System Events

To configure the tracking of system events:

1. Navigate to _Settings_ > _Schema_ > _Events_ from the CleverTap dashboard.
2. Select the event you want to configure from the _System events_ tab.
3. Click the ![](https://files.readme.io/fb90f6a-Ellipsis.png) icon and select _Enable/Disable_ from the list.


   <Image src="https://files.readme.io/217303231df835c4c47c2f172204eab564d47b9736551bcec76a36a125be2b7f-image.png" align="center" width="65%" caption="Disable Tracking UTM Visited" border={true} />

Currently, you can enable or disable tracking for the following events from the CleverTap dashboard:

<details>
  <summary>Push Impression</summary>

The Push Impression event is tracked when a push notification sent from CleverTap is delivered to a user’s device. After the Push Impressions toggle is enabled, the CleverTap SDK starts recording an event whenever a push notification sent via CleverTap is delivered to the user’s device.

The _Push Impression_ event has its own properties, and users can configure these optional event properties to optimize costs.

To do so:

1. Navigate to _Settings_ > _Schema_ > _Events_ from the CleverTap dashboard.
2. Select the _Push Impressions_ event from the _System&#x20;_&#x74;ab.
3. Click the <img src=https://files.readme.io/335c881155f95ec956efade7daacf74832ec3e6a0ec48590e7c62104e4d6ca33-image.png valign=“middle” height=“25”> icon and select _Setup push impressions_ from the list.
4. Turn on the **Mobile Push** toggle, then click **Save**. The _Push Impressions tracking enables the_ message to be displayed on the screen.


   <Image src="https://files.readme.io/0bdd95889167b7777b91410b5e18a883368e270f76a5af89e13d1634d19e66f8-2026-11-16_14-26-36_1.gif" align="center" caption="Enable Push Impressions" border={true} />

### Disable Event Property Tracking

Users can disable tracking for some _Push Impression_ event properties in the CleverTap dashboard. However, there are a few Push Impression event properties that you cannot disable tracking for. These are listed as follows:

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Property
      </th>

      <th>
        Property Description
      </th>

      <th>
        Configurable
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        `wzrk_push_amp`
      </td>

      <td>
        Indicates whether push amplification is enabled.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_pn`
      </td>

      <td>
        Indicates whether the push notification is sent from CleverTap.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `CT Source`
      </td>

      <td>
        Specifies the source of the CleverTap campaign.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_id`
      </td>

      <td>
        Specifies the CleverTap campaign ID associated with the notification.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_pid`
      </td>

      <td>
        Specifies the unique ID for the push notification.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_pivot`
      </td>

      <td>
        Indicates the variant used in the A/B test campaign.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_acct_id`
      </td>

      <td>
        Specifies the CleverTap Account ID.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `CT App Version`
      </td>

      <td>
        Indicates the version of the CleverTap App.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_dt`
      </td>

      <td>
        Specifies the delivery type for the notification.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_acts`
      </td>

      <td>
        Refers to the CTA button included in the notification.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_pn_h`
      </td>

      <td>
        Indicates the RenderMax health status of the push notification.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_pn`
      </td>

      <td>
        Indicates that the notification is sent from CleverTap, if present.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_bp`
      </td>

      <td>
        Displays an image in the notification if the URL is present.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_sound`
      </td>

      <td>
        Plays the default or custom Android notification sound if present.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `nt`
      </td>

      <td>
        Displays the notification title; defaults to app name if absent or empty.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `nm`
      </td>

      <td>
        Displays the notification body; ignores the notification if absent or empty.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_dl`
      </td>

      <td>
        Opens the specified deeplink when the notification is clicked, if present.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_d`
      </td>

      <td>
        Ignores the notification if this key is present.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `ico`
      </td>

      <td>
        Displays the small notification icon from the specified URL if present and not empty.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_pivot`
      </td>

      <td>
        Identifies the variant type in A/B testing if present and not empty.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_rnv`
      </td>

      <td>
        Raises the Push Impressions event if present and not empty.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_nms`
      </td>

      <td>
        Displays summary text with the image if present and not empty.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_st`
      </td>

      <td>
        Displays subtitle text next to the app name if present and not empty.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_clr`
      </td>

      <td>
        Applies the hex color to the small icon and app name (on Android versions below Pie) if present and not empty.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_bpds`
      </td>

      <td>
        Indicates the image rendering status with the following values:

        <ul><li> NO\_IMAGE- No image included</li>
        <li>SUCCESS- Image downloaded successfully</li>
        <li> NO\_NETWORK- Image included but no network connectivity</li>
        <li> DOWNLOAD\_FAILED- Image download failed due to an external error</li></ul>
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_cid`
      </td>

      <td>
        Refers to the channel ID used for the push notification.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_mutable_content`
      </td>

      <td>
        Enables rendering of rich push notifications via the extension class when set to true.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_bi`
      </td>

      <td>
        Specifies the badge icon to be displayed in the push notification.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_bc`
      </td>

      <td>
        Specifies the badge count to be shown on the app icon.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `Campaign Type`
      </td>

      <td>
        Indicates the campaign’s channel type (for example, Push, Email, SMS).
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_ttl`
      </td>

      <td>
        Specifies the time-to-live (TTL) for the notification.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_ttl_s`
      </td>

      <td>
        Specifies the time-to-live for the notification in seconds.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_cts`
      </td>

      <td>
        Records the timestamp when the notification is clicked.
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_ck`
      </td>

      <td>
        Defines the collapse key (typically a timestamp) for the notification.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_collapsible`
      </td>

      <td>
        Specifies whether the notification is collapsible.
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_category`
      </td>

      <td>
        Specifies the notification category for APNS (iOS only).
      </td>

      <td>
        Yes
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_interruption_level`
      </td>

      <td>
        Sets the interruption level on APNS (iOS only).
      </td>

      <td>
        No
      </td>
    </tr>

    <tr>
      <td>
        `wzrk_relevance_score`
      </td>

      <td>
        Assigns the relevance score on APNS (iOS only).
      </td>

      <td>
        No
      </td>
    </tr>
  </tbody>
</Table>

To disable the tracking of Push Impression event properties:

1. From the _System events_ tab, click the _Properties_ hyperlink. The Push Impressions properties list opens.


<Image src="https://files.readme.io/21662212a79fd83b02538c45d95d24356d9e81b0243315037425a35986ef248a-image.png" align="center" caption="Push Impression Properties" border={true} />

The following image shows the Push Impressions list:

![](https://files.readme.io/c3a77a7aa79c2aa9ca4550c4b07011febf9da0929b1d27ea5ce8dc589f27691a-image.png)

2. Select the configurable property, click the <img src=“https://files.readme.io/c009b0043a346f6fcb7c8aba44fae8310c462f97b19917b74e12233eeb80327e-image.png” valign=“middle” height=“30”> icon, and select _Enable Property_ from the list. The _Enable property tracking_ pop-up opens.


<Image src="https://files.readme.io/53a457b0f0e50a627b77fa8fed78d8eba5fea637542e77206ede342bd47aad58-2026-11-16_14-44-04_1.gif" align="center" caption="Enable Property Tracking" border={true} />

3. Click **Disable** to confirm your action. The _Property tracking successfully disabled_ message displays on the screen. The status of the event property changes to _Active_. Once disabled, you can enable tracking later by clicking the icon and selecting **Enable Property** from the list.

<Callout icon="📘" theme="info">
  ### Key Points to Remember

  The following are some of the points to consider when configuring the _Push Impressions_ event:

  - The event property tracking feature is not available for required properties.
  - The **Status** is always _Active_ for mandatory properties.
  - The tracking of configurable properties is enabled by default for new (new users of CleverTap dashboard) or returning users (existing users who turned off push impression feature) of Push Impression feature.
  - For existing users, the tracking of event properties remains as is. However, they have the additional capability to enable/disable tracking for the same.
</Callout>

</details>

<details>
  <summary>Web Session Started</summary>

This is a web entry event similar to the App launched event. This event refers to the event triggered when a user starts a session or engages with your website. This event is recorded in two cases:

- When a user opens a webpage.
- When a user reloads the browser after 20 minutes of inactivity.

<Callout icon="📘" theme="info">
  ### Default Behavior

  This event is disabled by default for all customers and can be configured by the customers. When enabled, it captures the unique visitors to the website in a particular session.
</Callout>

</details>

<details>
  <summary>UTM Visited</summary>

The _UTM Visited_ event is triggered when a user clicks a link from a marketing campaign that includes a UTM parameter. This event is also tracked when a CleverTap-integrated attribution platform, such as AppsFlyer or Branch, sends this information to CleverTap. This event is recorded for your marketing campaigns from external sources, such as Google Ads or Facebook.

<Callout icon="📘" theme="info">
  ### Default Behavior

  The UTM Visited tracking is ON for new customers by default. For existing customers, the tracking of _UTM Visited_ remains as is. However, they can enable or disable the same.
</Callout>

</details>

<Callout icon="📘" theme="info">
  ### Configuring Other System Events

  For the remaining system events, you can only change the DRP.
</Callout>

# Custom Events

Custom events are events you can define, edit, remove, and more. These are your app events that you can fully control.

1. Navigate to _Settings_ > _Schema_ > _Events_.
2. Click the **Custom&#x20;**&#x74;ab.

If you have already defined your events, they are all present on this tab.


<Image src="https://files.readme.io/0075d4abcaa44674f1463a1cec46c98a41461d903f655b156789a9f270578b68-image.png" align="center" caption="View Custom Events" border={true} />

| Event Detail | Description                                                                                                                                                                                                                                                                                                                                                  |
| :----------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Event name   | The name of the event as it is displayed on the dashboard.                                                                                                                                                                                                                                                                                                   |
| Type         | There are two types:<ul> <li>Defined: Events that are part of your schema definition. </li> <li>Undefined: Events that are not defined in the schema but passed to CleverTap.</li> </ul>                                                                                                                                                                     |
| Status       | An event can have any of the following statuses:<ul> <li>Active: An event that has been passed to CleverTap. </li> <li>Inactive: An event that has not yet been passed to CleverTap.</li> <li>Discarded: An event for which all past data has been dropped. Any future data that is passed for the event with the same name will also be dropped.</li> </ul> |
| DRP          | A data retention policy defines the length of time data is retained.                                                                                                                                                                                                                                                                                         |
| This month   | The number of occurrences of the event in the current month.                                                                                                                                                                                                                                                                                                 |
| Last month   | The number of occurrences of the event in the previous month.                                                                                                                                                                                                                                                                                                |
| Count        | A count can be an event, event property, or a user property update.                                                                                                                                                                                                                                                                                          |
| Properties   | Attributes that provide additional context around the event. For more information, refer to [Event Property](https://docs.clevertap.com/docs/schema#section-event-property).                                                                                                                                                                                 |

## Add Custom Events

You can add an event from the _Custom events_ tab.

1. Navigate to _Settings_ > _Schema Events_ > _Custom events_.
2. Click the **Add Custom Event** button to add an event.
3. Add the event name. This name must be unique in the schema.

<Image src="https://files.readme.io/8910156eee00ab5e9947f086cbfe6f85f6b84a63cdfdcf74143726b9eb7ea626-image.png" align="center" caption="Add a Custom Event" border={true} />

## Edit Event

The name cannot be changed after the event is published.

1. Click the edit icon on the event row.
2. Edit the event name.
3. Click the checkmark.

## Set Data Retention Policy

The Data Retention Policy (DRP) retains an event for the specified period, then automatically discards it. Your subscription plan determines the default DRP limit.

1. Navigate to _Settings_ > _Schema_ > _Events_.
2. From the System Events tab, click the ![](https://files.readme.io/fb90f6a-Ellipsis.png) icon on the event row and click **Set Data Retention Policy (DRP)**.
3. Select _Custom_, then enter your specific time limit.

<Callout icon="📘" theme="info">
  ### CleverTap Essentials Plan Limit

  The default DRP for CleverTap Essentials Plan users is one year, which cannot be changed.
</Callout>

4. Click **Save**.


<Image src="https://files.readme.io/359c7d33efcc6ab0da49f15c4a1060940d853cf17d4f675557eeca1753ee3dbd-image.png" align="center" caption="Custom DRP Selection" border={true} />

**DRP Change Propagation Time**

- DRP modifications (for example, reducing or increasing the retention period) are not immediate.
- Changes made to the DRP take effect after 24 hours.

Because purging occurs after 16 days, users must plan DRP changes well in advance when using DRP to manage specific data lifecycle events (for example, deleting incorrect uploads).

## Discard Event

You can discard an active event from the schema. You can still see the event row in the schema; however, the event is marked as discarded. After discarding, CleverTap removes the data 16 days later. However, you can choose to restore the discarded event after 24 hours. For more information, refer to [Restore Events](doc:schema#restore-event).

<Callout icon="❗️" theme="error">
  ### Caution When Discarding an Event

  You can discard only an active event. Discarding an event purges all data for that event and drops any future incoming events with the same name. This action impacts your schema. A discarded event can be restored, but only after 24 hours.
</Callout>

1. Click the ![](https://files.readme.io/fb90f6a-Ellipsis.png) icon on the event row.
2. Click **Discard**.

The following image shows the _Discard_ option for an event:


<Image src="https://files.readme.io/fdba3e48e7c439704937162a593233981c75691786bfea8346ff97e73fa0d73f-image.png" align="center" caption="Discard an Event" border={true} />


3. Click **Discard** after checking the confirmation window.

   The following image shows the _Discard_ confirmation window:

   <Image src="https://files.readme.io/0b3c14cfaeb107ee4e684a8309b457989e57b5417d7f8df1d5379497dade0ca7-image.png" align="center" caption="Confirmation Window for Discard" border={true} />

<Callout icon="📘" theme="info">
  ### Discard Access

  Only admin users can discard events, event properties, and user properties.
</Callout>

### AI Schema Descriptions for Custom Events

The system now automatically generates clear, consistent descriptions using AI whenever a description field is clicked when creating or updating a custom event. You can choose to _Accept_ or _Dismiss_ the generated description. After accepting it, you can edit the description if needed.

The following image shows the AI Schema description for Custom Events:


<Image src="https://files.readme.io/6147c4ee7ad8cace011e15f99371a2b81d4fa354ef8ace531080f6377da27a8a-2026-11-18_12-12-09_1.gif" align="center" caption="AI Schema Description for Custom Events" border={true} />

## Restore Event

You can restore a previously discarded event, event property, or user property from the schema. Once restored, it becomes available again across Campaigns, Journeys, Analytics, and other features that use the schema.

<Callout icon="🚧" theme="warn">
  ### Cooldown Period for Restore and Re-discard

  - After you discard an item, you cannot restore it for the next 24 hours.
  - After you restore an item, you cannot discard it again for the next 24 hours.

  These measures prevent accidental or repeated changes to your schema.
</Callout>

### Restore a Single Item

1. Go to the _Custom events_ page.
2. Locate the discarded event you want to restore.
3. Click the ![](https://files.readme.io/fb90f6a-Ellipsis.png) icon on the event row.
4. Click **Restore**.
5. In the confirmation window, click **Restore**.

The following image shows the Restore option for an event:


<Image src="https://files.readme.io/ebf776837572aa190af24069fb984ab181716fe14eca24a84dd4cd8bd773b707-2026-11-16_15-22-02_1.gif" align="center" caption="Restore Custom Event" border={true} />

### Restore Multiple Items

1. Go to the Events, Event Properties, or User Properties table on the _Custom events_ page.
2. Select the discarded items you want to restore.
3. Click the <img src=“https://files.readme.io/7f9d14dd40974d188291af90ea915b28a34d1d73f95c2eeaa51ce3d50af44d44-image.png” valign=“middle” height=“30”> icon from the toolbar.
4. In the confirmation window, click **Restore**.

The following image shows the bulk Restore operation:


<Image src="https://files.readme.io/56fe2a030b344090df98ca778cd33b6408da18c2b9dd6953486e088385b37482-2026-11-16_15-32-18_1.gif" align="center" caption="Bulk Restore Discarded Items&#x20;" border={true} />

<br />

<Callout icon="📘" theme="info">
  ### Restore Access

  Only admin users can restore the discarded events, event properties, and user properties.
</Callout>

## Encrypt Event Property

You can encrypt the data for custom events to meet your security or audit requirements. CleverTap allows you to encrypt a single custom event or multiple custom events. This feature ensures that your PII data has additional security. It takes about 15 minutes to start encrypting data. The encryption will apply only to new data.

<Callout icon="🚧" theme="warn">
  ### Encryption is Irreversible

  Once data is encrypted, it cannot be marked as decrypted again. This action is irreversible.
</Callout>

### Encrypt a Single Event

To encrypt custom event data, follow these steps:

1. Click the ![](https://files.readme.io/fb90f6a-Ellipsis.png) icon on the event row.
2. Select _Encrypt_, and the _Encrypt_ window appears.
3. Click **Apply**.

### Encrypt Bulk Events

To encrypt multiple custom event data, follow these steps:

1. Select the required events from the list.
2. Click the Encrypt icon at the top. The _Encrypt_ window appears.
3. Click **Apply**.

# Mask Event Data

Apply masking to event properties in CleverTap to protect sensitive information and meet your organization’s data security and compliance requirements. This feature ensures that Personally Identifiable Information (PII) is hidden by default and only visible to users with the appropriate [role-based access](doc:role-based-access-control).

<Callout icon="📘" theme="info">
  ### Access Control

  Only dashboard users with Admin access can mask custom events or user properties.<br />Non-Admin roles do not have permission to apply masking to any values.
</Callout>

Use masking when you want to:

- Restrict visibility of confidential data such as emails, phone numbers, or payment IDs.
- Ensure compliance with data privacy regulations like the General Data Protection Regulation (GDPR).
- Enforce internal policies using role-based access controls.

CleverTap provides two ways to mask event properties:

- [Mask Custom Event Property](doc:schema#mask-custom-event-property): Manually mask a specific custom event property.
- [Mask Bulk Custom Event Properties](doc:schema#mask-bulk-custom-event-properties): Mask multiple properties of a single custom event simultaneously for faster setup.

CleverTap masks the property in the background, and the Masked column then shows Yes. For details on what masked values look like and who can view them, refer to [PII Masking](doc:masking).

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  Only Admin users can mask custom event or user properties. To enable PII masking for your account, contact your Customer Success Manager or raise a support ticket.
</Callout>

## Mask Custom Event Property

To mask a single property, such as a user name or email, you can apply the masking action directly from the event properties table.

To mask a single property:

1. Go to _Settings_ > _Schema_ >_Events_ > _Custom events_.
2. Click the _Properties_ hyperlink for the relevant custom event.
3. Click the ![](https://files.readme.io/fb90f6a-Ellipsis.png) icon, next to the property name and select **Mask**.
4. In the confirmation dialog, click **Mask**.

The following image shows the _Mask_ option for an event:


<Image src="https://files.readme.io/8100476ab89f4e1f9c2b1316925a9412150c9c9682c14a69aef3c053c4aba08a-image.png" align="center" caption="Mask an Event" border={true} />

This action masks the complete value of selected properties. Only users with the required [role-based access](doc:role-based-access-control) will be able to see or unmask the full values of masked properties.

Once confirmed, CleverTap begins masking the selected property in the background. The process typically completes within a few minutes.

## Mask Bulk Custom Event Properties

To mask multiple properties in a custom event, you can mask them all at once to streamline configuration.

To mask multiple properties:

1. Go to _Settings_ > _Schema_ > _Events_ > _Custom events_.
2. Click the _Properties_ hyperlink for the relevant custom event.
3. Select the checkboxes next to the properties to mask, then click the <img src=“https://files.readme.io/3017cb5bd378970e0944ee877e0113a37f62b57fe8f67cbf9ffcf784c710f418-image.png” valign=“middle” height=“30”> icon to mask properties in bulk.
4. In the confirmation dialog, click **Mask**.

The following image shows the bulk Mask action:

<Image src="https://files.readme.io/f76ce7c3f9134814a2820cf6d04d85d1e0362401ee94883c15031041bcd9c360-2026-11-16_15-45-54_1.gif" align="center" caption="Mask Properties in Bulk" border={true} />

This action masks the complete value of selected properties. Only users with the required [role-based access](doc:role-based-access-control) will be able to see or unmask the full values of masked properties.

<Image src="https://files.readme.io/ebad65c9d791a15ae65099da746df83b2e9071c7bb4caa370da64d75d9a71974-image.png" alt="Masked property queued for processing" align="center" caption="Masked property queued for processing" border={true} />


Once confirmed, CleverTap starts the background process. Within a few minutes, values for all masked properties will be replaced with placeholders.

# Define Event

Events passed to CleverTap but not defined are marked as undefined events. You can define these events from the event row. Defining an event marks it as recognized in the schema; therefore, when the event is received, it will not cause an error.

1. Click the ![](https://files.readme.io/fb90f6a-Ellipsis.png) icon on the event row.
2. Select _Define Event_. The new window opens.
3. Click **Define & Save**.

The following image shows the Define option for an event:


<Image src="https://files.readme.io/7b1949f608e9f56abf0aecc28dc61bc4b3d6e3e101d7d5f6a003d3ead3e6fbd8-2026-11-16_15-59-56_1.gif" align="center" caption="Define an Event" border={true} />

## Add Event Property

To add an event property:

1. Click the number of properties shown in the _Custom events_ tab.
2. Click **Add Property**, then click **Add new**.<br />You can also add an event property from the catalog by clicking **Add from catalog**. For more information, refer to [Add Columns from a Catalog](doc:catalog-data-ingestion#add-columns-from-a-catalog).
3. Enter a property name and choose the relevant property details.
4. Select the checkmark.

The following image shows the _Add property_ option for an event:


<Image src="https://files.readme.io/0d580b7e4b2f5a46ce1255478af5a5c36d9a97365ac83cb92d90f475d7ee9435-2026-11-16_16-05-21_1.gif" align="center" caption="Add Event Property" border={true} />

## Edit Event Property

You can edit any column; however, you can only edit names for unpublished event properties.

1. Click the <img src=“https://files.readme.io/d481ca538fcbecc4a5eb0facfc7f6ec67a0ae1a0725f5fa798b9aac3103ea7df-image.png” valign=“middle” height=“30”> icon on the property row.
2. Edit the property details such as Data Type, Mandatory (Yes/No).
3. Click **Save Changes**.

The following image shows the Edit property option for an event property:


<Image src="https://files.readme.io/5c05c2d901bb140c41801c965552564194c67dbc0f15277fa3ce42e4b52efea5-2026-11-16_23-09-34_1.gif" align="center" caption="Edit Event Property" border={true} />

<Callout icon="📘" theme="info">
  ### Effect of Changing the Data Type of an Event or User Property

  - If you change the user or event property's data type, then all the incoming data will be validated as per the schema definition once you publish the changes.
  - The values already present in the old data type will not change in the new data type.
  - For the users who already have the value of the user/event property in the old data type, you will have to again pass the user/event property with the value that will have a new data type.
</Callout>

## Discard Event Property

You can discard a published event property from the schema. You can still see the event property row in the schema; however, it will be marked as discarded.

1. Click the ![](https://files.readme.io/fb90f6a-Ellipsis.png) icon on the property row.
2. Click **Discard,** and a confirmation window displays.
3. Check details and click **Discard.**

The following image shows the Discard property for an event property:


<Image src="https://files.readme.io/95f9b0c650cb83f99340fabb83c0bd6f9c7d3b3ea88c3adc2452d9b58cdb51ff-image.png" align="center" caption="Discard Event Property" border={true} />

<Callout icon="❗️" theme="error">
  ### Caution When Discarding an Event Property

  Exercise extreme caution when discarding an event property. This action cannot be undone. This action has an impact on your schema because it purges all data for the discarded event property. It also drops any future incoming event property with the same name.
</Callout>

### AI Schema Descriptions for Event Properties

The system now automatically generates clear, consistent descriptions using AI whenever a description field is clicked when creating or updating an event property. You can choose to _Accept_ or _Dismiss_ the generated description. After accepting it, you can edit the description if needed.

The following image shows the AI Schema description for Event Property:


<Image src="https://files.readme.io/bee4fafa601f50c277f5efb4085a7fe65e2ebe79819bfd303e31251bd7a421e7-2026-11-18_12-17-44_1.gif" align="center" caption="AI Schema Description for Event Property" border={true} />

# User Properties

This section shows how to manage your user properties.

1. Navigate to _Settings_ > _Schema_ > _User Properties_.  All the user properties are listed on this page.
2. Click any of the properties on the user property row to see the property details.

From this page, you can also search and filter properties.

| <p>Property Detail</p>    | <p>Description</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| :------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p>Property name</p>      | <p>The name of the user property.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| <p>Type</p>               | <p>The type of property:</p><ul><li>Defined: Properties that you have added to the schema.</li><li>Undefined: Properties that you have not added to the schema and are currently receiving data.</li></ul>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| <p>Status</p>             | <p>A user property can have any of the following statuses:</p><ul><li>Active: A user property that has been passed to CleverTap.</li><li>Inactive: A user property that has not yet been passed to CleverTap.</li><li>Discarded: A user property for which all past data has been dropped. Any future data that is passed for this user property with the same name will also be dropped.</li></ul>                                                                                                                                                                                                                                                                                                                                              |
| <p>Data type</p>          | <p>This defines the data type of the user property:</p><ul><li>String</li><li>Integer</li><li>Float</li><li>Boolean</li><li>Mixed</li><li>List</li></ul>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| <p>Data type fallback</p> | <p>This includes:</p><ul><li>Drop user property: This drops the incoming property if the data type does not match.<br /><em>Note</em>: Exercise extreme caution when dropping a user property. This action cannot be undone. This action affects your schema by purging all data associated with the discarded user property. It also drops any future incoming user property with the same name.</li><li>Allow property: This allows the property even if the data type does not match.<br />An error is reported for all actions. A <em>drop</em> will have a higher severity and <em>allow</em> will have a lower severity. For more information, refer to <a href="https://docs.clevertap.com/docs/error-stream">Error Stream</a>.</li></ul> |
| Created on                | The date when the user property was created.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

# System User Properties: Locale and Language

CleverTap captures and provides specific user preferences from the device's operating system as system user properties. Locale and language reflect the user's regional and language settings. These settings are configured at the OS level, enabling you to deliver localized user experiences without additional implementation or custom attributes.

For example, when a user sets up a device and selects a preferred language or region, the SDK automatically reads this information and attaches it to the user's events.  CleverTap's predefined system user properties have a `CT` prefix, for example `CT Locale` and `CT Language`.

## Captured Properties

The SDK captures the following properties on supported platforms, including Android, iOS, and React Native. Web SDK does not support these properties.

| Property      | Description                                                           |
| ------------- | --------------------------------------------------------------------- |
| `CT Locale`   | Represents the user's regional setting, for example `en_US`, `en_GB`. |
| `CT Language` | Represents the user's language preference, for example `en`, `fr`.    |

These values are captured directly from the device operating system and follow standard formats:

- Language follows [ISO 639](link), the international standard for two-letter language codes, for example `en` for English, `fr` for French.
- Region (locale) follows [ISO 3166](link), the international standard for two-letter country codes, for example `US` for the United States, `GB` for the United Kingdom.

CleverTap stores these values exactly as received from the OS, without any normalization or transformation. This means the casing and format of the value depend on what the OS reports, and may vary across device manufacturers or OS versions.

The locale and language values are read from the device OS on every app launch. Within a single session, the values remain fixed even if the device language is changed mid-session. The updated value is reflected only on the next app launch. CleverTap updates the user profile with these values on every event, not only when the value changes.

If the OS does not provide a value for either property, the property is absent from the user profile and is not set to null. Segments or Campaigns filtered by these properties will not match users who lack them.

## Availability

Once captured, locale and language are available across the following areas on the CleverTap dashboard:

- User Profile
- Segment Builder (User Property filters)
- Find People
- Campaign targeting (By User Property)
- Personalization (Liquid Tags)
- Advanced AI features, including Prompt-to-Segmentation, Prompt-to-Analytics, and Prompt-to-Journey

The following image shows locale and language in the _User Profile&#x20;_&#x70;age:


<Image src="https://files.readme.io/b398793e3ebd63e318acbdd8a3340dac92c160d2e24a0bd9bf87a0b108af19a8-image.png" align="center" caption="Locale and Language in User Profile" border={true} />


The following image shows locale and language in the Segment Builder:


<Image src="https://files.readme.io/848568693447f7e3cab8f83be4067e4a88dcc5126633b95554102521411edad7-image.png" align="center" caption="Locale and Language in Segment Builder" border={true} />


## Verify Capture

To confirm that locale and language are captured for a user, navigate to that user's [_User Profile_ ](doc:user-profiles)page. The `CT Locale` and `CT Language` properties appear under System Properties if the SDK has reported them. If these properties are absent, verify that the device is running a supported SDK version and that the app has been launched at least once after the SDK is initialized.

## Use Locale and Language in Campaigns

You can target users by locale or language preferences when creating campaigns. Targeting  `CT Locale` lets you reach users in a specific region regardless of their language settings. Targeting  `CT Language` lets you reach users who share a language regardless of their region. Using both together lets you narrow targeting to a specific language within a specific region.

To use a locale or a language in a campaign:

1. Create a campaign.
2. In the What section, select Add Variant, then filter by User Property.
3. Select `ct_language` or `ct_locale` from the property list.
4. Define variants of the same message in different languages or for different regions.

This allows you to send messages in different languages within a single campaign and deliver localized content based on user preferences, without maintaining separate user attributes.

For example, users with `ct_language` set to `en` receive the message in English, and users with `ct_language` set to `fr` receive the same message in French.

<Callout icon="📘" theme="info">
  ### Multi-Device Behavior

  If a user uses multiple devices with different language or locale settings, CleverTap stores the value from the most recently active device. For example, if a user switches from a device set to `en_US` to a device set to `fr_FR` and opens the app, the profile updates to reflect `fr_FR`. This means the user profile always reflects the most recent locale and language information, and campaign targeting applies the updated value going forward.
</Callout>

## Use Locale and Language in Personalization

You can use these properties in personalization with Liquid Tags:

```
{{Profile.locale}}
{{Profile.language}}
```

This allows you to display different message content based on the user's language or region. For example, you can include a region-specific offer link or render a greeting in the user's preferred language within the same message template.

## Add User Property

You can now add multiple custom user properties in a single session using the multi-row property form.

### Steps to Add User Properties

Navigate to _Settings_ > _Schema_ > _User Properties_, then:

1. Select the **+Property** button to open the Add User Property form.
2. For each property, fill in:
   - **Property name** – the identifier for the user property.
   - **Data type** – String, Integer, Float, Boolean, Mixed, or List.
   - **Fallback type** – the action to take if incoming data doesn't match the selected data type (for example, Drop property or Allow property). Refer to [Schema](doc:schema) for the full list of fallback behaviors and their severity.
3. Select **+ Add row** to add another property to the same submission, or remove a row you no longer need.
4. Once all rows are filled in, select **Add properties** to save them.

<Callout icon="📘" theme="info">
  ### Duplicate Property Names

  Each row is validated as you type:

  - If a property name already exists on your account, the row shows an error and won't be saved until you rename it.
  - If the same property name is entered in more than one row of the same form, only the first instance is kept, rename the duplicate rows before submitting.
</Callout>

The following image shows the Add User Property:

<Image src="https://files.readme.io/717e21893e4b84c82a40d26f407cff57902b3ac206ef86122e3c04970e846b52-image.png" align="center" caption="Add User Property" border={true} />

### Field Configuration

| Field         | Description                                                                                                       |
| ------------- | ----------------------------------------------------------------------------------------------------------------- |
| Property name | Unique identifier for the user property. Must not duplicate an existing property or another row in the same form. |
| Data type     | String, Integer, Float, Boolean, Mixed, or List.                                                                  |
| Fallback type | Action CleverTap takes when incoming data doesn't match the selected data type.                                   |

## Edit User Property

You can edit any column; however, you can only edit names for unpublished user properties. To edit a property, click the edit icon on the property row.

1. Click the <img src=“https://files.readme.io/d481ca538fcbecc4a5eb0facfc7f6ec67a0ae1a0725f5fa798b9aac3103ea7df-image.png” valign=“middle” height=“30”> icon on the property row.
2. Edit the property name and the other details.
3. Click **Save Changes**.

<Image src="https://files.readme.io/f1f8ea1907978dd64969c4c567de9b81bf0d1b8f41db8f1e50b34243d06fb0ea-2026-11-17_11-49-02_1.gif" align="center" caption="Edit User Property" border={true} />

## Discard User Property

You can discard a published user property from the schema. You can still see the property row in the schema; however, it will be marked as discarded.

1. Click the ![](https://files.readme.io/fb90f6a-Ellipsis.png) icon on the property row.
2. Click **Discard**, and a confirmation window displays.
3. Click **Discard**.

The following image shows the Discard option for a user property:


<Image src="https://files.readme.io/4dfccebf2b14c59411a44bb7d19e2ca0e1db301f7c77f53f51f543e8c908c7fc-2026-11-17_11-52-20_1.gif" align="center" caption="Discard User Property" border={true} />

<Callout icon="❗️" theme="error">
  ### Caution When Discarding a User Property

  Exercise extreme caution when discarding a user property. This action cannot be undone. This action has an impact on your schema because it purges data for the discarded user property. It also drops any future incoming user property with the same name.
</Callout>

### AI Schema Descriptions for User Properties

The system now automatically generates clear, consistent descriptions using AI whenever a description field is clicked when creating or updating a user property. You can choose to _Accept_ or _Dismiss_ the generated description. After accepting it, you can edit the description if needed.

The following image shows the AI Schema description for user property:


<Image src="https://files.readme.io/981c882f833d5d4d121b39f90331c9756cf42280be7e59724c11b78ca3afd338-2026-11-18_12-18-51_1.gif" align="center" caption="AI Schema Description for User Property" border={true} />

## Encrypt User Property

You can encrypt the data for custom user properties to meet your security or audit requirements. CleverTap allows you to encrypt a custom user property or multiple custom user properties. This feature ensures that your PII is protected by additional security measures. It takes about 15 minutes to start encrypting data. The encryption will apply only to new data.

### Encrypt a User Property

To encrypt a user property, follow these steps:

1. Click the ![](https://files.readme.io/01a6671-Ellipsis.png) icon on the property row.
2. Select _Encrypt_, and the _Encrypt_ window appears.
3. Click **Apply**.

### Encrypt Bulk User Properties

To encrypt multiple custom event data, follow these steps:

1. Select the required properties from the list.
2. Click the Encrypt icon at the top. The _Encrypt_ window appears.
3. Click **Apply**.

## Mask a Property

You can mask the data for custom user or event properties to meet your security and audit requirements. CleverTap allows you to mask multiple custom properties. This feature ensures that your PII data has additional security.

### Mask a User Property

To mask a user property, follow these steps:

1. Click the ![](https://files.readme.io/01a6671-Ellipsis.png) icon on the property row.
2. Select _Mask_, and the _Mask_ window appears.
3. Click **Apply**.

### Mask Bulk Properties

To mask multiple custom event data, follow these steps:

1. Select the required properties from the list.
2. Click the <img src=“https://files.readme.io/3017cb5bd378970e0944ee877e0113a37f62b57fe8f67cbf9ffcf784c710f418-image.png” valign=“middle” height=“30”> icon at the top. The _Mask_ window appears.
3. Click **Apply**.

The following image shows the Mask option for multiple user properties:


<Image src="https://files.readme.io/921ee149848cd199f20caad2270f46dd62c6100bb1b91043d639dd28e2558ace-image.png" align="center" caption="Mask Bulk User Property" border={true} />

## Define User Property

Events passed to CleverTap but not defined are marked as undefined user properties. You can define a user property from the respective property row, or select multiple user properties and define them in bulk. This action marks them as recognized in the schema, and therefore, when the user property is received, it will not cause an error.

1. Click the ![](https://files.readme.io/01a6671-Ellipsis.png) icon on the property row.
2. Select _Define Property_. The confirmation window displays.
3. Click **Define & Save**.

The following image shows the _Define_ option for multiple user properties:


<Image src="https://files.readme.io/b4ebaec30f2e97c8af0a71464025d723963179c965dc4600cb280e57a6aac811-image.png" align="center" caption="Define Bulk User Properties" border={true} />

## Create Linked Event for User Property

You can link an event with a user property. This allows you to trigger campaigns, conversions, and exits based on changes in user properties. For example, a gaming app has a user property named `Game Level` that represents a user's progress in the game. You can link an event named `Game Level Upgraded` to the `Game Level`  user property. By doing so, any change in this property to a higher level will activate a campaign. The campaign will congratulate users and grant them a reward or a unique power in recognition of their achievement.

<Callout icon="📘" theme="info">
  ### Key Points to Remember

  - This feature is supported only for messaging channels such as Push, SMS, Email, In-App, Webhooks, and remarketing channels such as Google Ads and Facebook Audiences.
  - For In-App, CleverTap SDK v7.0.0 or higher is required.
  - User property updates via Journeys are not supported for this feature.
</Callout>

To link an event with a user property:

1. Navigate to _Settings_ > _Schema_ > _User Property_ from the CleverTap dashboard.
2. Click the ![](https://files.readme.io/01a6671-Ellipsis.png) icon and select _Create Linked Event_.
3. Enter the _Event Name_ and click **Create Event**.

The following image shows the Linked Event option for custom user properties:

<Image src="https://files.readme.io/0f7d0f6cb2abea9f9d57b42c8be7a577289fd7bb53ed30d744f3afc58240ab2f-2026-11-18_11-34-26_1.gif" align="center" caption="Create Linked Event" border={true} />

<Callout icon="📘" theme="info">
  ### **Note**

  The linked events are raised as custom events and contribute to MAU and DP usage, similar to any other custom event.
</Callout>

### Create Linked Events in Bulk

You can select multiple user properties at a time and link a required event to it.

To create linked events in bulk:

1. Select the user properties you want to link, and click the <img src=https://files.readme.io/3c0b0709b9dfd06f29a9db45c838b5ba3a3d73dd6244fed4ada08d8a17c91e0a-image.png valign=“middle” height=“25”> icon.

The following image shows how to create a linked event for multiple properties in bulk:


<Image src="https://files.readme.io/de7ca90cb0f03e857c536027ee36f56870fa2a12bcb3bb587c2344d7d76c598c-2026-11-18_12-01-56_1.gif" align="center" caption="Linked Events for Multiple Properties" border={true} />

2. Enter the events you want to link for each user property and click **Create Events**.

### Discard Linked Event

You can discard a linked event from the user property.

To discard linked events:

1. Click the ![](https://files.readme.io/01a6671-Ellipsis.png) icon in the user property row.
2. Select _Discard Linked Event_ and click **Discard**.

The following image shows the Discard Linked Event option:


<Image src="https://files.readme.io/698184e03f76534dc085a9db6f7ab529de1871ba0edde431b893b4a69d3bcfe0-image.png" align="center" caption="Discard Linked Event" border={true} />

<Callout icon="📘" theme="info">
  ### Key Points to Remember

  The following are the key points to consider when creating linked events:

  - You can link only one event with a user property.
  - You can link events only on active properties.
  - You cannot create a linked event with the same name as a system event.
  - Discarding a linked event from the user property:
    - Delinks the event and the user property.
    - Stops receiving additional data associated with the user property.
    - Does not delete any data.
</Callout>

# Conversion Events

The conversion event helps track conversions.

To set a conversion event:

1. Navigate to _Settings_ > _Schema_ > _Events_.
2. Click the **Conversion&#x20;**&#x74;ab.

To track revenue, set the user conversion event and revenue property. This property must be a numeric value.

The following image shows the _Conversion_ tab:


<Image src="https://files.readme.io/87feecd8a9cd8a38e66a3a9e863ffbcb32da6e79f0f61261330f687e1a7ac254-image.png" align="center" caption="Conversion Tab" border={true} />

# Qualifying Events

To set a qualifying event:

1. Navigate to _Settings_ > _Schema_ > _Events_.
2. Click the **Qualifying&#x20;**&#x74;ab.

This event qualifies users as _active_ if they have performed it at least once within the defined time.

Currently, the [active %](https://docs.clevertap.com/docs/trends#section-active) tab uses the qualifying event on the _Trends_ page.

The following image shows the _Qualifying_ tab:


<Image src="https://files.readme.io/56d4674e994631c6118e30d762d6f4d69955aecada7e656d07c4e55ecae4b747-image.png" align="center" caption="Qualifying Event" border={true} />

## Alias Property

The _Alias property&#x20;_&#x74;ab groups event properties that carry the same information under a single alias name. For example, you can map a property that is named differently across events to one alias.

To create an alias, click **Add Alias Event Property**. You can search for an alias by name.

The following image shows the _Alias Property_ tab:


<Image src="https://files.readme.io/f96194a400d16b32a9b0457d630c9130259b9b1b5d7e06eb32010d0a762c39b4-2026-11-17_12-51-25_1.gif" align="center" caption="Alias Property Tab" border={true} />

## Composite Events

The _Composite&#x20;_&#x74;ab lists composite events. A composite event combines two or more events into a single event, so you target users who perform any one of them. For more information, refer to Composite Events.

To create a composite event, perform the following steps:

1. Click **Create Composite Event**.
2. In the _Event name_ field, enter a name for the composite event.
3. Under _Constituent events_, select the first event. Click **Filter** to add a condition.
4. To add another event, click **Add Event**. The events combine with an OR condition.
5. Click **Create**.

The following image shows the _Composite_ tab:


<Image src="https://files.readme.io/d48f6a088c094d0da226f6f1220dc40da3e110066b9aa449444cc6cbd0d01572-2026-11-17_12-55-50_1.gif" align="center" caption="Composite Tab" border={true} />

For more information, refer to [Composite Events](doc:composite-events).

# Download Schema Data from Dashboard

You can download event and user property data from the Schema page as a CSV file. The downloaded report includes event and property metadata, such as name, type, status, and creation date.

## Event Data

To download event data as a CSV:

1. Go to _Settings_ > _Schema_ > _Events_.
2. From the _System&#x20;_&#x6F;r _Custom&#x20;_&#x74;ab, click <img src=https://files.readme.io/46642fa5c1243a105bd03213054d994fd58d710c6530a116ac1ac01de095c6bd-image.png valign=“middle” height=“25”> icon.
3. Choose between _Events_ and _Events with properties_ to include property-level data in the dialog.
4. Click **Download**. Your download has started.

The following image shows the Download CSV option in the _System Events_ tab:


<Image src="https://files.readme.io/1dd8160b3d3180fa5152ab150ad4d0647c2e064cd079271cb43f7229e0f94bbf-2026-11-18_12-32-23_1.gif" align="center" caption="Download Event Data" border={true} />

## User Property Data

To download user property data as a CSV:

1. Go to _Settings_ > _Schema_ > _User Properties_.
2. Click <img src=https://files.readme.io/46642fa5c1243a105bd03213054d994fd58d710c6530a116ac1ac01de095c6bd-image.png valign=“middle” height=“25”> icon. Your download has started.

The following image shows the Download CSV option in the _System User Property_ tab:


<Image src="https://files.readme.io/285c13d724f50a9fe2909c50ce94241b5f64dae34674c4edf4dc71b746e74f9c-2026-11-18_12-39-16_1.gif" align="center" caption="Download User Property Data" border={true} />

## CSV Columns

The following table describes the columns included in the downloaded CSV. The last six columns, Campaign Count, Campaign IDs, Journey Count, Journey IDs, Segment Count, and Segment IDs, show how each schema element is used across Campaigns, Journeys, and Segments.

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Column
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Property Name / Event Name
      </td>

      <td>
        Name of the schema element.
      </td>
    </tr>

    <tr>
      <td>
        Type
      </td>

      <td>
        Indicates whether the element is _Defined_ or _Undefined_. A Defined element has been explicitly added and configured in the schema. An _Undefined_ element has been observed in ingested data but has not yet been formally defined.
      </td>
    </tr>

    <tr>
      <td>
        Status
      </td>

      <td>
        - **Active** -The event or property is currently receiving data.
        - **Inactive** - The event or property has been defined in the schema but has not yet received any data.
        - **Discarded** - All existing data for the event or user property definition has been removed, and any new incoming data with the same name is dropped rather than recorded. Campaigns, Journeys, and Segments that depend on this event or property stop working while it is discarded. The event can be restored, but only after a 24-hour cooldown period.
      </td>
    </tr>

    <tr>
      <td>
        Created On
      </td>

      <td>
        Date when this element was added to the schema.
      </td>
    </tr>

    <tr>
      <td>
        Data Points / Count
      </td>

      <td>
        Number of times this element was ingested during the selected period.
      </td>
    </tr>

    <tr>
      <td>
        Campaign Count
      </td>

      <td>
        Number of campaigns that use this element.
      </td>
    </tr>

    <tr>
      <td>
        Campaign IDs
      </td>

      <td>
        IDs of the campaigns that use this element, separated by semicolons.
      </td>
    </tr>

    <tr>
      <td>
        Journey Count
      </td>

      <td>
        Number of journeys that use this element.
      </td>
    </tr>

    <tr>
      <td>
        Journey IDs
      </td>

      <td>
        IDs of the journeys that use this element, separated by semicolons.
      </td>
    </tr>

    <tr>
      <td>
        Segment Count
      </td>

      <td>
        Number of segments that use this element.
      </td>
    </tr>

    <tr>
      <td>
        Segment IDs
      </td>

      <td>
        IDs of the segments that use this element, separated by semicolons.
      </td>
    </tr>
  </tbody>
</Table>

## Download with API

To download event data or user profile data, refer to the following APIs:

- Use the [Events Schema API](https://developer.clevertap.com/docs/get-schema#section-get-events-schema-api) to download event data.
- Use the [User Properties Schema API](https://developer.clevertap.com/docs/get-schema#section-get-user-properties-schema-api) to download user profile data.

# Considerations

There are some specific validations when creating events and properties. For more information, refer to [Platform Considerations](doc:platform-considerations).

# FAQs

The following are the frequently asked questions:

### Can we get all past behavior data for an event after discarding it?

No, we cannot get all past behavior data for an event after discarding it.

### Does a discarded event appear under the user profile in the user's activity?

No, a discarded event does not appear under the user profile in the user's activity.

### For how many days can I get the data of discarded events?

You will not get any event data after discarding an event. CleverTap recommends exporting that event before deleting it.

### If we disable the UTM Visited event in the Schema, can it still be ingested through third-party media, such as attribution tools like AppsFlyer or Customer Data Platforms (CDPs) such as Segment?

When the UTM Visited event is disabled in the schema, it is dropped at the processing layer, rendering it inaccessible for ingestion from any third-party medium.

<HTMLBlock>{`
<style>
  .rm-Guides .content-body, .rm-Guides #content-head .col-xs-9 {
      max-width: 100%;
      width: 1000px;
  }
  .markdown-body summary {
  font-size: 16px;
  font-weight: bold; 
  text-transform: camelcase;
}
  
details .rdmd-table {
   margin-bottom: 20px;
}
  details[open] summary { margin-bottom: 20px;
  }
</style>
`}</HTMLBlock>