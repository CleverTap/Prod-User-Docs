---
title: Migrate WABA to INR Billing
excerpt: Learn how to migrate your WABA billed in USD to INR billing.
hidden: true
link:
  new_tab: false
metadata:
  description: Learn how to migrate your WABA billed in USD to INR billing.
---
<br />

# Overview

Meta now requires WhatsApp Business Accounts (WABAs) for businesses in India to bill in Indian Rupees (INR). If your WABA bills in United States Dollars (USD), you must move it to INR billing.

> 🚧 Migration Deadline
>
> Migrate every WABA billed in USD to INR billing before December 31, 2026. From January 1, 2027, Meta stops delivering messages from WABAs that are still billed in another currency, and your WhatsApp Campaigns and Journeys stop reaching customers.

A WABA is the Meta account that holds your WhatsApp phone numbers, message templates, and billing details. A WABA bills in one currency only, and Meta does not let you change that currency on an existing WABA. Meta creates it when the user starts the migration, and it copies your templates and the Flows they use into it. You then refresh the migration flow in CleverTap to move your phone numbers to the new WABA. Phone numbers stay on the original WABA until you do.

Meta mandates this change under its [billing localization program for India](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing#billing-localization-for-india). The mandate applies to businesses whose Sold-To country in Meta Billing Hub is India. CleverTap is registered as a business in India, so the WABAs that you run through CleverTap fall under this mandate.&#x20;

You start the migration from the *WhatsApp Direct* tab in CleverTap, so you do not need to call any Meta tools yourself. To learn how Meta runs the migration, see [Change Billing Currency](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/change-billing-currency) in the Meta documentation.

This document covers the following:
- [Prerequisites](#prerequisites)
- [Migrated Assets](#migrated-assets)
- [Exchange Rate for Billing](#exchange-rate-for-billing)
- [Migrate a WABA](#migrate-a-waba)
- [Track Migration Status](#track-migration-status)
- [Verify the Migration](#verify-the-migration)
- [Best Practices](#best-practices)
- [Troubleshoot a Failed Migration](#troubleshoot-a-failed-migration)
- [FAQs](#faqs)
- [Next Steps](#next-steps)

# Prerequisites

Before you start, ensure that you have the following. Meta only allows an admin to create the new WABA.

- A WABA billed in USD that is already set up in CleverTap
- Admin access to that WABA in Meta

# Migrated Assets

CleverTap copies the assets you use to send messages to the new WABA and skips the assets that no longer support it. The following table lists which moves do and do not. You must handle anything that WhatsApp skips yourself.

| Asset                                                                                   | Migrated                                          |
| --------------------------------------------------------------------------------------- | ------------------------------------------------- |
| Message templates in any status: Approved, Pending, Disabled, Rejected, or Under Review | Yes                                               |
| Flows that a migrated template uses through a Flow button                               | Yes                                               |
| Phone numbers                                                                           | Yes, when you run the migration flow in CleverTap |
| Templates in outdated formats                                                           | No                                                |
| Flows that no template uses                                                             | No                                                |
| Historical insights                                                                     | No. These stay on the original WABA.              |

<Callout icon="🚧" theme="warn">
  #### Template Changes During Migration

  Do not create, edit, or delete templates until the migration completes. Meta locks the status and category of every template while the migration runs. Templates that you create on the original WABA after CleverTap copies them do not carry over to the new WABA. Template IDs on the new WABA also differ from the IDs on the original WABA.
</Callout>

# Exchange Rate for Billing

After the migration, the currency on your CleverTap invoices does not change, as per your contract with CleverTap. For example, if CleverTap invoices you in USD, Meta now bills CleverTap in INR. CleverTap then converts that INR amount to USD using the [SPOT rate](https://www.oanda.com/currency-converter/en/?from=USD\&to=INR\&amount=1) on the last day of the month and issues your invoice for all your WABAs in USD.

# Migrate a WABA

The steps below use a USD-billed WABA named _Retail WABA_ as the running example. The name is an assumed example, so use the name of your own WABA.

<Callout icon="🚧" theme="warn">
  #### Migrate During Off Business Hours Only

  Run the migration only during off business hours. When the migration completes, the original USD WABA can no longer send messages, and until then the new WABA cannot send messages either. Migrating outside business hours keeps your Campaigns and Journeys from being interrupted.
</Callout>

The migration includes the following steps:

1. Go to _Settings > Channels > WhatsApp_.

2. Click the **WhatsApp Direct** tab.

3. In the row for _Retail WABA_, click the three-dot menu.

4. Click **Migrate WABA**.

   <HTMLBlock>{`
   <div
     style="
       position: relative;
       padding-bottom: 56.25%;
       height: 0;
       border-radius: 0;
       box-shadow: 0 15px 40px rgba(63,58,79,.3);
       overflow: hidden;
       min-width: 320px;">
     <iframe
       src="https://clevertap.portal.trainn.co/share/17uU3U7071inUOiwPXHu1w/embed?autoplay=false"
       frameborder="0"
       webkitallowfullscreen
       mozallowfullscreen
       allowfullscreen
       allow="autoplay; fullscreen"
       style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"></iframe>
   </div>
   `}</HTMLBlock>

   Read the message in the **Migrate to WABA billed in INR?** dialog. The dialog confirms that the migration covers all phone numbers, templates, and associated Flows in the WABA, and that only outdated formats and unused Flows are skipped.

5. Click **Migrate**. Confirm that the _Migration started. This may take some time. Refresh Migration Status to check progress._

The migration has now started, and the *Migration Status* of Retail WABA shows **In Progress**. Continue to the next section to follow its progress.

# Track Migration Status

The _Migration Status_ column on the WABA list shows how far the migration has progressed. The list does not update automatically, so you need to refresh it to see the current status.

Refreshing the status includes the following steps:

1. Go to _Settings > Channels > WhatsApp_.
2. Click the **WhatsApp Direct** tab.
3. Click **Refresh Migration Status**.
4. Confirm that the _Status refreshed._&#x20;
5. Read the status in the _Migration Status_ column of the WABA row.

The following table describes each status.

| Status         | Meaning                                                                                                  |
| -------------- | -------------------------------------------------------------------------------------------------------- |
| Pending        | The migration has not started for this WABA.                                                             |
| Preparing      | You started the update and Meta is preparing the new INR WABA.                                           |
| In Progress    | CleverTap is moving your phone numbers to the new WABA.                                                  |
| Failed         | The migration did not finish. See [Troubleshoot a Failed Migration](#troubleshoot-a-failed-migration).   |
| Complete       | Your phone numbers have moved to the new WABA, which is now the billing WABA. The migration is finished. |
| Not Applicable | The WABA is already billed in INR. No action required.                                                   |
| Dash (—)       | The currency has not been checked yet. Reload the page to check it again.                                |

# Verify the Migration

After the status shows **Complete**, verify that your messaging works on the new WABA before relying on it for a Campaign.

1. Open *Messaging Accounts* in Meta Business Suite.
2. Confirm that both the original USD WABA and the new INR WABA appear. Meta keeps the original WABA visible and does not delete it.
3. Confirm that your templates appear on the new WABA.
4. Send a test message from CleverTap through one of your migrated phone numbers.
5. Confirm that the message and its cost appear under the new WABA.

If the test message arrives and its cost shows in INR under the new WABA, the migration worked.

# Post Migration

- **Your phone numbers stay the same**. They now belong to the new INR WABA, keep their names and settings, and show INR as the billing currency.
- **The old WABA is kept for reference**. It stays in the list with a Deprecated tag. It is read-only and has no phone number, and you cannot edit its nickname or send test messages from it. You can still view and clone its templates.
- **Import your templates again**. Meta copies your templates to the new WABA, but you need to import them in Content Manager (Import templates from Meta) before you can choose them in new campaigns. Do this right after the update completes.
- **New numbers are added in INR**. When you add a new phone number with the CleverTap provider, the billing currency is set to INR and cannot be changed.

# Best Practices

The following practices reduce the risk of a failed or late migration:

- **Migrate early.** A failed attempt needs time to retry. Starting weeks before December 31, 2026 leaves room to fix problems.
- **Migrate during off-business hours.** Sending stops on the original WABA when the migration completes, so a quiet period limits the effect on live Campaigns and Journeys.
- **Review templates in outdated formats first.** WhatsApp skips them, so decide beforehand which ones to recreate.
- **Recreate unused Flows only if you still need them.** WhatsApp does not copy a Flow that no template uses.

# Troubleshoot Failed Migration

When the status shows **Failed**, the migration stopped before your phone numbers moved to the new WABA. To recover, follow these steps:

1. Click **Refresh Migration Status** to confirm the current status.
2. Check that you are an admin of the WABA in Meta.
3. Click **Migrate WABA** again to retry.&#x20;

If the status stays **Failed**, contact CleverTap support.

<Callout icon="📘" theme="info">
  #### Long Running Migrations

  A status of **In Progress** can last for some time. Keep refreshing the status. If it does not change for an extended period, contact CleverTap support.
</Callout>

# FAQs

### Is the migration mandatory?

Yes, for eligible businesses. Meta requires every WABA of a business whose Sold-To country is India to bill in INR by December 31, 2026.

### Do I have to move my phone numbers myself?

You move them by running the migration flow in CleverTap, as described in [Migrate a WABA](#migrate-a-waba). Phone numbers do not move automatically, so they stay on the original WABA until you run the flow.

### Does Meta delete the original WABA?

No. The original WABA stays visible in your Meta Business Suite, but it can no longer send messages after the migration completes.

### What do I do if the Migration Status shows FAILED?

The update did not finish, but you can restart it. Open the row's actions menu and choose Migrate phone numbers.

### Why does the Migration Status stay at Preparing or In Progress?

Meta may still be working on the update. Click Refresh Migration Status after a few minutes. If the status does not change for a couple of hours, contact CleverTap support.

### Why is Refresh Migration Status greyed out?

The button is greyed out in either of these cases:

- No update is running for that WABA.
- The status was refreshed in the last 30 seconds. CleverTap also refreshes the status when the page opens, so the button can stay greyed out for 30 seconds after the page loads.

### What if the WABA is shared with another CleverTap account?

Each account updates its own setup separately. If the other account has already started the update, wait for it to finish, then refresh the status on your account.

# Next Steps

After the migration completes, review the following pages:

- [Meta: Change Billing Currency](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/change-billing-currency)
- [Set Up WhatsApp](https://docs.clevertap.com/docs/setup-whatsapp)
- [WhatsApp Marketing Messages Lite API](https://docs.clevertap.com/docs/whatsapp-marketing-messages-lite-api)
- [Create a WhatsApp Message](https://docs.clevertap.com/docs/create-message-whatsapp)
- [WhatsApp Stats](https://docs.clevertap.com/docs/whatsapp-stats)
- [WhatsApp: Troubleshooting and FAQs](https://docs.clevertap.com/docs/whatsapp-faq)

<br />

<br />

<br />