---
title: Journey Context
excerpt: >-
  Understand how Journey Context lets you persist event properties captured
  earlier in a Journey and reuse them later for personalization and for goal or
  exit evaluation.
deprecated: false
hidden: false
metadata:
  robots: index
---
# Overview

A Journey can personalize messages and decide when to stop, using details from an event, in one of two ways: event personalization across nodes or Journey Context.

With event personalization across nodes, you can only use details from the event for 24 hours after it happens. This works when your next message goes out the same day. But say a customer places an order, and a day later you want to send them a push about that same order, then a few days after that, a follow-up email that also mentions it. By then, those details are gone, and you cannot personalize the message using the same product attributes.

Journey Context fixes this. It saves the details you choose, for example, the item name, and lets you use them later in the same Journey, no matter how much time has passed, for as long as your Journey conversion window allows (6 months, by default).

This feature helps with the following:

- **Personalize messages sent well after the event**. Mention details from an event, even if your message goes out days or weeks later.
- **Use details from more than one event in the same message**. For example, mention something from an earlier event and something from a later one in the same message.
- **Keep using saved details, even with other steps in between**. Adding a wait, a branch, or another step between saving the details and using them does not cause you to lose them.
- **End a Journey for the right customer, and the right reason**. Instead of ending a Journey for anyone who does something similar, end it only for the customer who does that one specific thing, for example, completing that exact order.

## Use Cases

These examples show Journey Context at work. Each one saves details when your app raises an event, then uses them in a message sent more than 24 hours later. The Journey ends only for the customer's own order, application, or choice.

### Recover an Abandoned Cart for a Specific Product

Your app raises _Added to Cart_ when a customer adds a product to their cart, for example, a pair of running shoes. If they do not buy, you follow up for up to three days with messages that name the shoes and their category. The Journey stops only when the customer orders those shoes.

- **What you save:** `Product Name` and `Product Category` from the _Added to Cart_ event.
- **What they receive:** A push notification after three hours, an email a day later, and another email two days after that.
- **When they leave:** An _Order Placed_ event with a matching `Product Name`.

### Nudge Customers to Finish a Partial Loan Application

Your app raises _Loan Application Started_ when a customer begins a home loan application without submitting it. Two days later, you remind them to finish it and name the pending step, such as Know Your Customer (KYC) verification. The Journey stops only when that application is submitted, even if the customer has another one open.

- **What you save:** `Loan Type`, `Pending Step`, and `Application ID` from the _Loan Application Started_ event.
- **What they receive:** A push notification after two days, then an email three days after the push.
- **When they leave:** An _Application Submitted_ event with a matching `Application ID`.

### Bring Players Back to the Next Level

Your app raises _Level Completed_ when a player finishes a level. If the player stops playing, you nudge them two days later to play the next level by name. When they start that level, the goal is met and the Journey ends.

- **What you save:** `Next Level Name` from the _Level Completed_ event.
- **What they receive:** A push notification after two days, then a second push three days after the first.
- **When they leave:** A _Next Level Started_ event, which meets the goal.

<Callout icon="📘" theme="info">
  #### **Note**

  Journey Context does not replace event personalization across nodes. Use event personalization acroos nodes for same-day or next-day touchpoints. Use Journey Context when a node needs data from more than 24 hours earlier, or when an exit or goal condition needs to stay tied to a specific order, cart, or transaction.

  For more information on the existing mechanism, refer to [Personalization in Journeys](https://docs.clevertap.com/docs/personalization-in-journeys).
</Callout>

# Create Journey with Context

Consider an online retailer that wants to remind customers who add an item to their cart but don't complete the purchase.

- A day later, they get a push reminding them about that item.
- If the push is delivered, two more days pass, and they receive a follow-up email mentioning the same item, using the same saved details as the push.

Without Journey Context, the _Product Purchased_ event cannot reliably reference the original product that was added to the cart.

The following is the Journey flow:

<Image src="https://files.readme.io/7a1d3415e9beb76b379b66b4ef047c9a5dcc2fb1f9fd5a3f8d8af6ec7ee7d4cf-Journey_with_Context.png" align="center" caption="Journey with Context" border={true} />


Setting up a journey with context involves the following three steps:&#x20;

1. Set Up Context and Save Item Details.
2. Personalize Messages with Captured Context
3. Map Exit or Goal Condition to Captured Contexts

<Callout icon="📘" theme="info">
  #### Limits

  A Journey can capture context on up to 5 Segment nodes, with up to 10 properties captured per context node.
</Callout>

## Set Up Context and Save Item Details

Repeat this on every Action node that needs to contribute a context.

To capture context from a triggering event, perform the following steps:

1. Open the Journey _Setup_ and select the event that triggers the journey, for example, _Added to Cart_.
2. Click **Add Context** and give it a name, for example `Added to Cart`.
3. Select up to 10 properties to persist from the event, for example `Product Name`, and  `Price`.
4. Click **Save & Close** to save the setup.


<Image src="https://files.readme.io/6efb540d40595c643e960e01bd0cd60fd32ed73b8bb342cc6c1821dba1e4089d-Set_Up_Journey_and_Add_Context.png" align="center" caption="Set Up Journey and Add Context" border={true} />


## Personalize Messages with Captured Context

Both messages go out more than 24 hours after _"Added to Cart_," so they both need Journey Context.&#x20;

To reference captured context in a message, perform the following steps:

1. Open the engagement node that sends the personalized message, for example, the Push Notification that reminds the customer about the item in their cart.

2. _Personalize_ your message in the editor using Liquid tags, as shown in the example below. Insert the context token for each property you need, for example `JourneyContexts["Added to Cart"]["Product Name"]`.

   <Image src="https://files.readme.io/ac14cc637abcbcb0647de49e6e2c19cbf41b32dc5967069dc0330a48efbd9715-Push_-_Message_1.png" align="center" caption="Personalizing Push Notification for Cart Reminder" border={true} />


3. **Save** and click **Done**.

Repeat this for every engagement node that needs context, referencing whichever context (or contexts) each one needs:


<Image src="https://files.readme.io/adce2532862d96e595553f2e5ffbbe49aeeac1a4df4fbfb20b430d1dbb7de72b-Email_-_Message_2.png" align="center" caption="Personalizing Email Campaign for Second Reminder" border={true} />


Both messages and the exit goal remain tied to the specific product added to the cart throughout, well beyond the standard 24-hour personalization window.

<Callout icon="🚧" theme="warn">
  **Warning**<br />Details saved with Journey Context are only available for as long as your Journey Timeout Window lasts (6 months, by default, unless you change it). After that window passes, the saved details are gone. In a message, this means any Journey Context token falls back to its default text instead of the real value. In a Goal or exit condition, there is nothing left to match against, so that condition can no longer be met.

  For example, the Journey Timeout Window is 30 days, and you save details on Day 1. Any message that tries to use those details after Day 30 sends its fallback text instead, and any Goal or exit condition depending on them stops working. Set your Timeout Window to cover the full length of your Journey.
</Callout>

## Map Exit or Goal Condition to Captured Contexts

To make an exit or goal condition depend on the same product you captured earlier, perform the following steps:

1. Open the exit or goal node for the Journey.

2. Switch the exit condition from a Non-contextual condition to a Contextual one.

3. Add a condition mapping the `Product Name` on a _Product Purchased_ event to the previously captured property, `JourneyContexts["Added to Cart"]["Product Name"]`.

   Repeat this if you have more than one condition to map; the user exits the Journey as soon as any one of them is met.


   <Image src="https://files.readme.io/a4be844152ead43c7d8f022a1159c56d8d80be394ceb9e5979a0309adbd42795-Goal_Setup_-_Product_Purchased.png" align="center" caption="Goal Setup - Product Purchased" border={true} />


4. Click **Save & Close** to save the mapping.

The Journey now exits only when the customer buys the product saved in this context.

# Choosing Right Personalization Approach

The choice comes down to timing and scope:

- **Use standard event personalization across nodes** when the node that needs the data fires within 24 hours of its own triggering event, and does not need details from any other event. For example, a message sent within 24 hours of _Added to Cart_ that mentions only that event's properties does not need Journey Context.
- **Use Journey Context** when a node needs data from an event that occurred more than 24 hours earlier, when a single message needs to combine details from multiple events, or when a Goal needs to remain tied to the exact order or transaction rather than to any similar event. In the running example, the shipping update needs Journey Context on all three counts: it fires days after _Order Placed_, it references both events, and its Goals must match this specific order.

The two mechanisms are not mutually exclusive within a single Journey. As this walkthrough shows, the same Journey can rely on standard personalization for an immediate node and switch to Journey Context only where the 24-hour window or the single-event limit would otherwise get in the way.