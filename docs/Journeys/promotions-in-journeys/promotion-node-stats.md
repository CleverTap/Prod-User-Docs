---
title: Promotion Node Stats
deprecated: false
hidden: true
metadata:
  robots: index
---
# Overview

Once a Journey with a Promotion node is live, you need to know whether the reward is working: how many users reached the node, how many received the reward, either loyalty points or a coupon, and how many did not. **Promotion node stats** answer these questions for each Promotion node.

<Callout icon="📘" theme="info">
  #### Private Beta

  Adding Promotion node to journeys is currently available in Private Beta. To access the feature, contact your Customer Success Manager. &#x20;
</Callout>

Promotion node stats appear on the **Node Stats** tab of your Journey, alongside the stats for every other node. They include the standard Journey stats that every node shows, plus reward-specific stats that show whether the reward was given.

For more information about the node itself, refer to [Promotions in Journeys](doc:promotions-in-journeys). For stats on other node types, refer to [Node Stats](doc:node-stats).

Each Promotion node has its own stats. If your Journey has two Promotion nodes, you see node stats for each node.

The examples in this guide use a Journey that credits **users who complete KYC with 100 loyalty points&#xA0;**&#x61;nd then sends a push notification. A second example uses a **WELCOME50** coupon that is assigned after a first purchase. These are assumed scenarios for illustration.

<Callout icon="far fa-circle-info" theme="info">
  #### Note

  Promotion nodes support loyalty points with a fixed number of points and single-code coupons. Stats cover whether the reward was given, not what users do with it later.&#x20;
</Callout>

# View Promotion Node Stats

To view Promotion node stats, perform the following steps:

1. Go to _Engagement_ > _Journeys_, and open the Journey.
2. Open the **Node Stats** tab.
3. If the Journey has multiple versions, select the version from the dropdown.
4. Select the Promotion node to see its stats.&#x20;

<Image src="https://files.readme.io/fdef98e85ee5690e96ad4a9c4c715d99a2e468d763843b541d4c061b53b26936-image.png" align="center" caption="Promotion Node Stats for Journey Having Promotion Node" border={true} />

## Node Stats

Like other nodes in the Journey, the Promotion node shows the standard Journey stats. (@Product - confirm exactly which are shown for this node)

| Stat                  | Description                                                                                                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Entered Node          | Number of users who reached the Promotion node.                                                                                                                                 |
| Moved forward         | Number of users who left the node through its outputs. For a Promotion node, this is broken down into **the following: Delivered**,**&#x20;Not Delivered, and Failed**.         |
| Waiting users         | Number of users still waiting. Users who are before the node are counted as **Before Node**. Users waiting at the node, for example during a delay, are counted as **At Node**. |
| Goal Met              | Number of users who met the Journey goal.                                                                                                                                       |
| Journey timeout exits | Number of users who left the Journey because the Journey timeout was reached.                                                                                                   |

### Moved forward via Delivered and Not Delivered

For a Promotion node, Moved forward shows a breakdown by the path users took. It tells you how many users received the reward and how many did not.&#x20;

| Moved Forward Via | Description                                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------------------------- |
| Delivered         | Users who received the reward: points credited to their wallet, or a coupon assigned.                         |
| Not Delivered     | Users who did not receive the reward because the loyalty service could not give it.                           |
| Failed            | Users who did not receive the reward due to a CleverTap system issue that prevented it from being processed.  |

For example, if 1,000 users entered the node and Moved forward via Delivered shows 980, then 980 users received 100 points. For a coupon node, the same count means 980 users were assigned the coupon. The remaining users are counted under Not Delivered or Failed, or are still waiting.

<Callout icon="🚧" theme="warn">
  ### Journey Reports Include Only Path and Goal Stats

  Journey Reports include the Promotion node with path and goal stats only, which are the same stats shown for every node. Reward stats are not included in Journey Reports. Use the **Node Stats** tab to see the reward stats for the node.
</Callout>

## Reward Stats

Reward stats show how many rewards were given and how many were not. They are similar to the stats you see for a promotion campaign, but only for distribution and errors.

<Image src="https://files.readme.io/cd0a00d23e3f37164c62728bfac6b38a2a25b9c5376d11b01802a34242d0067d-image.png" align="center" caption="Promotion Reward Stats for Journey Having Promotion Node" />

| Metric              | Applies To  | Description                                                |
| ------------------- | ----------- | ---------------------------------------------------------- |
| Rewards distributed | All rewards | Number of times a reward was assigned through this node.   |
| Points distributed  | Send wallet | Total loyalty points this node credited to users' wallets. |
| Coupons distributed | Send coupon | Total number of times this node assigned the coupon.       |

## FAQs

## **Are redemption stats available?**

No. The stats cover whether the reward was given, not what users do with it later, such as spending points or using a coupon.