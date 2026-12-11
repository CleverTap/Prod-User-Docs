---
title: Promo Campaign Operations
excerpt: >-
  Learn how to perform various operations like Search, Filter, or Action on
  status from the Campaign List page.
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

The Promo *Campaigns* list view lets you manage, organize, and locate Campaigns efficiently. It combines search, filters, and date selection tools. Use them to track Campaign performance, take action on Drafts or Running Campaigns, and review past efforts.

This document covers all the available operations and utilities to help you make the most of the Promo Campaigns dashboard.

This page explains each of these operations and what each status and action means.

## Search

Use the _Search by ID/Name_ bar to quickly find a Campaign. You can search by:

* Campaign ID
* Campaign name

<Image alt="Search by Campaign ID or Name" align="center" border={true} src="https://files.readme.io/315cb8a4a45d5c66d293a82cde96ce6c7d9125c7f579c587f316102227bea1bb-image.png">
  Search by Campaign ID or Name
</Image>

## Date Filter

Use the date picker in the top-right corner to filter Campaigns by a date range. The filter uses each Campaign's start time. This helps you review Campaign activity over time or during a specific promotional window.

The following image shows the date picker.

<Image alt="The date picker in the top-right corner of the Campaign List page" align="center" border={true} src="https://files.readme.io/bb2e4527d6328f2492221df5ef8093a2e87c4be8080a1bf3600ed4fc63bba498-image.png">
  Filter Campaigns by date range
</Image>

## Status and Actions

The **Status** of a Promo Campaign reflects its current stage in the Campaign lifecycle and determines which actions you can take. Properly managing Campaign statuses gives you control over reward distribution and Campaign performance.

The table below outlines each Promo Campaign's list status, its description, and the actions you can take.

| Status                | Description                                                                                   | Available Actions          |
| --------------------- | --------------------------------------------------------------------------------------------- | -------------------------- |
| **Draft**             | The Campaign is saved but not yet active or scheduled.                                        | Edit, Stop, Archive, Clone |
| **Scheduled**         | The Campaign is set to go live at a future date and time.                                     | Edit, Stop, Clone          |
| **Running**           | The Campaign is live and rewarding eligible users.                                            | Stop, Clone                |
| **Stopped**           | The Campaign was ended manually before it completed.                                          | Archive, Clone             |
| **Completed**         | The Campaign ended when it reached its configured end time.                                   | Archive, Clone             |
| **Awaiting Next Run** | The Campaign has finished its current run and is waiting for its next scheduled run to begin. | Edit, Stop, Clone          |

### Actions

To perform various actions on a Campaign, click the ![The ellipsis icon](https://files.readme.io/fd94389a260926d6a6b7d231dcac8b1b905b887e0007c452d4719f3934e03bf7-Ellipsis_Promo.png) icon associated with that row in the list. The available actions depend on the current Campaign status.

<Callout icon="🚧" theme="warn">
  #### Stop and Archive Cannot Be Undone

  Stopping a Campaign ends it permanently, and you cannot resume it. Archiving a Campaign permanently deletes it. Check that you have the right Campaign before you choose either action.
</Callout>

The following table describes what each action does.

| Action      | Effect                                                                                |
| ----------- | ------------------------------------------------------------------------------------- |
| **Edit**    | Opens the Campaign for modification. Available only in _Draft_ or _Scheduled_ states. |
| **Stop**    | Manually ends the Campaign permanently. It cannot be resumed once stopped.            |
| **Archive** | Permanently deletes a Campaign.                                                       |
| **Clone**   | Creates a copy of a Campaign. Available in all states.                                |

## Best Practices for Campaign Management

Follow these best practices to maintain Campaign quality, control, and consistency:

* **Use Drafts for Iteration**: Build Campaigns in *Draft* status, review them, and schedule them when they are final.
* **Monitor Status Regularly**: Check the status column on the Campaign List page to confirm your Campaigns are behaving as expected.