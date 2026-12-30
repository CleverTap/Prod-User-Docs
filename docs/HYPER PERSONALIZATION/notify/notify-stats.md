---
title: Notify- Stats
excerpt: >-
  Learn how to track and analyze the performance of your Notify campaigns using
  request-level and channel-level metrics in the Stats tab.
deprecated: false
hidden: false
metadata:
  robots: index
---
# Overview

The _Stats_ tab provides a comprehensive view of your Notify campaign performance across the Email, SMS, WhatsApp, and Push channels, helping you track requests, message delivery, user engagement, and errors. This data is vital for understanding message flow health, diagnosing issues, and optimizing delivery outcomes.

The _Stats_ tab is organized into two parts:

- [Request Performance](#request-performance)
- [Channel Performance](#channel-performance)

When a campaign has more than one channel, select a channel from the tabs at the top of the page to view its stats. Use the date range selector to choose the time period for all stats on the page.

The following image shows the _Request performance_:

<Image src="https://files.readme.io/8aa0a3eb633ac9f9c8216bd49bae2e7dc2ba001a9368aeda117b56653c215acd-2026-12-28_15-39-12_1.gif" align="center" caption="Channel-wise Stats- Request Performance" border={true} />


The following image shows the _Channel performance:_

<Image src="https://files.readme.io/51212bb6a240eee842dbfe2cfb7ac878c643492791b565ec70b14a7785f0afda-2026-12-28_18-48-45_1.gif" align="center" caption="Channel-wise Stats- Channel Performance" border={true} />


<br />

## How Requests Are Counted

CleverTap counts each API request once per active channel in the campaign. When a campaign has more than one channel, the same request appears in the stats of each channel tab. For example, if a campaign has Email and SMS channels, a single request appears under Requests Received on both the Email and SMS tabs.

The Notify listing page counts each request once, regardless of how many channels the campaign has. The totals on the listing page therefore do not equal the sum of the channel tabs.

The following table shows how an API request is counted for a campaign with Email, SMS, WhatsApp, and Push channels:

| Where you view the count | Requests Received |
| ------------------------ | ----------------- |
| Email tab                | 1                 |
| SMS tab                  | 1                 |
| WhatsApp tab             | 1                 |
| Push tab                 | 1                 |
| Notify listing page      | 4                 |

CleverTap does not count a paused channel for new requests. The channel keeps its historical counts. If you edit a running campaign, stats from all its published versions are combined.

## Request Performance

The _Request performance_ section provides a high-level summary of the API requests for the selected channel over the selected time period. These metrics help you track the flow of incoming requests and understand how many were successfully processed and how many failed.

The following table describes the available request-level metrics:

| Metric              | Description                                                                                         |
| ------------------- | --------------------------------------------------------------------------------------------------- |
| Requests Received   | Number of API requests received by CleverTap to trigger the Notify message.                         |
| Total Requests Sent | Number of requests successfully processed and sent to the service provider of the selected channel. |
| Requests Failed     | Number of requests that failed during processing or delivery to the provider.                       |

Below the metric cards, you can toggle between the following views:

- **Trend**: A line chart plotting all three metrics over time. Click the hide icon to show or hide individual metrics.
- **Request Errors**: Lists failed API requests grouped by error type, along with the count for each. Use this view to identify the root cause of failures.

Use the date range selector to filter stats within a specific time window, and download the data for audits or internal analysis.

The following image shows the Request Performance section:


<Image src="https://files.readme.io/edf88bfc607ae835c58430f6edddd0b0e6b5ebd13cd3ad69ebb98238296b711b-2026-11-17_20-32-16_1.gif" align="center" caption="Request Performance" border={true} />

## Channel Performance

The _Channel performance_ section provides a detailed breakdown of delivery and engagement for the selected channel, helping you understand how recipients interact with your transactional messages after delivery.

The following table describes the available channel-level metrics for Email, SMS, and WhatsApp:

| Metric          | Description                                                                                |
| --------------- | ------------------------------------------------------------------------------------------ |
| Total Sent      | Number of messages sent to the delivery provider.                                          |
| Total Delivered | Number of messages delivered to the recipient.                                             |
| Total Viewed    | Number of times recipients opened the email, viewed the SMS, or read the WhatsApp message. |
| Total Clicked   | Number of times recipients clicked a link within the message.                              |

&#x20;The following table describes the available channel-level metrics for Push:

| Metric        | Description                                                                                                                                                                                                      |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Total Sent    | Number of requests that FCM or APNs accepted for at least one device.                                                                                                                                            |
| Total Viewed  | Number of push impressions. This metric requires CleverTap SDK 3.5.1 or later and Push Impressions enabled under _Settings_ > _Channels_ > _Mobile Push_. If Push Impressions is disabled, Total Viewed shows 0. |
| Total Clicked | Number of notification clicks, including taps on action buttons.                                                                                                                                                 |

<Callout icon="📘" theme="info">
  ### Requests and Devices in Push Stats

  Total Sent counts requests, not devices. For example, a request that CleverTap sends to three devices counts as 1 in Total Sent. Total Viewed and Total Clicked count each device separately. If the notification displays on all three devices, Total Viewed increases by 3. If the user taps the notification on two of those devices, Total Clicked increases by 2. Device-level details are available in the logs.
</Callout>

The following notes apply to specific channels:

- **Email**: Total Viewed counts email opens.
- **SMS**: Total Viewed is populated only when your SMS provider supports read receipts.
- **WhatsApp**: Total Viewed counts messages that recipients read.
- **Push**: Total Viewed counts push impressions. This metric requires CleverTap SDK 3.5.1 or later and [Push Impressions enabled](doc:setup-push-notification#raising-push-impression-event) under _Settings_ > _Channels_ > _Mobile Push_. If Push Impressions is disabled, Total Viewed shows 0.

### Trend

Use the _Trend_ view to analyze how performance changes over time, including spikes in message volume and engagement rates. Use the Sent, Delivered, Viewed, and Clicked tabs above the chart to switch between metrics. Click on each metric to show or hide it.


<Image src="https://files.readme.io/195d6db0524d1b3f53f7cd6fdad9a2265e323dd1fd005815b32f02f629fcd632-2026-11-17_20-35-10_1.gif" align="center" caption="Channel Performance" border={true} />

For Email campaigns that use _By User Property_, the Trend view also includes a per-variant breakdown table below the chart. For Email campaigns that use _By User Property_, the chart plots each variant. Use the _Sent_, _Delivered_, _Viewed_, and _Clicked&#x20;_&#x74;abs above the chart to change the metric. It always lists the Sent, Delivered, Viewed, Clicked, and Errors counts for every variant, including the default. You can export the full table using **Export As CSV**.

The following image shows the Stats for an email campaign by User Property:


<Image src="https://files.readme.io/eda0fa08b01918d6b84077272dfc0424525491e03beb1c85079e727ff20d786f-image.png" align="center" caption="Stats for User Property" border={true} />

### Delivery Errors

The _Delivery Errors_ tab provides visibility into issues that occur during CleverTap's delivery of messages through the selected channel. Use this tab to identify and investigate failed deliveries. You can view the total number of errors, a breakdown by error type, and the count for each type.

The error types depend on the channel. Each channel tab lists only the errors that apply to that channel, and errors that do not match a known category appear as unclassified errors.

The _Delivery Errors_ tab groups failures by the error returned by the push service (FCM for Android or APNs for iOS) or CleverTap. Common errors include invalid or unregistered device tokens, authentication or certificate failures, payloads larger than 4 KB, and messages that exceed their time-to-live. If a user has multiple devices and at least one device accepts the push notification, CleverTap does not record an error. A request with no eligible device appears in the _Request Errors_ tab as _No device_.

### CC and BCC Stats

For Email campaigns with CC or BCC configured, the _Stats_ tab shows additional metrics for messages sent to CC and BCC recipients.

The following table describes the available CC and BCC metrics:

| Metric     | Description                              |
| ---------- | ---------------------------------------- |
| CC Sent    | Number of emails sent to CC recipients.  |
| BCC Sent   | Number of emails sent to BCC recipients. |
| CC Errors  | Number of errors recorded for CC sends   |
| BCC Errors | Number of errors recorded for BCC sends. |

The following image shows the CC/BCC Stats:


<Image src="https://files.readme.io/ad7eb31625c48a53b669eb795b5138f4b1a18b487b06436fe084c7e0ddfeb783-image.png" align="center" caption="CC/BCC Stats" border={true} />