---
title: Wallet Overview
excerpt: >-
  Learn how to monitor and analyze your loyalty wallet’s performance and
  transaction details.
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

The _Overview_ tab provides a comprehensive summary of a wallet’s points distribution and configuration details. It allows you to track issued, redeemed, expired, and removed points and make necessary adjustments, such as adjusting the points for a specific user, filtering the points balance for a duration, and editing a loyalty wallet or points names.

To view the _Overview_ of a wallet:

1. Go to _Promotions_ from the CleverTap dashboard.
2. Click **Rewards** and select **Loyalty Wallets** from the dropdown menu.
3. Click the desired wallet and view the following details:

<Image src="https://files.readme.io/944652f35fb76680a8f652c1795d70ffac87a437351ff31369715c36897795a8-Loyalty_Wallets.png" align="center" caption="Wallet Overview" border={true} />

## Summary

The _Summary_ section provides the current status of all the loyalty wallet points. Track the real-time status of the loyalty points available for users and those scheduled for future credit with the following key metrics:

* **Active Points:** Total points currently available for use.
* **Promised Points:** Points earned by customers but are yet to be credited to the Active bucket based on the points activation date.

### Points Breakdown

Analyze the distribution of loyalty points, including issued, expired, redeemed, and manually adjusted points in the following ways:

* **Issued Points:** Total points awarded to users within the selected date range through various sources, such as:
  * **Cashback Coupon**: Points credited when a cashback coupon is redeemed. For example, a user redeems a coupon called _SAVE50_ and earns 50 points.
  * **Promo Campaigns**: Points credited via marketing promotions. For example, a festival sale campaign credits 100 points to a user's wallet.
  * **Wallet Credit API**: Points credited via the Credit Wallet API. For example, an automated credit of 30 points triggered by a system workflow or a manual credit of 50 points by an admin using the API for customer support resolution.
  * **Manual Credit**: Points credited manually via the CleverTap dashboard. For example, an Admin credits 20 points to an irate customer through the CleverTap dashboard.
* **Expired Points:** Total points that were unused within their validity period.
* **Redeemed Points:** Total points debited via the Debit API.
* **Removed Points:** Points deducted or revoked due to manual adjustments made through the CleverTap Wallet dashboard. For example, if a customer was mistakenly credited with extra points, an Admin can manually remove those excess points from the wallet via the dashboard. These deducted points will be recorded as _Removed Points_.

<Callout icon="📘" theme="info">
  #### Ledger Balance Calculation

  The ledger balance is calculated with the following formula:<br />**Active Points** = Issued Points – (Redeemed Points + Removed Points + Expired Points)

  Where,<br />**Issued Points** = Points Rewarded via Campaign + Points Rewarded via API + Points Rewarded Manually via Dashboard
</Callout>

## Setup Details Section

This section provides the following information about the wallet configuration:

* **Created On:** Date when the loyalty wallet was created.
* **Created By:** Email of the user who created the wallet.
* **Loyalty Wallet Name:** The name of the wallet.
* **Loyalty Points Name:** The name of the points used in the wallet.
* **Update User Property:** Indicates whether the wallet updates user properties. The value is **Yes** or **No**.
* **Wallet ID:** Unique identifier for the loyalty wallet.
* **Rounding Rules:** Displays the rounding rule applied to points.
* **Points Expiry:** Indicates whether points expire and the applicable expiry policy.

<Image src="https://files.readme.io/46f6c0da479ced89c812bdb15b0c4441009530860a863c531ce3ec3f95801a9a-Setup_Details_-_Wallet.png" alt="Setup Details" align="center" caption="Setup Details" border={true} />

### Date Filter

You can adjust the date range using the date picker to analyze the distribution of points within a specific period.

<Image src="https://files.readme.io/f45a121e3f42bce85c863176ddb6ae59bc80f235d0eabc88d60e57bcad176e05-Date_Filter.png" align="center" caption="Calendar Widget" border={true} />

### Edit

Clicking _Edit_ allows you to modify wallet names and points.

<Image src="https://files.readme.io/1ce9b6c5936f663d61a552f2e3e6fff69a83f260c8298b41ac84038415b976e0-Edit_Loyatly_Wallet.gif" align="center" caption="Edit Loyalty Wallet and Points Name" border={true} />

### Update User Properties for Existing Wallet

If **Update User Property** is **No** for a wallet, you can turn it on from the _Overview_ tab. The _Overview_ tab shows a **User property assignment not set** banner at the top of the page. The **Update User Properties** button also appears next to **Update User Property** in the _Setup Details_ section. This action is available only for Active wallets.

To enable user property updates for the wallet, perform the following steps:

1. Click **Update User Properties** in the banner or in the _Setup Details_ section.
2. In the Update User Property dialog, click **Update User Property**.

   After you turn it on, CleverTap syncs the wallet's data points, such as active points and points expiring soon, to each user's profile in the `ct_loyalty_ledger` user property. CleverTap updates a user's properties based on the user's wallet activity. You can use these data points in segments, campaigns, and journeys.

   <Callout icon="📘" theme="info">
     #### Update User Property Setting

     Updating User Property for Loyalty Wallets feature is currently available in Private Beta. To access it, contact your Customer Success Manager.

     You can set **Update user property** only if it is enabled for your account. You can enable this option when you are create the wallet. You cannot change it from the dashboard afterward. To request a change, contact your Customer Success Manager.

     You can set **Update user property** to **Yes** for a maximum of three wallets per account.
   </Callout>

For the list of data points that CleverTap writes to user profiles, refer to [Reserved Custom User Properties for Promotions](doc:user-profiles#reserved-custom-user-properties-for-promotions).

# Transactions

The _Transactions_ page allows you to view and filter loyalty wallet transactions by parameters such as transaction type, source, and points range.

To view the list of all recorded transactions:

1. Go to _Loyalty Wallets_ and select the desired wallet.
2. Click the **Transactions** tab. The following transaction parameters appear to help you audit wallet activity and track how users earn or redeem points.

<Image align="center" border={true} caption="View Wallet Transactions" src="https://files.readme.io/7ca194070e2bb934aca1e64c92678dfb76bb9734aa5697dc71acdff97d18f0fb-image.png" />

> 📘 Transaction Display Limit
>
> The dashboard displays only the latest 500 transactions. However, if you are looking for a specific transaction beyond this limit, you can use the [Search](doc:wallet-operations#search) feature.

## Transactions Table

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Field
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Identity
      </td>

      <td>
        A unique identifier representing the user associated with the transaction. The identity value is clickable and redirects to the user details page in a new window, allowing quick access to user-specific information.
      </td>
    </tr>

    <tr>
      <td>
        Timestamp
      </td>

      <td>
        The date and time when the transaction was recorded.
      </td>
    </tr>

    <tr>
      <td>
        Source
      </td>

      <td>
        <p>The origin of the transaction. The following are valid sources:</p>

        <ul>
          <li>API</li>
          <li>Promo Campaigns</li>
          <li>Manual</li>
          <li>Cashback Coupon</li>
          <li>System</li>
        </ul>

        For more information, refer to [Source](doc:wallet-operations#source).
      </td>
    </tr>

    <tr>
      <td>
        Txn ID
      </td>

      <td>
        A unique transaction identifier for the wallet transaction.
      </td>
    </tr>

    <tr>
      <td>
        Description
      </td>

      <td>
        <p>A brief note about the transaction. The transaction descriptions are determined based on the following transaction types:</p>

        <ul>
          <li>**API Transactions (Credit/Debit)**: The description is determined by user input in the API payload.</li>
          <li>**Manual Adjustments (Dashboard)**: The description is set by the user while adjusting points.</li>
          <li>**System-Generated Transactions**: The following standard descriptions are automatically applied based on the transaction types:</li>

          <ul>
            <li>*Points earned from campaign*: Applied to credit transactions originating from promotional campaigns.</li>
            <li>*Points earned for redeeming \{Coupon Code} coupon*: Applied when users redeem cashback coupons.</li>
            <li>*Expired points*: Applied when loyalty points have expired.</li>
          </ul>
        </ul>
      </td>
    </tr>

    <tr>
      <td>
        Txn Type
      </td>

      <td>
        The transaction type, such as Credit, Debit, Scheduled, or Expired.
      </td>
    </tr>

    <tr>
      <td>
        Points
      </td>

      <td>
        The value credited, debited, or expired in the transaction.
      </td>
    </tr>
  </tbody>
</Table>