---
title: Composite Events
excerpt: Understand what are Composite events and their properties.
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

A composite event combines two or more existing events into a single event. You can use it like any other event on the dashboard, for example, in reports and segments, so you can analyze the combined activity in one place instead of switching between separate events.

The following are some examples of how you can combine events to create composite events:

| Constituent Events                          | Composite Event      |
| ------------------------------------------- | -------------------- |
| Video Played and Song Played                | Content Consumed     |
| Item Purchased and Subscription Created     | Money Spent          |
| Flight Booked, Hotel Booked, and Cab Booked | Travel Booking Done  |
| Order Placed and Order Delivered            | Order Activity       |
| Article Viewed and Blog Viewed              | Content Viewed       |
| Cart Abandoned and Wishlist Abandoned       | Abandonment Activity |
| Credit Card Applied and Loan Applied        | Application Done     |
| App Launched and Website Visited            | Engagement Activity  |

## Composite Events List Page

The _Composite_ page lists your composite events. The counter above the list, such as 48/512 active events, shows how many events in your account count toward your global event limit.

<Image src="https://files.readme.io/3fbfadf25a98a2ac3afe9dfe4d371df46a6e84778f3703116aa18853b9224bc3-image.png" alt="View Composite Events List Page" align="center" caption="View Composite Events List Page" border={true} />


The following table describes each column in the list:

| Column               | Description                                                                                                                                                                   |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Composite Event Name | The name of the composite event. For example, _Purchase Activity_.                                                                                                            |
| Event Conditions     | The constituent events that make up the composite event. For example, _Charged, Bought, Purchased_.                                                                           |
| Description          | The description of the event. Shows _Not generated_ yet until a description is added. For more information, refer to [Add Description.](doc:composite-events#add-description) |
| Created On           | The date the composite event was created.                                                                                                                                     |
| Modified By          | The email address of the user who last modified the composite event.                                                                                                          |
| Modified On          | The date the composite event was last modified. The list is sorted by this column, newest first.                                                                              |
| Properties           | The number of event properties added to the composite event, such as 0 properties.                                                                                            |

# Create a Composite Event

Suppose you want to analyze all purchase-related activities users perform. Your dashboard already tracks events such as _Flight Booked, Purchased,_**&#x20;**&#x61;n&#x64;**&#x20;**_Charged_. Instead of analyzing these events separately, you can combine them into a single composite event called _Flight Booking Activity_.

1. Go to _Settings_ > _Schema_ > _Composite&#x20;_&#x66;rom the CleverTap dashboard.
2. Click **Create Composite Event**.
3. In the _Event name_ field, enter a name for the composite event. For example, Flight Booking Activity.
4. Under _Constituent event_, select the first event. For example, Flight Booked.
5. (Optional) Click **Filter** to add a condition to the event. For example, you can filter the _Flight Booked_ event by the booking _class_.
6. To add another event, click **Add Event** and select _Purchased_.&#x20;
7. Click **Add Event** again and select _Charged_.
8. Click **Create**.

<Image src="https://files.readme.io/33b40223abc4ab3e5c4851612851702611b194dcf7c9b95eec588356c9856579-2026-11-26_11-51-12_2.gif" alt="Create a Composite Event for Flight Booking Activity" align="center" caption="Create a Composite Event for Flight Booking Activity" border={true} />


Your composite event now includes three constituent events:

- Flight Booked
- Purchased
- Charged

Since the events are combined using an _OR_ condition, the composite event captures users who perform any one of these three events.

<Callout icon="📘" theme="info">
  ### Considerations

  Keep the following in mind when you create composite events:

  * You can combine existing events into a new composite event.
  * A composite event does not add to the event storage limit.
  * A composite event counts toward the global event limit.
  * A compsite event can have a maximum of 20 constituent events.
</Callout>

# Operations

You can perform the following operations from the _Composite_ page:

* [View Constituent Events](doc:composite-events#view-constituent-events)
* [Add Description](doc:composite-events#add-description)
* [Add Event Property](doc:composite-events#add-event-property)
* [Filter](doc:composite-events#filter)
* [Delete](doc:composite-events#delete)

## View Constituent Events

To check which events and filters make up a composite event, perform the following steps:

1. On the _Composite_ page, hover over any composite event.
2. Click the _View constituent events_ icon.

<Image src="https://files.readme.io/62fa6117510d7a253da4ecaf7db882b020d344d79600069a5282c2884a45fdd6-2026-11-26_13-11-11_1.gif" alt="View Constituent Events of a Composite Event" align="center" caption="View Constituent Events of a Composite Event" border={true} />


<Callout icon="far fa-circle-info" theme="info">
  ### Note

  This window is read-only. You cannot edit the name or the constituent events of an existing composite event. To change them, create a new composite event.
</Callout>

## Add Description

A description tells your team what the composite event represents. Descriptions appear in the Description column of the list. Until you add one, the column shows _Not generated yet_.

To add a description, perform the following steps:

1. On the _Composite_ page, hover over a composite event.
2. Click **Add Description**.
3. In the Description of event dialog, enter a brief description of the event. You can enter up to 280 characters.
4. Click **Save**.
5. (Optional) You can also use the CleverAI-suggested description. Click **Accept** to use it, or **Dismiss** to remove it and write your own.

<Image src="https://files.readme.io/33bc9126783b3799146ab0c43fe3cb7acc1cc36ebd71fa9c1f4a525c2b04eb88-2026-11-26_13-20-05_1.gif" alt="Add Description to a Composite Event" align="center" caption="Add Description to a Composite Event" border={true} />


## Add Property

You can add properties of the constituent events to a composite event. Once added, you can use the property with the composite event, without referring to the underlying event.

You can add two types of properties:

* [Single Property](doc:composite-events#single-property)
* [Composite Property](doc:composite-events#compositeproperty)

### Single Property

You can use one property from one constituent event. The composite event behaves as if the property belongs to it.

For example, you add the _class_ property with the _Flight Booked_ composite event.

To do so:

1. Click **Add Property** on the properties page.
2. For _Property type_, select _Single property_.
3. Under _Event properties_, in the _Event list_, select a constituent event. For example, Flight Booked. The list shows only the constituent events of this composite event.
4. In the _Property_ list, select the property. For example, class.
5. Click **Add**.

<Image src="https://files.readme.io/f44e22fdcb99986416b87641799517cbb3414ebc64f0b28a49bfd5c8171423a7-2026-11-26_15-24-25_1.gif" alt="Add a Single Property to a Composite Event" align="center" caption="Add a Single Property to a Composite Event" border={true} />

### Composite Property

Two or more properties from different constituent events, grouped under one name. When you analyze it, it works as a single property.&#x20;

For example, group _Flight booked price_ from the _Flight Booked_ event and _Purchase amount&#x20;_&#x66;rom the _Purchased_ event into a property called _Booking revenue_.

To do so:

1. Click **Add Property** on the properties page.
2. For _Property type_, select _Composite property_.
3. In the _Composite property_ name field, enter a name. For example, _Booking Revenue_.
4. Under _Event properties_, select a constituent event, such as _Flight Booked_**,** and then select the property from that event, such as _Price_.
5. Click **Add Property** to add another row, then select another event, such as _Charged,_ and its property, such as _Amount_.
6. Click **Add**.

<Image src="https://files.readme.io/893aae6671f5b8eaec42de87e205f94fdff1fadcdefa60cfbcd03f279fe2e9a5-2026-11-26_15-28-06_1.gif" alt="Add a Composite Property to a Composite Event" align="center" caption="Add a Composite Property to a Composite Event" border={true} />


After this, you can use the composite property in reports such as [Trends](doc:trends). For example, view a trend of Booking revenue.

<Image src="https://files.readme.io/cfea8e2-Events_Composite_Trend.png" alt="View a Composite Property in Trends" align="center" caption="View a Composite Property in Trends" border={true} />

## Delete a Composite Event

Deleting a composite event stops all engagements that depend on it. Review the dependent engagements before you delete the event.

To delete a composite event, perform the following steps:

1. On the _Composite&#x20;_&#x70;age, hover over a composite event.
2. Click the **Delete** icon.
3. In the _Delete composite event_ window, review the table of dependent engagements. It shows the Campaign name, Channel, Start time, and Created by for each engagement that uses the event.
4. Click **Delete**.

<Image src="https://files.readme.io/ca25f1a63f7a7999d3ab2b962fe0974c904c356349e184f5201e521abf3e46c0-2026-11-26_15-31-03_1.gif" alt="Delete a Composite Event" align="center" caption="Delete a Composite Event" border={true} />

## Filter a Composite Event

To narrow the list to the composite events you need, apply filters as follows:

1. Click the **Filter** icon.
2. In the _Filters_ panel, select one or more filters.
3. Click **Apply**.&#x20;

<Image src="https://files.readme.io/b8fc1c37c7a9ce6468615663b57250a766060251846224c9bea235792f6c9da5-image.png" alt="View Filter Options for Composit Events List Page" align="center" caption="View Filter Options for Composite Events List Page" border={true} />


The following table describes the available filters:

| Filter             | Description                                                                                | Options                                                                                            |
| ------------------ | ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| Time Period        | Shows composite events created or modified in the selected date range.                     | _Created on_ or Modified on, with a date range. Default is _All time_.                             |
| Properties         | Shows composite events based on whether they have properties.                              | _Has properties_, _No properties_                                                                  |
| Modified By        | Shows composite events last modified by the selected user.                                 | Select user                                                                                        |
| Description Status | Shows composite events based on how the description was added and whether it was reviewed. | _Manually Added_, _No Description_, _AI-Generated - Reviewed_, and _AI-Generated - Pending Review_ |

# Composite Events Limitations

Before you create a composite event, note where you cannot use it:

* You cannot split composite events by their event properties in Pivots, Trends, and Funnels.
* Composite events are not available for Live Behavior Segments, event triggers in Campaigns, Flows, mapped events in Catalogs, Recommendations, and Bulletins.
* Composite events are not available for Predictions and Conversion events.
* You cannot use a composite event as a constituent event of another composite event.
* You cannot export composite events using the AWS S3 and GCP export feature.