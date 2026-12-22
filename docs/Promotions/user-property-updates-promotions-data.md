---
title: User Property Updates with Promotions Data
excerpt: >-
  Learn how CleverTap records your Loyalty Wallet points and Loyalty Tier level
  onto each user's profile, so you can use them in Segments, Campaigns, and
  Journeys.
---
# Overview

CleverTap writes reward data users earn, such as points in a Loyalty Wallet, to each user's profile as reserved custom user properties. You can use these properties in Segments, Campaigns, and Journeys. You cannot create, edit, or overwrite them through the API, SDK, dashboard, or CSV upload.

With user property updates, you can:

* Segment users by points balance. For example, users with 500 or more active points.
* Find users whose points are about to expire.
* Send campaigns and run journeys for these users, without sending the reward data from your app or backend.

CleverTap updates the following reward data.

| Reward Data    | User Property       | Type          | What It Holds                                                                                                                             |
| -------------- | ------------------- | ------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Loyalty Wallet | `ct_loyalty_ledger` | Nested Object | Six values per wallet: active points, points expiring soon, earliest expiry date, and the net credited, net redeemed, and expired totals. |

For the full list of values, data types, and how they appear on a profile, refer to [Reserved Custom Properties for Promotions](doc:user-profiles#reserved-custom-user-property-for-promotions).&#x20;

<Callout icon="far fa-circle-info" theme="info">
  ### Important

  Coupons, Partner Vouchers, and Custom Rewards are not updated to user properties. To target users based on these rewards, use the events that Promotions raises when a user receives or redeems them.
</Callout>

# Use Cases

The following table lists use cases for the Promo user properties. The thresholds are examples. Adjust them to fit your program.

| Industry             | Use Case                                                                    | Segment Condition                                                                                      | What You Can Send                                     |
| -------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| Fintech or Banking   | Drive spend among users with large balances.                                | `active_points` is greater than 500.                                                                   | An offer that encourages users to spend their points. |
| Fintech or Banking   | Retain users whose large balances are about to expire.                      | `points_expiring_soon` is greater than 500, and `earliest_expiry_date` is within the next seven days.  | A reminder to redeem before the points expire.        |
| E-commerce or Retail | Re-engage users who hold points but have not purchased in the last 30 days. | `active_points` is greater than zero, and the user has not done the _Charged_ event in that period.    | A cart activation message that mentions their points. |
| Food Delivery        | Remind users to redeem points before they expire.                           | `points_expiring_soon` is greater than zero, and `earliest_expiry_date` is within the next seven days. | A timely redemption reminder.                         |
| Gaming               | Promote redemption among users who earn more than they redeem.              | `net_credited_points` is high, and `net_redeemed_points` is low.                                       | A message about what the points can unlock.           |

# Prerequisites

Before you use user property updates, ensure that:

* Your account has the Promo add-on. CleverTap reserves the wallet user property for every account with the add-on, even before any user has a value.
* For wallet data, your account has user property updates enabled. This feature is in Private Beta. To get access, contact your Customer Success Manager.
* For wallet nested user property, ensure that the nested user property feature is enabled for your account.

<Callout icon="📘" theme="info">
  ### Limits for User Property Updates

  * Up to three wallets per account can have user property updates turned on.
  * The wallet property counts toward the 256 custom user property limit.
  * In the case of nested user proerty for Wallet, it counts towards 1 out of 5 root keys limit.
</Callout>

# Enable User Property Updates

The following table summarizes how to enable updates to user properties for each type of reward data.

| Reward Data    | How to Enable                                                                                                                                    | Can You Turn It Off?                              |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------- |
| Loyalty Wallet | Set the _Update user property_ to **Yes** for each wallet when you create the wallet, or, for a wallet created earlier, from its _Overview_ tab. | No. After you turn it on, you cannot turn it off. |

## Loyalty Wallet

You turn on user property updates for one wallet at a time. The steps depend on whether you are creating a new wallet or using one you created earlier.

<Tabs>
  <Tab title="New Wallet">
    The setting appears in the first step of wallet creation.

    To turn on user property updates for a new wallet, perform the following steps:

    1. Go to **Promotions** from the CleverTap dashboard.

    2. Click **Rewards** and select **Loyalty Wallets**.

    3. Click **Create Loyalty Wallet**. The _Wallet setup_ step opens.

    4. Configure the Loyalty Wallet and, under _User property_, set **Update user property** to **Yes**. For more information, refer to [Create Loyalty Wallet](doc:create-loyalty-wallet).
       <Callout icon="🚧" theme="warn">
         #### You Cannot Change Setting Later

         Select **Yes** or **No** before you create the wallet. After you save the wallet, you cannot change the setting from the wallet form. If you select **No**, you cannot turn on user property updates for that wallet in this release.
       </Callout>

    5. Click **Create** to save the wallet.

    After you save the wallet, CleverTap writes its properties to the user profile. It does so on the first wallet activity of that user. For example, the app credits points to User A. User A's profile then shows the six user property values for the wallet.

    ### Best Practices for New Wallets

    * Decide before you create the wallet. If you may want to segment users by points, select **Yes**.
    * Count your wallets first. Only three wallets per account can write user properties. Turn on the setting for the wallets you need to segment, and leave it off for the rest.
  </Tab>

  <Tab title="Existing Wallet">
    \Wallets created before this feature launched do not write user properties. You can enable user property updates once from the _wallet's Overview_ tab. This option is available only for active wallets.

    <Callout icon="🚧" theme="warn">
      ### Can Turn it On Only Once

      After you confirm, the setting stays on. You cannot turn it off.
    </Callout>

    To turn on user property updates for an existing wallet, perform the following steps:

    1. Go to **Promotions** from the CleverTap dashboard.

    2. Click **Rewards** and select **Loyalty Wallets**.

    3. Open the wallet. For example, _Diamond Wallet_. The _Overview_ tab opens. When the setting is off, a banner titled **User property assignment not set** appears at the top of the page.

    4. Under _Setup Details_, click **Update User Properties.&#x20;**&#x54;he _Update User Property_ dialog opens.&#x20;

       <Image src="https://files.readme.io/b28324203cf2183a4b1d16e3882e82171266f6b455e83b4909acbe27b1838215-Update_User_Property_popup.png" align="center" width="65%" caption="Update User Property Popup" border={true} />


       It states that CleverTap assigns properties, such as active and expiring points, to each user linked to this wallet. It also states that the update may take a few hours.

    5. Click **Update User Property** to confirm.&#x20;

    \[Open Question: Confirm whether turning the setting on assigns properties to all existing users in the background, or only to users on their next wallet activity.]

    Once the wallet is edited, the user properties are updated each time that user's wallet changes. A user who has no wallet activity may not have wallet properties yet.

    ### Best Practices for Existing Wallets

    * Turn on the setting for the wallets that you segment on most. Only three wallets per account can write user properties.
    * Allow a few hours before you build a campaign that depends on the data. Then spot-check a few users.
  </Tab>
</Tabs>

# Use Properties in Segments, Campaigns, and Journeys

After CleverTap writes the properties to a profile, you can use them to create a segment, then use that segment as the audience for a campaign or a journey.

* **Wallet properties** are nested properties. Use them in the segment builder, in the places that support nested properties.

## Create Segment Using Reserved Custom User Properties

In the segment builder, add a user property condition and select `ct_loyalty_ledger`. For example, select `active_points` with _greater than_ `500`.

<Image src="https://files.readme.io/00e15dd1618516b83baf14a38f5feb09e54e8425adc059a2fbf5485f4a53ae0e-Create_Segment_Using_Custom_User_Property.png" align="center" caption="Create Segment Using Reserved Custom User Property&amp;#x20;" />

After the user has wallet activity, you can see the properties on the user's profile. Open the profile, go to the Profile tab, and click User properties. The following image shows the properties of wallet ID 5632.

<Image src="https://files.readme.io/069b0f6579858f3aa3a4f944e8cb44982d159beed33dbd1eb354750e0c932312-Screenshot_2026-12-20_at_1.38.07_PM.png" align="center" caption="View Reserved Custom Properties Captured for User Profile" border={true} />

## Use Segment in Campaign or Journey

Select the segment as the audience of a campaign, or use it in a journey. For example, the segment created in the section above can be selected in the Who section of a campaign or in the engagement node of a journey.

<Image src="https://files.readme.io/cf8d600a85f86beb2748d9ec7e625be0c6a3fa044a6a2d512102aa48c25b09b5-Use_Segment_in_Campaigns__Journeys.png" align="center" caption="Use Segment in Campaign or Journey" border={true} />

# Troubleshooting

The following table lists common problems and how to resolve them.

| Problem                                             | Cause                                                                                                                                                | Resolution                                                                                                                                                                                                                                                                                                                    |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A user has no wallet properties.                    | The user has not had wallet activity since you turned on the Update User Property setting, or the **Update User Property** setting is set to **No**. | Open _Setup Details_ for the wallet and check the setting. Then check _Transactions_ for activity of the user.                                                                                                                                                                                                                |
| The expiry date looks wrong or far from today.      | The user has no expiring points. CleverTap writes a placeholder date that is far from today, which is expected behavior.                             | Filter on `points_expiring_soon` greater than zero together with the date.<br /><br />For example, a "User B" who has no expiring points. A condition on `earliest_expiry_date` alone can still match User B, even though none of the points of User B expire. To resolve this, add `points_expiring_soon` greater than zero. |
| A user dropped out of a segment on credited points. | A reversal lowered `net_credited_points` below the threshold.                                                                                        | Use an event-triggered campaign if a user must stay qualified.                                                                                                                                                                                                                                                                |

# FAQs

## Can I Turn Off User Property Updates for a Wallet?

No. In this release, you cannot turn off the setting after you turn it on. You also cannot turn it on for a new wallet that you created with **No**. If you want to turn it back ON, contact your Customer Success Manager or Global Support Team. The CleverTap team will evaluate and take the possible steps.&#x20;

## Can I Edit These Properties from the SDK, an API, or an Import?

No. These are reserved custom user properties. Only Promotions writes them, so the values always match your wallet data.

# Overview

CleverTap writes reward data users earn, such as points in a Loyalty Wallet, to each user's profile as reserved custom user properties. You can use these properties in Segments, Campaigns, and Journeys. You cannot create, edit, or overwrite them through the API, SDK, dashboard, or CSV upload.

With user property updates, you can:

* Segment users by points balance. For example, users with 500 or more active points.
* Find users whose points are about to expire.
* Send campaigns and run journeys for these users, without sending the reward data from your app or backend.

CleverTap updates the following reward data.

| Reward Data    | User Property       | What It Holds                                                                                                                             |
| -------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Loyalty Wallet | `ct_loyalty_ledger` | Six values per wallet: active points, points expiring soon, earliest expiry date, and the net credited, net redeemed, and expired totals. |

For the full list of values, data types, and how they appear on a profile, refer to [Reserved Custom Properties for Promotions](doc:user-profiles). (@amrita: update the doc link.)

<Callout icon="far fa-circle-info" theme="info">
  ### Important

  Coupons, Partner Vouchers, and Custom Rewards are not updated to user properties. To target users based on these rewards, use the events that Promotions raises when a user receives or redeems them.
</Callout>

# Use Cases

The following table lists use cases for the Promo user properties. The thresholds are examples. Adjust them to fit your program.

| Industry             | Use Case                                                                    | Segment Condition                                                                                      | What You Can Send                                     |
| -------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| Fintech or Banking   | Drive spend among users with large balances.                                | `active_points` is greater than 500.                                                                   | An offer that encourages users to spend their points. |
| Fintech or Banking   | Retain users whose large balances are about to expire.                      | `points_expiring_soon` is greater than 500, and `earliest_expiry_date` is within the next seven days.  | A reminder to redeem before the points expire.        |
| E-commerce or Retail | Re-engage users who hold points but have not purchased in the last 30 days. | `active_points` is greater than zero, and the user has not done the _Charged_ event in that period.    | A cart activation message that mentions their points. |
| Food Delivery        | Remind users to redeem points before they expire.                           | `points_expiring_soon` is greater than zero, and `earliest_expiry_date` is within the next seven days. | A timely redemption reminder.                         |
| Gaming               | Promote redemption among users who earn more than they redeem.              | `net_credited_points` is high, and `net_redeemed_points` is low.                                       | A message about what the points can unlock.           |

# Prerequisites

Before you use user property updates, ensure that:

* Your account has the Promo add-on. CleverTap reserves the wallet user property for every account with the add-on, even before any user has a value.
* For wallet data, your account has user property updates enabled. This feature is in Private Beta. To get access, contact your Customer Success Manager.
* For wallet nested user property, ensure that the nested user property feature is enabled for your account.

<Callout icon="📘" theme="info">
  ### Limits for User Property Updates

  * Up to three wallets per account can have user property updates turned on.
  * The wallet property counts toward the 256 custom user property limit.
  * In the case of nested user proerty for Wallet, it counts towards 1 out of 5 root keys limit.
</Callout>

# Enable User Property Updates

The following table summarizes how to enable updates to user properties for each type of reward data.

| Reward Data    | How to Enable                                                                                                                                    | Can You Turn It Off?                              |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------- |
| Loyalty Wallet | Set the _Update user property_ to **Yes** for each wallet when you create the wallet, or, for a wallet created earlier, from its _Overview_ tab. | No. After you turn it on, you cannot turn it off. |

## Loyalty Wallet

You turn on user property updates for one wallet at a time. The steps depend on whether you are creating a new wallet or using one you created earlier.

<Tabs>
  <Tab title="New Wallet">
    The setting appears in the first step of wallet creation.

    To turn on user property updates for a new wallet, perform the following steps:

    1. Go to **Promotions** from the CleverTap dashboard.

    2. Click **Rewards** and select **Loyalty Wallets**.

    3. Click **Create Loyalty Wallet**. The _Wallet setup_ step opens.

    4. Configure the Loyalty Wallet and, under _User property_, set **Update user property** to **Yes**. For more information, refer to [Create Loyalty Wallet](doc:create-loyalty-wallet).
       <Callout icon="🚧" theme="warn">
         #### You Cannot Change Setting Later

         Select **Yes** or **No** before you create the wallet. After you save the wallet, you cannot change the setting from the wallet form. If you select **No**, you cannot turn on user property updates for that wallet in this release.
       </Callout>

    5. Click **Create** to save the wallet.

    After you save the wallet, CleverTap writes its properties to the user profile. It does so on the first wallet activity of that user. For example, the app credits points to User A. User A's profile then shows the six user property values for the wallet.

    ### Best Practices for New Wallets

    * Decide before you create the wallet. If you may want to segment users by points, select **Yes**.
    * Count your wallets first. Only three wallets per account can write user properties. Turn on the setting for the wallets you need to segment, and leave it off for the rest.
  </Tab>

  <Tab title="Existing Wallet">
    \Wallets created before this feature launched do not write user properties. You can enable user property updates once from the _wallet's Overview_ tab. This option is available only for active wallets.

    <Callout icon="🚧" theme="warn">
      ### Can Turn it On Only Once

      After you confirm, the setting stays on. You cannot turn it off.
    </Callout>

    To turn on user property updates for an existing wallet, perform the following steps:

    1. Go to **Promotions** from the CleverTap dashboard.

    2. Click **Rewards** and select **Loyalty Wallets**.

    3. Open the wallet. For example, _Diamond Wallet_. The _Overview_ tab opens. When the setting is off, a banner titled **User property assignment not set** appears at the top of the page.

    4. Under _Setup Details_, click **Update User Properties.&#x20;**&#x54;he _Update User Property_ dialog opens.&#x20;

       <Image src="https://files.readme.io/b28324203cf2183a4b1d16e3882e82171266f6b455e83b4909acbe27b1838215-Update_User_Property_popup.png" align="center" width="65%" caption="Update User Property Popup" border={true} />


       It states that CleverTap assigns properties, such as active and expiring points, to each user linked to this wallet. It also states that the update may take a few hours.

    5. Click **Update User Property** to confirm.&#x20;

    \[Open Question: Confirm whether turning the setting on assigns properties to all existing users in the background, or only to users on their next wallet activity.]

    Once the wallet is edited, the user properties are updated each time that user's wallet changes. A user who has no wallet activity may not have wallet properties yet.

    ### Best Practices for Existing Wallets

    * Turn on the setting for the wallets that you segment on most. Only three wallets per account can write user properties.
    * Allow a few hours before you build a campaign that depends on the data. Then spot-check a few users.
  </Tab>
</Tabs>

# Use Properties in Segments, Campaigns, and Journeys

After CleverTap writes the properties to a profile, you can use them to create a segment, then use that segment as the audience for a campaign or a journey.

* **Wallet properties** are nested properties. Use them in the segment builder, in the places that support nested properties.

## Create Segment Using Reserved Custom User Properties

In the segment builder, add a user property condition and select `ct_loyalty_ledger`. For example, select `active_points` with _greater than_ `500`.

<Image src="https://files.readme.io/00e15dd1618516b83baf14a38f5feb09e54e8425adc059a2fbf5485f4a53ae0e-Create_Segment_Using_Custom_User_Property.png" align="center" caption="Create Segment Using Reserved Custom User Property&amp;#x20;" />


After the user has wallet activity, you can see the properties on the user's profile. Open the profile, go to the Profile tab, and click User properties. The following image shows the properties of wallet ID 5632.

<Image src="https://files.readme.io/069b0f6579858f3aa3a4f944e8cb44982d159beed33dbd1eb354750e0c932312-Screenshot_2026-12-20_at_1.38.07_PM.png" align="center" caption="View Reserved Custom Properties Captured for User Profile" border={true} />


## Use Segment in Campaign or Journey

Select the segment as the audience of a campaign, or use it in a journey. For example, the segment created in the section above can be selected in the Who section of a campaign or in the engagement node of a journey.

<Image src="https://files.readme.io/cf8d600a85f86beb2748d9ec7e625be0c6a3fa044a6a2d512102aa48c25b09b5-Use_Segment_in_Campaigns__Journeys.png" align="center" caption="Use Segment in Campaign or Journey" border={true} />


# Troubleshooting

The following table lists common problems and how to resolve them.

| Problem                                             | Likely Cause                                                                                                             | Resolution                                                                                                                                                                                                                                                                                                                    |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A user has no wallet properties.                    | The user has not had wallet activity since you turned on the setting, or the **Update User Property** setting is **No**. | Open _Setup Details_ for the wallet and check the setting. Then check _Transactions_ for activity of the user.                                                                                                                                                                                                                |
| The expiry date looks wrong or far from today.      | The user has no expiring points. CleverTap writes a placeholder date that is far from today, which is expected behavior. | Filter on `points_expiring_soon` greater than zero together with the date.<br /><br />For example, a "User B" who has no expiring points. A condition on `earliest_expiry_date` alone can still match User B, even though none of the points of User B expire. To resolve this, add `points_expiring_soon` greater than zero. |
| A user dropped out of a segment on credited points. | A reversal lowered `net_credited_points` below the threshold.                                                            | Use an event-triggered campaign if a user must stay qualified.                                                                                                                                                                                                                                                                |

# FAQs

## Can I Turn Off User Property Updates for a Wallet?

No. In this release, you cannot turn off the setting after you turn it on. You also cannot turn it on for a new wallet that you created with **No**. If you want to turn it back ON, contact your Customer Success Manager or Global Support Team. The CleverTap team will evaluate and take the possible steps.&#x20;

## Can I Edit These Properties from the SDK, an API, or an Import?

No. These are reserved custom user properties. Only Promotions writes them, so the values always match your wallet data.