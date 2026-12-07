---
title: Promotions in Journeys
hidden: true
---
## Overview

Loyalty programs work best when the reward reaches the user at the right moment, for example, right after they complete KYC, a few days after they abandon a cart, or just before their points expire.&#x20;

With Promotions in Journeys, you can:

- **Reward users at the right time.** Give a reward right after a key action, after a delay, or when a user comes back, so it reaches them at the time it has the most impact.
- **Do it all in one flow.** Reward and message users in the same Journey, instead of running a separate promotion campaign and building messages around reward events.
- **Send the right follow-up.** Branch on whether the reward was given, so only the users who received it get the message that mentions it.
- **Measure each reward**. View stats for every Promotion node to see how many users were rewarded. For more information, refer to [Promotion Node Stats](doc:promotion-node-stats).

<Callout icon="far fa-circle-info" theme="info">
  #### Private Beta

  Adding Promotion node to journeys is currently available in Private Beta. To access the feature, contact your Customer Success Manager. &#x20;
</Callout>

&#x20;Add a node to your Journey canvas, choose the reward, either loyalty points or a coupon, and CleverTap gives the reward when the user reaches the node. The user then leaves the node through one of the following paths:

- **Delivered**, if the reward was given: the points were credited to the user's loyalty wallet, or the coupon was assigned to the user.
- **Not Delivered**, if the request reached the loyalty service but the reward was not given, for example because of a guardrail or a configuration issue.
- **Failed**, if CleverTap could not send the request to the loyalty service.

You decide what happens next on each path. For example, you can send a push notification that confirms the reward on **Delivered**, and a different message, or an exit, on **Not Delivered**. On **Failed**, you can retry the reward or exit the user.

For more information about these paths, refer to [Connect Paths](doc:promotions-in-journeys#connect-paths).

<Image src="https://files.readme.io/292b92db6386c0e71133763d0a8e3cddde5ca3788f48cc8c510ad2a60e04eac0-promotion-node-paths.png" align="center" caption="Promotion in Journeys" />

Because the branching is based on whether the points were actually credited, you no longer have to guess from downstream events. Each Promotion node also has its own stats, so you can see how many users were rewarded and how many were not.

<Callout icon="📘" theme="info">
  #### Availability

  Promotion nodes currently supports two types of reward types:&#x20;

  - [**Loyalty points**](doc:create-loyalty-wallet)**&#x20;with a fixed number of points**. Every user who reaches the node receives the same number of points.&#x20;
  - [Coupons](doc:create-coupons) with a single code based on user actions. The Journey assigns the same code to every user who qualifies.

  Only static values are currently supported. Other reward types, such as partner vouchers, and values that vary by user, such as event-based or personalized values, are coming soon.
</Callout>

Use a Promotion node when the reward is part of a user's journey with your brand, and you want to message around it in the same flow. If you want to run a standalone promotion that isn't tied to a Journey, use a promotion campaign instead.

## Use cases

The examples below use an e-commerce app with a loyalty program.&#x20;

- **Welcome reward after KYC.** A new user completes verification. Credit welcome points straight away and send a push notification prompting them to explore the app.
- **Win-back.** A user has not made a purchase for 30 days. Credit a small number of points, wait a day, then send an email reminding them what they can redeem.
- **Cart recovery.** A user abandons a cart. After a delay, credit points as an incentive, and message only the users who received them.
- **Loyalty nudges.** Reward users who reach a milestone, such as a third order, and congratulate them in the same flow.

## Prerequisites

Ensure you have the following:

- The Promotions add-on is enabled for your account. Contact your CleverTap account manager to purchase it.
- Promotions in Journeys is enabled for your account. This is separate from the Promotions add-on. Contact your CleverTap account manager if you do not see the **Promotions** category in the node panel.
- Loyalty is set up in your account.
- You have permission to create or edit Journeys.

Throughout this guide, we will use one example: you want to credit **100 loyalty points** to users who complete KYC and then send them a push notification confirming the reward.

## Add Promotion Node to Journey

The setup involves the following four steps:

1. [Add Promotion Node to Journey Canvas](doc:promotions-in-journeys#add-promotion-node-to-journey-canvas).
2. [Configure Reward](doc:promotions-in-journeys#configure-reward).
3. [Set Up and Connect Delivered, Not Delivered, and Failed paths](doc:promotions-in-journeys#connect-paths).
4. [Publish Journey](doc:promotions-in-journeys#publish-journey).

### Add Promotion Node to Journey Canvas

1. Go to _Engagement_ > _Journeys_ and create a new Journey.
2. Drag the Wallet node (for loyalty points) or the Coupon node (for a coupon) onto the canvas. On the canvas, the nodes appear as _Send wallet_ and _Send coupon_.

<Image src="https://files.readme.io/a7c3dc596291b66b1e25c74a01685f9bc5682cc9fedeb1e8eb9b0d366683e6e6-Add_Promotion_Node_to_Journey.gif" align="center" caption="Add Promotion Node to Journey Canvas" />

### Configure Reward

The settings depend on the node you added.

### Send Wallet&#x20;

Open the node and configure the following:

<Image src="https://files.readme.io/9b8c98e6fc5d659d9b8f0b55b8fba301acbd95c39edb6e45a7b7ccaa837c37bd-image.png" align="center" caption="Configure Reward - Wallet" border={true} />

| Field                  | Description                                                                                                                                                                                                              |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Loyalty wallet         | The wallet the points are credited to. Select a wallet from the _Select wallet_ dropdown. If your account has only one wallet, it is selected automatically. If you do not see any wallets, create one in Loyalty first. |
| Points earning scheme  | How the points are calculated. For Wallet, select _Flat_ to credit the same number of points to every user.                                                                                                              |
| Points value           | The number of points to credit. In our example, enter `100`. The value must be a static number greater than 0.                                                                                                           |
| Custom points validity | By default, points activate immediately and expire as configured in your wallet setup. Select this option to set your own activation and expiry.                                                                         |
| Activation             | Available with custom validity. Choose _Immediate_ or _Custom_ to activate the points after a set number of minutes, hours, days, or weeks.                                                                              |
| Expiry                 | Available with custom validity. Choose _Never_, _Specific date_, or _Custom_ to expire the points after a set duration.                                                                                                  |
| Additional parameters  | Optional. Custom key-value metadata stored with the points transaction. Enter static values. For more information, refer to [Add Custom Properties](doc:create-loyalty-wallet#add-custom-properties)​.                   |

<Callout icon="📘" theme="info">
  #### Personalizing Metadata

  You can personalize metadata values using event properties, user profile properties, or Liquid Tags. Event and Liquid personalization uses only the latest action node event in the Journey, and is not available if more than 24 hours pass before the node. For delay beyond 24 hours, use the [Journey Context](doc:journey-context) feature.
</Callout>

### Send Coupon

Open the node and configure the following:

| Field                        | Description                                                                                                                                                                                                                                            |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Coupon type                  | Single code is the only coupon type supported in this phase. The Journey assigns the same code to every user who qualifies.                                                                                                                            |
| Coupon code                  | Select a single-code coupon from the dropdown. If you do not see any coupons, create a single-code coupon first in _Promotions_ > _Rewards_ > _Coupons_.                                                                                               |
| Coupon redemption activation | When the user can start using the coupon. Select _Immediate_, or _Custom_ to activate the coupon after a set number of weeks, days, hours, or minutes of being rewarded. This setting is required: if you select Custom, enter a value greater than 0. |
| Additional parameters        | Optional. Custom key-value metadata stored with the reward. Enter static values.                                                                                                                                                                       |

<Callout icon="far fa-circle-info" theme="info">
  #### Note

  The coupon code is not added to your messages automatically. Currently, you cannot insert the assigned coupon code into a message with a personalization tag. Because a single-code coupon is the same code for every user, type the code directly in the message text of the node that follows the Delivered path.
</Callout>

## Connect Paths

The Promotion node has three outputs:

- **Delivered:** Users who received the reward.
- **Not Delivered:** Users who did not receive the reward because of a guardrail, a configuration issue, or a system error.
- **Failed:** Users whose reward could not be processed because of a CleverTap system issue.&#x20;

Connect each output to the next node. In our example, connect **Delivered** to a push notification node that confirms the points, and connect Not Delivered to a Force exit node. Connect Failed to another Promotion node to retry the reward, or to a Force exit node to end the user's Journey.&#x20;

You can add a time delay before the Promotion node and on each of its outputs. By default, there is no delay.&#x20;

Every user who reaches the Promotion node leaves through exactly one of the three paths. Delivered and Not Delivered depend on the loyalty program's reported outcome for the user. Failed is separate and happens before that outcome exists.

In the examples below, your Journey credits users who complete KYC with 100 loyalty points and then sends a push notification.

### **Delivered**

The reward was given. For a Send wallet node, CleverTap credited the points to the user's loyalty wallet. For a Send coupon node, CleverTap assigned the coupon to the user.

### Not Delivered

The request reached the loyalty or coupon program, but the reward was not given. There are two cases:

- Case 1: A configuration issue prevented the reward from being delivered. A guardrail, such as a limit on how many times a reward can be given, or a configuration issue, such as an inactive or deleted wallet or coupon, stopped the reward. For the full list of errors, refer to [Promo Campaign Errors](doc:promo-campaign-errors).
  - Example (Wallet): After you publish the Journey, the loyalty team pauses the "Summer Points" wallet. Meera completes KYC and reaches the node, but points cannot be added to an inactive wallet. She takes the _Not Delivered_ path, and so does every other user who reaches the node until the wallet is active again.&#x20;
  * Example (Coupon): The coupon `WELCOME50` ends on 31 October. A user who makes a first purchase on 1 November reaches the node, but the coupon is no longer active. The user takes the _Not Delivered_ path.
- Case 2: A system error stopped the reward. The reward program attempted to assign the reward but did not complete the assignment. The program retries before giving up. For example, Ravi reaches the node while the loyalty ledger is having a database problem. The 100 points are not added, even after the retries, so he takes the _Not Delivered_ path.

Users on this path did not receive the reward, so do not send them a message mentioning it. For example, send a message inviting them to keep shopping or exit.

### Failed

A CleverTap system issue prevented the reward from being processed before the loyalty service could process it. The reward is not assigned to the user.

For example, Sunita reaches the Promotion node, but a system issue stops the reward from being processed. She takes the Failed path and does not receive the reward.

Because nothing was processed, you can try again. Connect the Failed path back to the same Promotion node to retry the reward, or connect it to a Force exit node to end the user's Journey.

<Callout icon="far fa-circle-info" theme="info">
  #### Not Delivered vs. Failed&#x20;

  Not Delivered means the loyalty service received the request and reported that the reward was not given. Failed means a CleverTap system issue stopped the reward before the program could process it.
</Callout>

## **Connection rules**

The Send wallet and Send coupon nodes follow the same connection rules.&#x20;

The table shows which nodes can connect into a Promotion node (input) and which nodes a Promotion node can connect to (output). The Send wallet and Send coupon nodes follow the same rules.

<Table>
  <thead>
    <tr>
      <th style={{ width: "12.4%" }}>
        Node Type
      </th>

      <th style={{ width: "43.5%" }}>
        Input<br />Can Connect into Promotion Node
      </th>

      <th style={{ width: "44%" }}>
        Output<br />Promotion Node can Connect to
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Segment nodes
      </td>

      <td>
        Action, inaction, past behavior, and custom list segments.
      </td>

      <td>
        Action, inaction, and past behavior segments. Custom list segments cannot follow a Promotion node.<br />
      </td>
    </tr>

    <tr>
      <td>
        Engagement nodes
      </td>

      <td>
        Push, Email, WhatsApp, SMS, and Webhook.
      </td>

      <td>
        Push, Email, WhatsApp, SMS, and Webhook.
      </td>
    </tr>

    <tr>
      <td>
        Controller nodes
      </td>

      <td>
        None. Controller nodes, such as User profile update, cannot connect to a Promotion node.
      </td>

      <td>
        Force Exit
      </td>
    </tr>

    <tr>
      <td>
        Promotion nodes
      </td>

      <td>
        A promotion node can connect to another promotion node.
      </td>

      <td>
        A promotion node can connect to another promotion node.
      </td>
    </tr>
  </tbody>
</Table>

### Publish Journey

**Once you are done setting up the journey, click Save, then click Publish.&#x20;**&#x41;fter users start reaching the node, open the **Journey's Node Stats** tab to see how many were rewarded. For more information, refer to [Promotion Node Stats](doc:promotion-node-stats).

<Callout icon="🚧" theme="warn">
  #### Edit Promotion Node in Live Journey

  In this release, you cannot edit a Promotion node after the Journey is published. To change the points, expiry, or metadata, create a new Journey.&#x20;
</Callout>

## FAQs

### **Can I credit a different number of points to each user?**

Not yet. In this release, every user who reaches the node gets the same fixed number of points.

### **Can I use more than one Promotion node in a Journey?**

Yes. Each node has its own settings, paths, and stats.

### **Where can I see the points I credited?**

In the user's loyalty wallet transactions, where the source shows as **Journey**.

<br />