---
title: Personalization in Journeys
excerpt: Understand how to personalize your messages in journeys.
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  title: ''
  description: ''
  robots: index
---
## Overview

When you orchestrate a journey for your users, sending personalized messages makes each message more relevant, and users are more likely to act on it. For example, a message can greet the user by name and mention the item they left in their cart. It gets more attention than a generic reminder.

Journeys support the following three types of personalization:

* [User Profile Property](#personalize-with-user-properties): Personalize with details stored on the user's profile, such as name or email, at any delay in the journey.
* [Event Property Under 24 Hours](#personalize-with-event-properties-less-than-24-hours): Personalize with details of the triggering event in messages that follow it by less than 24 hours.
* [Event Property Over 24 Hours](#personalize-with-event-properties-24-hours-or-more): Personalize with details of the triggering event, saved by Journey Context, in later messages.

<Callout icon="📘" theme="info">
  #### Need event details for longer than 24 hours?

  Event personalization across nodes keeps event details for only 24 hours after the event. To personalize messages that go out later, or to keep a goal or exit tied to a specific order, use Journey Context. For more information, refer to [Journey Context](doc:journey-context).
</Callout>

## User Property Personalization in Journeys

User properties are the details that CleverTap stores on each user's profile. Examples are name, email address, phone number, and identity. They also include any custom properties that your account tracks. Use them when a message depends on who the user is, not on what they did.

### Use Cases

The following use cases show how user properties make a message more personal, even in journeys that finish within a day. The property names are examples. Use the properties that your account tracks.

* **Event Ticketing**: A user opens the app on a Friday evening. The journey sends a push message, "Hi Riya, new Thriller movies are now showing in Mumbai. Book your seats." The message uses the _Name_, _Favorite Genre_, and _City_ properties.
* **Food Delivery**: A user opens the app at lunchtime but does not place an order. Thirty minutes later, the journey sends a push message, "Hi Arjun, craving Biryani? Order from your favorite restaurants now." The message uses the _Name_ and _Favorite Cuisine_ properties.
* **Quick Commerce**: A user opens the app but does not place an order. The journey sends an SMS, "Hi Meera, your Gold membership gives you free delivery on this order." The message uses the _Name_ and _Membership Tier_ properties.

### User Properties Personalization for Messages

You personalize a message in the editor of an engagement node after you construct the journey. To personalize a message with a user property:

1. Click an engagement node and create a campaign.
2. Click **What**.
3. Click the **Message Type** that you want to use.

<Image src="https://files.readme.io/02868b8-Journeys_campaign_personalization.png" alt="The What section of an engagement node with the message type options displayed" title="Select the message type for a journey campaign" align="center" width="90% " border={true} />

4. Click **Go To Editor** to edit the message.
5. In the message editor, click the **Personalization** icon at the top of the page, or type `@` in the message.
6. Click **Profile**.
7. Click the user property that you want to use, for example, **Name**.
8. Enter a default value there, for example. CleverTap uses it when a user has no value for the property. The message then reads "Hi there" instead of leaving a blank space.
9. Click **Done** to save the message.

<Image src="https://files.readme.io/055e687-CNP_Personalization.png" alt="The message editor showing a personalized message with the Personalization options" title="Create a personalized message" align="center" width="90% " border={true} />

CleverTap reads the profile value when the user reaches the engagement node. The message uses the value that is on the profile at that point. For example, if an earlier node in the journey updates a property, the message uses the updated value.

If *Nested Object Personalization* is enabled for your account, you can also use a property nested inside another profile property.

## &#x20;Event Properties Personalization (Less Than 24 Hours)

Event properties are the details of an action that a user performed, such as the product name and price in an _Added to Cart_ event. In an event-triggered journey, the engagement nodes can use the properties of the event that started it. This works even if other nodes sit between them. It is called _event personalization across nodes_. Use it when a message depends on what the user did. The message must go out within 24 hours of the event.

### Use Cases

The following use cases show how event properties make a message relevant to what the user did. The event and property names are examples. Use the events that your account tracks.

* **Bill Payments**: A payment fails because of a network error. Ten minutes later, the journey sends a push message, "Your $20 electricity bill payment did not go through. Tap to try again." The message uses the *Amount* and *Bill Type* properties of the _Payment Failed_ event.
* **Video Streaming**: A user starts a series but does not finish the episode within two hours. The journey sends a push message, "Ready to finish Episode 4 of Mystery Island? Pick up where you left off." The message uses the *Series Name* and *Episode Number* properties of the _Video Started_ event.
* **Travel Booking**: A user books a flight. Two hours later, the journey sends an email, "Your flight to Goa is confirmed. Add a cab for your airport pickup." The message uses the *Destination* property of the _Booking Confirmed_ event.

### Event Properties Personalization for Messages

Before you start, make sure the journey begins with an event and that the delay before the engagement node is less than 24 hours. To personalize a message with an event property:

1. Click the engagement node that follows the event, and create a campaign.
2. Click **What**.
3. Click the **Message Type** that you want to use.
4. Click **Go To Editor** to edit the message.

<Image src="https://files.readme.io/02868b8-Journeys_campaign_personalization.png" alt="The What section of an engagement node with the message type options displayed" title="Select the message type for a journey campaign" align="center" width="90% " border={true} />


5. In the message editor, click the **Personalization** icon at the top of the page.
6. Click **Event**.

![](https://files.readme.io/db26dbfaa976536ce12980e28745dfdbdab9bfd074617e3296bd9a76c8555fd5-Screenshot_2026-12-08_at_16.18.19.png)

7. Click the event property that you want to use, for example, **Destination**.
8. Enter a default value, for example, _your destination_. CleverTap uses it when event details are unavailable for a message.
9. Click **Done** to save the message.

When you publish the journey, CleverTap verifies that each message can retrieve its details from a single event. If it cannot, it shows the error "Validation for Event Personalization failed", and you cannot publish the journey. This happens when a message that uses event properties meets any of the following conditions:

* The message node has more than one incoming path.
* The message node comes directly after a Wait node.
* The message node comes after a Segment timeout path.
* The message breaks one of the [three rules](#when-event-personalization-is-available).

## Event Properties Personalization (24 Hours or More)

Event personalization across nodes cannot reach messages sent 24 hours or more after the event. In this case, use Journey Context. It saves the event properties that you choose, so that later messages in the journey can use them while your Journey Timeout Window lasts. It can also keep a goal or exit tied to a specific order.

For more details, refer to [Journey Context](doc:journey-context).

<br />
