---
title: Conversions
excerpt: >-
  Learn how to configure, analyze, and interpret conversions for your campaigns
  from the CleverTap dashboard.
deprecated: false
hidden: false
metadata:
  robots: index
---

# Overview

Conversions Board connects your campaign to real business outcomes, such as conversions, revenue, and custom KPIs from a single dashboard.

With Conversions Board, you can:

- Track up to five conversion events (purchases, subscriptions, bookings, and so on)
- Build custom KPIs for business-specific analysis, including revenue metrics for e-commerce, watch time for media and OTT, and policy value for BFSI
- Measure revenue impact alongside engagement metrics
- Filter and compare campaigns by channel, status, label, and more
- Export performance data for reporting
- Choose how the credit for a conversion is divided among campaigns and journeys, using the Last Touch, First Touch, or Multi Touch attribution models

<Callout icon="📘" theme="info">
  #### Public Beta

  Conversions Board is available in Public Beta. To get access, contact your Customer Success Manager or the [CleverTap Support.](https://help.clevertap.com/hc/en-us/requests/new)&#x20;
</Callout>

# Attribution Model

Before a user converts, they may have interacted with multiple campaigns or journeys. The attribution model decides which of these engagements get credit for the conversion and how much credit each one gets. Credit is the share of a conversion given to an engagement. An engagement is a campaign or journey message that the user clicked or viewed, depending on the [attribution criteria](doc:conversions-board#attribution-criteria) you select. Only engagements that occur within the lookback window for the conversion event count.

Conversions Board offers the following attribution models:

* **Last Touch** (default)
* **First Touch**
* **Multi Touch**, with three ways to share the credit: **Linear**, **Time Decay**, and **Custom**

The model you select in the **Attribution** filters applies to the whole board. It means the metric tiles and every row in the Engagement Performance Table use the same model.

<Callout icon="📘" theme="info">
  #### Data Recency

  Conversions Board data is refreshed periodically and may take up to 6 hours to reflect recent campaign activity, conversions, or custom metric updates. Custom metrics may take longer to appear in the [Engagement Performance Table](doc:conversions-board#engagement-performance-table). This is because CleverTap must first process both the click or view and the conversion event before it can calculate them.
</Callout>

## Attribution Criteria

Attribution criteria define the type of user interaction that qualifies as an engagement. It controls how conversions are attributed to campaigns and journeys.

Conversions Board supports two attribution criteria:

- **Click Through**:**&#x20;**&#x47;ives credit to an engagement when a user clicks a notification and then converts within the lookback window. Attribution for _Click Through_ is based on the _Notification Clicked_ event.
- **View Through:&#x20;**&#x47;ives credit to an engagement when a user only views a notification, without clicking, and then converts within the lookback window. Attribution for _View Through_ is based on the _Notification Viewed_ event or a Push Impression.

<Callout icon="📘" theme="info">
  #### Lookback Window and Attribution Priority

  The lookback window defines the time after a click or view during which a subsequent conversion is attributed to that engagement. When a user views and also clicks a notification before converting, click-through takes precedence over view-through.&#x20;
</Callout>

## Attribution Models

This section uses one example for every model. Susan clicks an email on Day 1, a push notification on Day 8, and an SMS on Day 15. She places one order immediately after clicking the SMS. All three clicks are within the lookback window.

The following table shows how much of the conversion each engagement gets under each model. Time Decay uses a 7-day half-life. Custom uses First 50%, Middle 20%, and Last 30%.

| Model | Email (Day 1) | Push (Day 8) | SMS (Day 15) |
| --- | --- | --- | --- |
| Last Touch | 0% | 0% | 100% |
| First Touch | 100% | 0% | 0% |
| Multi Touch: Linear | 33.3% | 33.3% | 33.3% |
| Multi Touch: Time Decay | 14% | 29% | 57% |
| Multi Touch: Custom | 50% | 20% | 30% |

### Last Touch

Gives all the credit to the most recent engagement before the conversion. Use it to check what closed the deal. Last Touch is based on how recent the engagement is, not on how relevant the campaign is to the conversion.

In the example, the SMS gets 100% of the credit.

### First Touch

Gives all the credit to the first engagement before the conversion. Use it to check what started the user's journey toward the conversion.

In the example, the email gets 100% of the credit.

### Multi Touch

Shares the credit across all engagements before the conversion. When you select Multi Touch, you also choose how to share the credit: Linear, Time Decay, or Custom. Linear is the default.

#### Linear

Gives every engagement an equal share of the credit.

In the example, the email, push, and SMS each get one-third. That is 0.33 of the conversion for each engagement.

If there are more than 10 qualifying engagements, each included engagement still gets a share calculated using the total number of qualifying engagements. Since only 10 are included, some credit remains unassigned.

#### Time Decay

Gives more credit to engagements closer to conversion. An engagement's credit halves for every 7 days between the engagement and the conversion. CleverTap then scales the credits so that they add up to 100%.

In the example, the email was clicked 14 days before the conversion and gets 14%. The push was clicked 7 days before the conversion and gets 29%. The SMS was clicked on the same day and received 57%.

#### Custom

Lets you set your own split for the first, middle, and last engagements. The three percentages must add up to 100%. If there are several middle engagements, they share the percentage equally.

If there are more than 10 qualifying engagements, the Middle percentage is divided using the total number of middle engagements, including those omitted by the 10-engagement limit. Some of the Middle credit therefore remains unassigned.

In the example, set _First_ to 50%, _Middle_ to 20%, and _Last_ to 30%. The email gets 50%, the push gets 20%, and the SMS gets 30%.

The split works as follows when a user has fewer than three engagements:

* **Two engagements:** The _Middle_ percentage is split equally between them. In the example, suppose Susan receives only the email and the SMS. The email, being the _First,_ gets 60%, which is 50% plus half of 20%. The SMS gets 40%, which is 30% plus half of 20%.
* **One engagement:** 100%.

### Decide Which Model to Use

Use the following rules to choose a model:

* If you want to know which campaign or journey closed the sale, use Last Touch.
* If you want to identify the first campaign or journey a user engaged with within the lookback window, use First Touch.
* If every engagement matters equally, use Multi Touch with Linear.
* If recent engagements matter more than older ones, use Multi Touch with Time Decay. Credit then follows how close each engagement was to the conversion.
* If your business has its own rule for the value of the first and last engagements, use Multi Touch with Custom.

## Select an Attribution Model

<Callout icon="📘" theme="info">
  #### First Touch and Multi Touch Availability

  First Touch and Multi Touch stay inactive until multi-touch data is ready for every conversion event you selected. Hover over an inactive option to see this message: _Available once multi-touch data is ready for every selected conversion event._ If you later select an event that is not ready, the model switches back to Last Touch.
</Callout>

<Image src="https://files.readme.io/bea3760dccf93497019b0e909afa793129e2034f623ea473d30a7b5be8afad33-Screenshot_2026-12-11_at_15.33.40.png" alt="Attribution filters with the Model options greyed out and the message that multi-touch data must be ready for every selected conversion event" align="center" caption="Conversion Section" border={true} />

### Choose Conversion Events

To choose the conversion events, follow these two steps:

1. In the **Event & Time** filters, click the **Conversion Events** list.
2. Click at least one conversion event. You can select up to five events.

### Choose a Model

To choose a model, follow these six steps:

1. In the **Attribution** filters, under **Type**, select **Click Through** or **View Through**.
2. Under **Model**, select **Last Touch**, **First Touch**, or **Multi Touch**.

<Image src="https://files.readme.io/4d5376d54cb81ec40314ad87c8615a026e214ec5710a0372968f2f563540edaf-Screenshot_2026-12-11_at_15.35.08.png" align="center" alt="Attribution filters with Click Through and Last Touch selected" caption="Attribution Filters" border={true} />

3. If you selected **Multi Touch**, select **Linear**, **Time Decay**, or **Custom**.
4. If you clicked **Custom**, enter the **First**, **Middle**, and **Last** percentages. The three must add up to 100%.
5. Click **Apply**. If **Apply** is inactive, ensure you have selected a conversion event and, if using Custom, that the First, Middle, and Last percentages add up to 100%.
6. Check that the metric tiles and the Engagement Performance Table now show the model you chose.

## Understand Multi Touch Results

Keep the following points in mind when you read results that use Multi Touch:

* **Conversions can be fractions.** With Multi Touch, a campaign's conversions can be a fraction, such as 0.33. A value tied to the conversion event, such as revenue, is split in the same proportion. For example, if a campaign gets 0.33 of a conversion, it also gets one-third of that conversion's revenue.
* **Some credit can remain unassigned.** With Linear and Custom, conversions with more than 10 qualifying engagements can have less than 100% of their credit assigned. Revenue is split using the same weights, so some revenue can also remain unassigned. Time Decay distributes 100% of the credit across the included engagements. Filters can hide some attributed credit from the displayed results.
* **Unique Conversions counts users, not credit.** In the metric tiles, each user is counted once. In the table, the same user can count once in each campaign that receives credit for their conversion. Adding campaign-level Unique Conversions can therefore count the same user more than once.
* **Each click or view is an engagement.** If a user clicks the same campaign twice inside the lookback window, both clicks count as separate engagements.
* **Up to 10 engagements count per conversion.** If a user has more than 10 engagements inside the lookback window, Conversions Board uses the first one and the 9 most recent ones. The engagements between the first one and the 9 most recent ones get no credit. Credit for the included engagements is calculated according to the selected model, as explained above.
* **Journey nodes are separate engagements.** In journeys, each node counts as its own engagement. The journey row shows the total credit of its nodes.
* **Bookmarks and exports keep your model.** When you bookmark a view, CleverTap saves the attribution type and model with it. Exports use the model you have selected.

# Prerequisites

Before using Conversions Board, you must configure at least one global conversion event, such as _Charged_, in the [Schema](doc:schema). You can configure up to five conversion events to track different business goals simultaneously. These conversion events apply across all campaigns and journeys and serve as the basis for attribution and conversion calculations.  Each event supports its own filters to narrow qualifying conversions, and its own lookback window to define how long after a click or view a conversion counts.

# Configure Conversions Events

Before analyzing the Conversions Board, you must define what constitutes a conversion for your business. A conversion event represents a meaningful user action, such as a purchase, subscription, booking, or app upgrade. You can configure up to five conversion events.

To add a conversion event from the CleverTap dashboard:

1. Go to the Conversions Board in the CleverTap dashboard, then click **Add conversion event**.
2. Select the required event that represents a meaningful user action, such as _Charged_ for purchases or _Subscription Started&#x20;_&#x66;or subscriptions. You can optionally add a display nickname to identify the event clearly in the Conversions Board dashboard.
3. (Optional) Apply filters to narrow qualifying conversions. For example, filter a _Purchase_ event by product category or transaction value.
4. Enter the _Lookback window_ to define the time period during which a user action is attributed to a campaign.
5. Click **Save**.

<Image src="https://files.readme.io/d81cd93bee33f5859d1aceae319fa6b1c10ae2f51a985a7320e5449d27df7bb2-2026-02-16_10-57-16_1.gif" align="center" alt="Adding a conversion event on the Conversions Board: click Add Conversion Event, choose an event, and click Save" caption="Add Conversion Event" border={true} />


<Callout icon="📘" theme="info">
  #### Changing a Conversion Event

  Changes such as updating filters, renaming, or modifying the lookback window for a conversion event may take time to reflect on the dashboard. If you delete a conversion event, associated metrics will no longer be visible in Conversions Board.
</Callout>

## Apply Filters

Filters help you narrow down the Conversions analysis to specific campaigns by name, channel, time period, owner, and more. When you apply filters on the Conversions Board, both the [Metric tiles](doc:conversions-board#metric-tiles) and the [Engagement performance table](doc:conversions-board#engagement-performance-table) update dynamically to reflect only the data that matches your selected criteria.

Use filters to focus on relevant business questions, such as:

- Which campaigns drove the most revenue this quarter?
- How did email campaigns perform compared to push notifications?
- Which campaigns generated the highest conversion rate?
- How are running campaigns performing compared to completed ones?


<Image src="https://files.readme.io/06c4779ff5415536bebff0a9b79d7e2857d349d03eac63fe69e5a42987bba3d1-image.png" align="center" alt="Filters panel on the Conversions Board showing the Event and Time, Attribution, and Engagement filters with the Reset, Cancel, and Apply buttons" caption="Apply Filters for Conversions Data" border={true} />


The filter fields are organized into the following groups:

### **Event & Time**

| Field Name        | Description                                                                                                                                                                                                                                                                                  |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Conversion Events | Select the conversion events to analyze. Conversions, unique conversions, and conversion rate updates based on the selected event. For example, compare Total Purchases vs Subscription Started.                                                                                             |
| Time Period       | Set the date range for analysis. Metrics are filtered by the conversion timestamp, that is, the date and time the conversion event occurred, rather than when the campaign was sent or clicked. This ensures the time period reflects actual conversion activity within the selected window. |

### **Attribution**

| Field Name | Description                                                                    |
| ---------- | ------------------------------------------------------------------------------ |
| Type       | Select the attribution criteria, such as Click Through or View Through.        |
| Model      | Select the attribution model: Last Touch, First Touch, or Multi Touch. For Multi Touch, you also choose Linear, Time Decay, or Custom. For Custom, enter the First, Middle, and Last percentages, which must add up to 100%. For more information, refer to [Attribution Models](doc:conversions-board#attribution-models). |

### **Engagement**

| Field Name | Description                                                                                                          |
| ---------- | -------------------------------------------------------------------------------------------------------------------- |
| Type       | Toggle between All, Campaigns, or Journeys to scope the analysis to the relevant engagement type.                    |
| Name or ID | Filter by engagement name or ID. Enter an exact name or ID, or use a keyword to find matching campaigns or journeys. |

### **Additional Filters**

| Field Name    | Description                                                                                                                               |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Labels        | Filter engagements by assigned labels. Group and analyze by themes, for example, Promotional or Onboarding.                               |
| Channels      | Filter by delivery channel, for example, Email, Push, In-App, or SMS. Compare Conversions performance across channels.                    |
| Created By    | Filter by creator. Analyze performance by user or team ownership.                                                                         |
| Status        | Filter by status such as Awaiting Next Run, Running, Paused, Completed, or Stopped. Compare active and historical engagement performance. |
| Delivery Type | Filter by delivery type, such as On Publish, Recurring, or Specific dates. Compare always-on and time-bound engagements.                  |

After selecting your required filters, click **Apply** to update the dashboard. To reset all filters to their defaults, click **Reset**.

## Bookmark Conversions Board

Saved Views (also called Bookmarks) let you save a configured filter state so you can return to the same analysis without re-applying filters each time.

### Bookmark a View

To save the current filter configuration as a view:

1. Apply the filters you want to save.
2. Click **Bookmark**.
3. Enter a name for the view. For example, enter `Email Campaigns in Last 30 Days for Total Purchases` to identify the channel, time period, and conversion event at a glance.
4. Click **Save**.


<Image src="https://files.readme.io/b979a85f27d8601201a2567355ceaf57eb6547508b763d491293edfd291429f2-2026-08-26_12-26-33_1.gif" align="center" alt="Saving a filtered Conversions Board view as a bookmark" caption="Bookmark a Conversions View" border={true} />


Saved views are public by default, meaning all users with access to Conversions Board in your account can view and use them.

<Callout icon="📘" theme="info">
  #### Delete a Bookmark

  Deleting a saved bookmark removes it for all users. This action cannot be undone. You can rename, duplicate, or delete any bookmark from the options next to the view name.
</Callout>

# Understand the Conversions Board

After conversion events are configured, the Conversions Board displays campaign performance in two primary sections:

- [Metric Tiles](doc:conversions-board#metric-tiles)
- [Engagement Performance Table](doc:conversions-board#engagement-performance-table)

## Metric Tiles

The _Metrics_ section provides a summary view of the Key Performance Indicators (KPIs) based on selected conversion events and filters. Use metric tiles to quickly assess overall campaign effectiveness before diving into detailed analysis. This information updates dynamically based on applied filters, selected conversion events, and selected time range.

For example, in the following dashboard, the conversion rate appears healthy, but Total Conversions (35.2K) and Unique Conversions (31.5K) are very close, suggesting that most users converted only once. This could indicate an opportunity to drive repeat conversions.


<Image src="https://files.readme.io/448d38d6430f775a5beee37067af98ebafcbda373af9fbdb1b6400d32ba055b8-image.png" align="center" alt="Metric tiles for Total Sent, Total Delivered, Total Clicked, Total Viewed, CTR, Total Conversions, Unique Conversions, Conversion Rate, Revenue, and Average Order Value" caption="View Conversion Metric Tiles" border={true} />


The _Metrics_ section includes the following default metrics:

| Tile Name               | Description                                                                                         |
| ----------------------- | --------------------------------------------------------------------------------------------------- |
| Total Sent              | Messages sent across selected campaigns.                                                            |
| Total Delivered         | Messages successfully delivered to users. It also includes push impressions for Push Notifications. |
| Total Clicked           | Clicks on campaign messages.                                                                        |
| Total Viewed            | Message views (for supported channels like In-App and Push).                                        |
| CTR                     | Percentage of delivered messages that received at least one click.                                  |
| Total Conversions       | Conversion events attributed to selected campaigns within the lookback window.                      |
| Unique Conversions      | Unique users who completed the conversion event.                                                    |
| Conversion Rate Percent | Percentage of delivered (or eligible) messages that led to at least one conversion.                 |

## Engagement Performance Table

The engagement table displays campaign-level performance metrics. This table allows you to identify top-performing and underperforming campaigns at a glance. For example, the top campaigns by conversion count are email campaigns, while push notifications show a higher CTR but a lower conversion rate, which is useful for deciding where to invest future budget.


<Image src="https://files.readme.io/aceedc4a3372b7e8445397694e07fe296fc34005585ec3b836b0a2ca6d31d671-image.png" align="center" alt="Engagements table with the Name, Status, Created By, Campaign Label, Journey Id, Sent, and Delivered columns" caption="Engagement Performance Table" border={true} />


The following table describes each column in the _Engagement Performance Table_:

| Field Name                  | Description                                                                                            |
| --------------------------- | ------------------------------------------------------------------------------------------------------ |
| Name                        | The campaign name. (for example, Welcome Email with Offer)                                             |
| Status                      | The current campaign status (for example, Running or Completed).                                       |
| Channel                     | The delivery channel of the campaign (for example, Email, Push, In-App, or SMS).                       |
| Created by                  | The user who created the campaign.                                                                     |
| Campaign Label              | The campaign label for grouping or categorization.                                                     |
| Journey Id                  | The associated journey ID, if available.                                                               |
| Sent                        | Messages sent for the campaign.                                                                        |
| Delivered                   | Messages successfully delivered for the campaign.                                                      |
| Viewed                      | Total message views for the campaign.                                                                  |
| Clicked                     | Total clicks for the campaign.                                                                         |
| CTR                         | The percentage of delivered messages that received clicks.                                             |
| Conversions                 | Conversion events attributed to the campaign.                                                          |
| Unique Conversions          | Unique users who completed the conversion event.                                                       |
| Conversion Rate             | The percentage of delivered (or eligible) messages that led to a conversion.                           |
| Custom KPIs (if configured) | Custom metrics defined to track business-specific goals (for example, revenue or average order value). |

<Callout icon="📘" theme="info">
  #### Note

  In the [Engagement Performance Table](doc:conversions-board#engagement-performance-table):

  - You can click on any campaign in the table row to open its campaign stats page. This gives you quick access to detailed performance data without leaving the Conversions Board.
  - By default, the table is sorted by Conversion Count in descending order, so the highest-converting engagements appear at the top.
  - The engagement performance table also includes archived campaigns so that your historical Conversion data remains accessible even after campaigns are archived.
</Callout>

### Journey-Level View and Node-Wise Data

When you filter by **Journeys** under Engagement Type, the Engagements table updates to show journey-level performance. Each row represents a journey, identified by its name and Journey ID.

To view journey performance broken down by individual nodes, enable the **Show Individual Nodes** toggle. When enabled, each journey expands to show a separate row for every node, so you can compare conversion performance at each step of the journey.


<Image src="https://files.readme.io/c36269469cd996b493676c9d4e2a0644140e9b063e57d4495616ce8f03279746-2026-08-26_11-44-30_1.gif" align="center" alt="Selecting Journeys in the Engagement filter and turning on Show Individual Nodes to see a row for each journey node" caption="View Journey Node-Wise Data" border={true} />


# Custom Metrics

Custom Metrics let you create derived metrics from the engagement and conversion data available in the Conversions Board. These metrics help you track business-specific performance indicators that are not available as default tiles or table columns.

Once created, custom metrics appear as additional columns in the Engagement Performance Table and can be used alongside standard metrics. For example, a Revenue metric calculated using `PROPSUM(Purchase.amount)` adds up the `amount` of every Purchase event for a campaign. If a campaign's purchases were $20, $50, and $100, its Revenue column shows $170.

## Create Custom Metrics

To create a custom metric:

1. Click **Add Metric** in the top-right corner of the Conversions Board.
2. Enter a clear and descriptive name for the KPI. For example, name the KPI "Revenue" if you are measuring total purchase value.
3. In the formula builder, select a metric from the list. For example, select `PROPSUM` from the function list and select the amount property of your _Charged_ event. This creates a metric that adds up the amount of every _Charged_ event for each campaign. Write function names in uppercase.
4. Click **Save**.

   <Image src="https://files.readme.io/aaa2df95680f3f79414d8f93cda3c9d3370431a2766a166991b15b128b9dfd73-2026-08-26_11-49-38_1.gif" align="center" alt="Creating a custom metric: click Add Metric, enter a name, build the formula, and click Save" caption="Create a Custom Metric" border={true} />


<Callout icon="📘" theme="info">
  #### Public Beta Scope for Custom Metric Formulas

  During public beta, custom metric formulas are built within a single conversion event. Cross-event metrics, such as revenue per delivered message, are planned for a future release.
</Callout>

## Understand Custom Metrics

Custom Metrics are built using formulas based on your configured conversion events and their properties. Using the formula builder, you can apply [event-level](doc:conversions-board#event-level-functions) and [property-level](doc:conversions-board#property-level-functions) functions to conversion event data to compute totals, ratios, averages, or derived values. Custom KPIs are calculated dynamically and update automatically when the filters, the selected conversion event, or the time range change.

The following examples illustrate how Custom Metrics can be built from conversion event data to measure business-specific outcomes. ARPU and Profit combine two functions in one formula:

| KPI Name                        | Formula                                           | What does it help you measure?                                                                                                                                                                                                   | Example                                                                                                                                                  |
| ------------------------------- | ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Revenue                         | PROPSUM(Purchase.amount)                          | The total revenue generated from all Purchase conversion events in the selected period. It sums up the value of the `amount` property across every Purchase event occurrence.                                                    | If 500 users made purchases of $20, $50, and $100, Revenue returns the total purchase amount. For example, $35,000 for the selected time period.         |
| Average Order Value (AOV)       | PROPAVG(Purchase.amount)                          | The average transaction value per Purchase event. It divides the total value of the `amount` property by the number of Purchase event occurrences, helping you understand what a typical order is worth.                         | If the total revenue from 500 purchases is $35,000, AOV returns $70, meaning customers spend $70 on average per order.                                   |
| Average Revenue Per User (ARPU) | PROPSUM(Purchase.amount) / UNIQUES(Purchase)      | The average revenue generated per unique user who completed a Purchase event. Unlike AOV, which is per transaction, ARPU accounts for users who may have purchased multiple times, giving you a per-user revenue view.           | If 300 unique users generated $35,000 in total revenue, ARPU returns approximately $116.67, meaning each converting user contributed $116.67 on average. |
| Profit                          | PROPSUM(Purchase.amount) - PROPSUM(Purchase.cost) | The net profit from all Purchase events in the selected period, calculated by subtracting the total cost from the total revenue. This helps you evaluate whether your campaigns are driving financially sustainable conversions. | If total revenue (PROPSUM of `amount`) is $35,000 and the total cost (PROPSUM of `cost`) is $22,000, Profit returns $13,000.                             |
| Watch Time                      | PROPSUM(VideoPlay.duration)                       | The total content consumption time across all Video Play conversion events in the selected period. Useful for media and OTT platforms measuring engagement depth alongside conversion rate.                                      | If users collectively streamed 50,000 minutes of content, Watch Time returns 50,000.                                                                     |
| Policy Premium                  | PROPSUM(PolicyIssued.premium)                     | The total premium value generated from all _Policy Issued&#x20;_&#x63;onversion events. Useful for BFSI and insurance platforms measuring the revenue impact of engagement campaigns.                                            | If 200 users issued policies with an average premium of $12,000, Policy Premium returns $24,00,000 for the selected period.                              |

<Callout icon="⚠️" theme="warn">
  ### **Custom Metric Aggregation at the Journey Level**

  Custom metrics are calculated at the journey-node level during public beta. Aggregated custom metric values at the overall journey level are not yet available and will be added in a future release. If you view Conversions Board with the journey toggle enabled, custom metric columns display node-level data only.
</Callout>

### Formula Functions

When creating a Custom Metric, you can use predefined event-level and property-level functions to build meaningful business metrics. These functions must always be written in uppercase.

#### Event-Level Functions

These functions operate on the selected event and measure the event's frequency or user participation:

- **TOTALS**: Counts every occurrence of the selected event during the chosen time period. For example, if an event such as `Video Played` occurred 12,000 times, TOTALS returns 12,000 even if the same user triggered the event multiple times.
- **UNIQUES**: Counts the number of distinct users who performed the selected event. For example, if 2,000 unique users triggered the event, UNIQUES returns 2,000, and each user is counted only once, regardless of how many times they triggered the event.
- **AVERAGE**: Shows the average number of times each unique user performed the selected event. For example, if 3,000 users triggered the event 15,000 times in total, AVERAGE returns 5 events per user. This can also be derived using TOTALS / UNIQUES.

#### Property-Level Functions

Property-level functions operate on numeric event properties such as revenue amount, duration, quantity, or price. These functions are available only when a numeric event property is selected.

- **PROPSUM**: Adds up the total value of the selected numeric event property across all event occurrences. For example, if you select the `amount` property for a purchase event, PROPSUM returns the total revenue generated in the selected period.
- **PROPAVG**: Calculates the average value of the selected numeric event property per event occurrence. For example, if you select the `duration` property for a video event, PROPAVG returns the average watch time per video play. This can also be derived using PROPSUM / TOTALS.

### Formula Guidelines

When creating a custom metric, keep the following in mind:

- You can combine available metrics using operators such as +, -, \*, /, and parentheses ().
- The formula must be mathematically valid.
- KPI names should clearly describe the metric being calculated.
- Custom Metrics are calculated per campaign row in the table.

# Operations

You can edit or delete any existing metric directly from the Conversions Board.

## Export

Conversions Board lets you export both the Metrics summary and the Engagements table as CSV files for offline reporting and analysis. Each section has its own export option.

### Export Metrics Tiles Data

To export the Metrics tile data:

1. Click the export icon in the top-right corner of the **Metrics** section.
2. Enter a file name. For example, _Conversions Report - Last 30 Days_.
3. Under _Columns to export,_ select the specific metrics you want to export.
4. Review the selected columns, and click **Apply**.
5. Click **Download**.
6. Click **Save&#x20;**&#x74;o confirm the download. The export CSV file downloads directly to your device.

<Image src="https://files.readme.io/97853d4e35c64ba162942dd39f55e0cf211f2c75490d66cc3426476cbe57c505-2026-08-26_11-55-19_1.gif" align="center" alt="Exporting the Metrics tile data: click the export icon, enter a file name, choose the columns, and click Download" caption="Export Engagement Metric Data" border={true} />


### Export Engagement Performance Data

To export the Engagements table data:

1. Click the export icon from the **Engagements** section.
2. Click **Export&#x20;**&#x74;o confirm. The exported CSV is sent to your registered email address.

<Image src="https://files.readme.io/fabb772b9a5d94ed81a91922c8d700a85221686f937578deffeeb7d8d0fa4443-2026-08-26_11-59-16_1.gif" align="center" alt="Exporting the Engagements table: click the export icon and then click Export" caption="Export Engagement Table Data" border={true} />

<Callout icon="📘" theme="info">
  #### **Note**

  Both exports reflect the current filter state and selected conversion event. Only data visible under your active filters is included in the export.
</Callout>

### Edit

To edit a custom metric:

1. Click the ![Ellipsis icon](https://files.readme.io/6b504ffa8b8740dfb7348087b0c7871d61c1fd30c7bdc67f9cffdd978e4d01ec-Ellipsis_icon_Boards.png) icon next to the metric name you want to edit.
2. Update the _Name_, _Description_, or _Formula_ as needed.
3. Click **Save**.

<Image src="https://files.readme.io/3f9a279704e9d47def9f525fa7205ed326d27acf374facf018afb195ee0b2ea0-2026-05-05_17-12-32_1.gif" align="center" alt="Editing a custom metric: click the ellipsis icon next to the metric, update the details, and click Save" caption="Edit a Custom Metric" border={true} />


### Delete

To delete a custom metric:

1. Click the ![Ellipsis icon](https://files.readme.io/6b504ffa8b8740dfb7348087b0c7871d61c1fd30c7bdc67f9cffdd978e4d01ec-Ellipsis_icon_Boards.png) icon next to the metric name you want to delete.
2. Click **Delete**.

<Image src="https://files.readme.io/2794052449b14e9e8076eee75209227f19bd3860338c38d23dd05dabea3a6db9-2026-05-05_17-14-51_1.gif" align="center" alt="Deleting a custom metric: click the ellipsis icon next to the metric and click Delete" caption="Delete a Custom Metric" border={true} />


<Callout icon="📘" theme="info">
  #### Note

  Deleting a custom metric removes it permanently from the table. This action cannot be undone.
</Callout>

# Best Practices

Follow these best practices to ensure that your Conversions analysis remains accurate, actionable, and aligned with your business objectives

- Define conversion events aligned with business goals.
- Use revenue events when analyzing financial impact.
- Apply filters before drawing conclusions.
- Limit custom metrics to meaningful business metrics.
- Regularly review and refine lookback windows.
- Compare models before you decide where to invest. A campaign that gets more credit under First Touch than under Last Touch appears more often as the first qualifying engagement than the last.
- Keep the same attribution model when you compare time periods or campaigns. A different model changes how credit is shared, so the numbers are not comparable.

# FAQs

Find answers to the following common questions about using Conversions Board:

### How many conversion events can I configure?

You can configure up to five conversion events.

### Can I track revenue without defining a revenue property?

No. Revenue metrics require a numeric property associated with the conversion event.

### Do filters affect exports?

Yes. Exports reflect the current filter state and selected conversion event. For more information, refer to [Export Engagement Data](doc:conversions-board#export-engagement-data).

### Can I compare multiple conversion events at once?

Yes. You can select multiple conversion events simultaneously. Each selected event appears as its own set of columns in the Engagement Performance Table, so you can compare performance across events side by side.

### What attribution model does Conversions Board use?

By default, Conversions Board uses the Last Touch model. You can also select First Touch or Multi Touch. For more information, refer to [Attribution Models](doc:conversions-board#attribution-models).

### Can I use a different attribution model?

Yes. In the **Attribution** filters, you can select Last Touch, First Touch, or Multi Touch. With Multi Touch, you can share credit equally (Linear). You can also give more credit to recent engagements (Time Decay). Or you can set your own split for the first, middle, and last engagements (Custom). For the steps, refer to [Select an Attribution Model](doc:conversions-board#select-an-attribution-model).

### Are conversion goals campaign-specific?

No. Conversions Board uses account-level conversion events configured. These apply across all campaigns and journeys in your CleverTap account.

### **Why is my Campaign Stats conversion count higher than the&#x20;**&#x43;onversions Boar&#x64;**?**

Campaign Stats counts influenced conversions, so the same conversion can count against multiple campaigns. Conversions Board assigns credit according to the selected attribution model. Last Touch and First Touch give all the credit to one campaign or journey, while Multi Touch shares credit across qualifying engagements. With Linear and Custom, some credit can remain unassigned when there are more than 10 qualifying engagements. The total conversion count in Conversions Board can therefore be lower than the sum shown on individual Campaign Stats pages.
