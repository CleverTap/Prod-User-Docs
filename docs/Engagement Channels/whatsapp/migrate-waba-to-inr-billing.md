---
title: Migrate WABA to INR Billing
excerpt: Learn how to migrate your WABA billed in USD to INR billing.
hidden: true
link:
  new_tab: false
metadata:
  description: Learn how to migrate your WABA billed in USD to INR billing.
---
# Overview

Meta now requires WhatsApp Business Accounts (WABAs) that belong to businesses in India to bill in Indian Rupees (INR). If your WABA bills in United States Dollars (USD), you must move it to INR billing.

> 🚧 Migration Deadline
>
> Migrate every WABA billed in USD to INR billing before December 31, 2026. From January 1, 2027, Meta stops delivering messages from WABAs that are still billed in another currency, and your WhatsApp Campaigns and Journeys stop reaching customers.

A WABA is the Meta account that holds your WhatsApp phone numbers, message templates, and billing details. A WABA bills in one currency only, and Meta does not let you change that currency on an existing WABA. Because copying templates takes a long time, CleverTap creates a new WABA billed in INR ahead of time and copies your templates and the Flows that they use into it. You then run the migration flow in CleverTap to move your phone numbers to the new WABA. Phone numbers stay on the original WABA until you do.

Meta mandates this change under its [billing localization for India](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing#billing-localization-for-india) program. The mandate applies to businesses whose Sold-To country in Meta Billing Hub is India. CleverTap is registered as a business in India, so the WABAs that you run through CleverTap fall under this mandate.&#x20;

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

Before you start, ensure that you have the following. Meta lets only an admin create the new WABA.

- A WABA billed in USD that is already set up in CleverTap
- Admin access to that WABA in Meta

The new WABA cannot send messages without a payment method. CleverTap adds the payment method to the new WABA automatically, so you do not need to add one yourself.

# Migrated Assets

CleverTap copies the assets that you use to send messages to the new WABA ahead of time and skips the ones that WhatsApp no longer supports. The following table lists what moves and what does not. You must handle anything that WhatsApp skips yourself.

| Asset                                                                                   | Migrated                                          |
| --------------------------------------------------------------------------------------- | ------------------------------------------------- |
| Message templates in any status: Approved, Pending, Disabled, Rejected, or Under Review | Yes                                               |
| Flows that a migrated template uses through a Flow button                               | Yes                                               |
| App installation, users, and permissions                                                | Yes                                               |
| Phone numbers                                                                           | Yes, when you run the migration flow in CleverTap |
| Templates in outdated formats                                                           | No                                                |
| Flows that no template uses                                                             | No                                                |
| Historical insights                                                                     | No. These stay on the original WABA.              |

> 🚧 Template Changes During Migration
>
> Do not create, edit, or delete templates until the migration completes. Meta locks the status and category of every template while the migration runs. Templates that you create on the original WABA after CleverTap copies them do not carry over to the new WABA. Template IDs on the new WABA also differ from the IDs on the original WABA.

# Exchange Rate for Billing

After the migration, you pay in INR, so CleverTap converts your usage charges from USD to INR. CleverTap uses the spot rate on the last day of the month, which is the market rate for exchanging USD for INR on that day. CleverTap takes this rate from [OANDA](https://www.oanda.com/). The same rate applies to all of your WABAs.

# Migrate a WABA

Copying templates takes a long time, so CleverTap has already created your new WABA billed in INR and copied your templates and Flows into it. The migration in CleverTap moves only your phone numbers from the original WABA to the new WABA, and it takes one confirmation. The steps below use a USD-billed WABA named Retail WABA as the running example. The name is an assumed example, so use the name of your own WABA.

<Callout icon="🚧" theme="warn">
  ### Migrate During Off Business Hours Only

  Run the migration only during off business hours. When the migration completes, the original USD WABA can no longer send messages, and until then the new WABA cannot send messages either. Migrating outside business hours keeps your Campaigns and Journeys from being interrupted.
</Callout>

The migration includes the following steps:

1. Go to *Settings > Channels > WhatsApp*.
2. Click the **WhatsApp Direct** tab.
3. In the row for Retail WABA, click the three-dot menu.
4. Click **Migrate WABA**.
5. Read the message in the **Migrate to WABA billed in INR?** dialog. The dialog confirms that the migration covers all phone numbers, templates, and associated Flows in the WABA, and that only outdated formats and unused Flows are skipped.
6. Click **Migrate**.

   [Placeholder: screenshot of the Migrate to WABA billed in INR? dialog]

7. Confirm that the *Migration started. This may take some time. Refresh Migration Status to check progress.* message appears.

The migration has now started, and the *Migration Status* of Retail WABA shows **In Progress**. Continue to the next section to follow its progress.

# Track Migration Status

The *Migration Status* column on the WABA list shows how far the migration has progressed. The list does not update by itself, so you refresh it to see the current status.

Refreshing the status includes the following steps:

1. Go to *Settings > Channels > WhatsApp*.
2. Click the **WhatsApp Direct** tab.
3. Click **Refresh Migration Status**.
4. Confirm that the *Status refreshed.* message appears.
5. Read the status in the *Migration Status* column of the WABA row.

The following table describes each status.

| Status | Meaning |
| --- | --- |
| Pending | The migration has not started for this WABA. |
| In Progress | CleverTap is moving your phone numbers to the new WABA. |
| Failed | The migration did not finish. See [Troubleshoot a Failed Migration](#troubleshoot-a-failed-migration). |
| Complete | Your phone numbers have moved to the new WABA, which is now the billing WABA. The migration is finished. |

# Verify the Migration

After the status shows **Complete**, check that your messaging works on the new WABA before you rely on it for a Campaign.

1. Open *Messaging Accounts* in Meta Business Suite.
2. Confirm that both the original USD WABA and the new INR WABA appear. Meta keeps the original WABA visible and does not delete it.
3. Confirm that your templates appear on the new WABA.
4. Send a test message from CleverTap through one of your migrated phone numbers.
5. Confirm that the message and its cost appear under the new WABA.

If the test message arrives and its cost shows in INR under the new WABA, the migration worked.

# Best Practices

The following practices reduce the risk of a failed or late migration:

- **Migrate early.** A failed attempt needs time to retry. Starting weeks before December 31, 2026 leaves room to fix problems.
- **Migrate during off business hours.** Sending stops on the original WABA when the migration completes, so a quiet period limits the effect on live Campaigns and Journeys.
- **Review templates in outdated formats first.** WhatsApp skips them, so decide beforehand which ones to recreate.
- **Recreate unused Flows only if you still need them.** WhatsApp does not copy a Flow that no template uses.

# Troubleshoot a Failed Migration

When the status shows **Failed**, the migration stopped before your phone numbers moved to the new WABA. To recover, follow these steps:

1. Click **Refresh Migration Status** to confirm the current status.
2. Check that you are an admin of the WABA in Meta.
3. Click **Migrate WABA** again to retry.&#x20;

If the status stays **Failed**, contact CleverTap support.

> 📘 Long Running Migrations
>
> A status of **In Progress** can last for some time. Keep refreshing the status. If it does not change for an extended period, contact CleverTap support.

# FAQs

## Is the migration mandatory?

Yes, for eligible businesses. Meta requires every WABA of a business whose Sold-To country is India to bill in INR by December 31, 2026.

## Do I have to move my phone numbers myself?

You move them by running the migration flow in CleverTap, as described in [Migrate a WABA](#migrate-a-waba). Phone numbers do not move automatically, so they stay on the original WABA until you run the flow.

## Does Meta delete the original WABA?

No. The original WABA stays visible in your Meta Business Suite, but it can no longer send messages after the migration completes.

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