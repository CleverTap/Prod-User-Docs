---
title: CleverTap MCP Server Integration Guide
excerpt: >-
  Learn how to connect and configure the CleverTap MCP server with your
  preferred AI client to interact with your CleverTap account using natural
  language.
deprecated: false
hidden: false
metadata:
  robots: index
---
# Overview

CleverTap MCP (Model Context Protocol) connects CleverTap directly to AI clients, including Anthropic Claude, ChatGPT, Cursor, and Databricks. With it, you ask questions about your CleverTap account in plain language from your AI client, instead of switching to the CleverTap Dashboard.

Use CleverTap MCP when you want to:

- Check campaign performance or segment counts while you're already working in Claude, ChatGPT, Cursor, or Databricks, without switching context.
- Pull live CleverTap data into a broader task your AI client is already helping with, for example, summarizing campaign results alongside other reports.
- Ask ad hoc questions about your account, such as which projects you have access to or how an event trend looks, without running a dashboard report first.

This guide helps you get the CleverTap MCP up and running in your preferred AI client. To learn what you can ask once it is connected, refer to [CleverTap MCP](doc:clevertap-mcp).

<Callout icon="📘" theme="info">
  ### Note

  MCP is currently in Beta. Starting January 15, 2027, MCP will be available only on Core, Pro, and Ultimate plans. If you're on a different plan, contact your CleverTap Customer Success Manager to discuss your options for continued access.
</Callout>

# Supported AI Clients

The CleverTap MCP server is compatible with the following AI clients:

- Anthropic Claude (web, desktop, and mobile)
- ChatGPT
- Cursor
- Databricks

<Callout icon="📘" theme="info">
  ### Access Limitations

  MCP access needs CleverTap single sign-on (SSO) login. Role-based access control (RBAC) applies the same way it does on the CleverTap Dashboard.
</Callout>

# Prerequisites

Before you start, make sure that you have the following:

- A CleverTap account on the Core, Pro, or Ultimate plan.
- Single sign-on (SSO) access to the CleverTap Dashboard.
- The region of your CleverTap account.
- An account with the AI client you want to connect.

# Region-wise URLs

Each CleverTap region has its own MCP server URL. In the steps that follow, replace `https://<region>.mcp.clevertap.com/mcp` with the URL for your account's region from this table:

| Region            | MCP URL                              |
| ----------------- | ------------------------------------ |
| Europe            | `https://eu1.mcp.clevertap.com/mcp`  |
| India             | `https://in1.mcp.clevertap.com/mcp`  |
| United States     | `https://us1.mcp.clevertap.com/mcp`  |
| Singapore         | `https://sg1.mcp.clevertap.com/mcp`  |
| Indonesia         | `https://aps3.mcp.clevertap.com/mcp` |
| Middle East (UAE) | `https://mec1.mcp.clevertap.com/mcp` |

<Tabs>
  <Tab title="Anthropic Claude">
    # Integration Steps

    The following steps help you integrate CleverTap MCP in Claude:

    1. [Add Custom Connector](doc:clevertap-mcp-server-integration-guide#add-custom-connector-1)
    2. [View the Available Tools](doc:clevertap-mcp-server-integration-guide#connect-the-clevertap-mcp)
    3. [Enable in a Chat](doc:clevertap-mcp-server-integration-guide#enable-in-a-chat)
    4. [Verify the Connection](doc:clevertap-mcp-server-integration-guide#verify-the-connection)

    ## Add Custom Connector

    To add a custom connector manually in Claude, follow these steps:

    1. Open Claude, then in the left navigation, click **Plugins -> Add custom connector**.
    2. From the _Add_ drop-down, click **Add custom connector**.
    3. Enter the connector details:
       - **Name:** `CleverTap`
       - **URL:** `https://<region>.mcp.clevertap.com/mcp`

         For information on region-wise URLs, refer to [Region-wise URLs](doc:clevertap-mcp-server-integration-guide#region-wise-urls).
    4. Click **Add**. Claude opens the CleverTap Dashboard for SSO login.
    5. Click **Connect.**
    6. Follow the prompts to complete sign-in. Once you authenticate, your CleverTap MCP connector is ready to use.

    The following image shows the _Add custom connector_ window:

    <Image src="https://files.readme.io/c990006a1f281179cc366eae0f4b6eface9100f05827f5faa324c7ba6eb89553-image.png" alt="Add custom connector window in Claude, with the Name field set to CleverTap and the URL field set to the CleverTap MCP server URL." align="center" width="65%" caption="Add Custom Connector" border={true} />


    The following image shows the _MCP Details_ window, where you verify the connection details before you connect:

    <Image src="https://files.readme.io/b53174219f645e52ebcf68d50a8ad1e3b0d5640fea62e4df64eccdd76cf68438-image.png" alt="The MCP Details window in Claude, showing the CleverTap connector's details and permissions before connecting." align="center" caption="Verify MCP Details" border={true} />


    ### View the Available Tools&#x20;

    The following steps explain how to view the available tools in Claude:

    1. In the left navigation, click **Plugins> Connectors > Browse Connectors**_._
    2. Select the _CleverTap MCP_. This shows the full list of tools and features available through the MCP.

    The following image shows the _CleverTap MCP plugin with the available tools:_

    <Image src="https://files.readme.io/f825088d7262d93420731b33b6d30e73cc30d0c474de2d134314f0a5deaa8b2f-image.png" alt="The CleverTap MCP plugin details in Claude, listing the tools and features available through the connector." align="center" caption="CleverTap MCP Plugin" border={true} />


    ## Enable in a Chat

    The following steps explain how to enable the CleverTap MCP connector in an active Claude chat:

    1. Open a new chat in Claude.
    2. Click the **+** icon at the bottom-left of the chat input. This opens the tools and connectors menu.
    3. Click **Plugins > Connectors > CleverTap MCP.**
    4. In the menu, find CleverTap MCP and check its toggle:
       - If the toggle is on, no action is needed.
       - If the toggle is off, click it to turn it on.

    The following image shows the chat screen with the CleverTap MCP toggle turned on:

    <Image src="https://files.readme.io/3910c8cc3db3d22076fc268166d9be44b928720308935232d71ae5782db86e3c-image.png" alt="The Claude chat screen with the Connectors menu open and the CleverTap MCP toggle turned on." align="center" caption="Enable in a Chat" border={true} />


    ## Verify the Connection

    Once the connector is enabled, run the following test query in the chat:

    **Test Prompt:** What projects are included in my account on CleverTap?

    **Expected Response:** Claude replies with your CleverTap account email and a list of projects grouped by region.

    The following image shows Claude's response with CleverTap projects listed:

    <Image src="https://files.readme.io/7da532fe9ad64ebdd1c9129dadaefb001656a2c17a9ae248de1b79d09b04d510-image.png" alt="Claude's response to the test prompt, showing it used the CleverTap MCP integration and listing the account's projects grouped by region, starting with the US region." align="center" width="65%" caption="Verify Connection" border={true} />


    <Callout icon="📘" theme="info">
      ### Note

      Once you connect on the web or desktop app, CleverTap MCP is automatically available on the Claude mobile app. No separate mobile setup is needed.
    </Callout>

    # Troubleshooting

    The following issues may arise when connecting CleverTap MCP to Claude:

    | Issue                                                                                | Cause                                                                                                     | Fix                                                                                                                                                                                                                                       |
    | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | Claude does not use CleverTap in a chat                                              | The connector is not turned on for the current chat.                                                      | Click the **+** icon in the chat input, open **Plugins > Connectors > CleverTap MCP**, and turn on the toggle. Repeat for each new chat.                                                                                                  |
    | Nothing happens after you click **Add**                                              | The sign-in window was blocked as a pop-up.                                                               | Allow pop-ups for Claude in your browser and click **Add** again.                                                                                                                                                                         |
    | The connection fails after you click **Cancel** on the CleverTap window              | The connection was not approved.                                                                          | Add the connector again and click **Connect** in the CleverTap window.                                                                                                                                                                    |
    | The connector connects, but Claude does not return your projects                     | The connector URL does not match your account's region, or your user does not have access to the account. | Compare the connector URL with the [Region-wise URLs](https://staging.docs.user.clevertap.net/docs/clevertap-mcp-server-integration-guide#region-wise-urls) table. If the URL is correct, ask your CleverTap admin to review your access. |
    | Claude can no longer access CleverTap after it worked earlier                        | Your sign-in expired.                                                                                     | Disconnect the CleverTap connector, reconnect it, and sign in again.                                                                                                                                                                      |
    | Claude replies that CleverTap MCP is available only on Core, Pro, and Ultimate plans | Your CleverTap account is on a different plan.                                                            | Contact your CleverTap Customer Success Manager to discuss your options.                                                                                                                                                                  |
  </Tab>

  <Tab title="ChatGPT">
    # Integration Steps

    The following steps help you integrate CleverTap MCP in ChatGPT:

    1. [Add the CleverTap Plugin](doc:clevertap-mcp-server-integration-guide#add-the-clevertap-plugin)
    2. [Enable in a Chat](doc:clevertap-mcp-server-integration-guide#enable-in-a-chat-1)
    3. [Verify the Connection](doc:clevertap-mcp-server-integration-guide#verify-the-connection-1)

    ## Add the CleverTap Plugin

    To add CleverTap as a plugin in ChatGPT, follow these steps:

    1. Open ChatGPT, and then click the **Profile icon > Settings > Plugins**.
    2. Click **Browse Directory > Add > Add custom MCP server**. The custom app creation form opens.
    3. Fill in the app details:
       - **Name:** `CleverTap`
       - **Description:** `CleverTap MCP server for analytics and engagement` (optional)
       - **MCP URL:** `https://<region>.mcp.clevertap.com/mcp`

         For information on region-wise URLs, refer to [Region-wise URLs](doc:clevertap-mcp-server-integration-guide#region-wise-urls).
       - **Authentication:** `OAuth` (default)
    4. Click **Create as a Plugin**. A confirmation prompt appears.
    5. Click **Continue**.
    6. In the connection window, verify the MCP details and click **Connect**.
    7. ChatGPT opens the CleverTap Dashboard for SSO login.
    8. Follow the prompts to complete sign-in. Once you authenticate, your CleverTap plugin is ready to use.

    The following image shows the _Add Custom MCP Server_ window:

    <Image src="https://files.readme.io/32b98afd1cd0381252db18791969f918174c5a262ea6faab6708a7f00bbc9cd9-image.png" alt="The Add Custom MCP Server window in ChatGPT, with the Name, Description, MCP URL, and Authentication fields filled in for CleverTap." align="center" width="70%" caption="Add Custom MCP Server" border={true} />


    The following image shows the plugin details:

    <Image src="https://files.readme.io/e3327b39584ab1dc8a90395fbe5873c35a67bcc8b7a2b2f08ed8588cad9d35f2-image.png" alt="The ChatGPT connection window showing the CleverTap MCP details, the requested permissions, and the Cancel and Connect buttons." align="center" caption="Verify Plugin Details" border={true} />


    ## Enable in a Chat

    The following steps explain how to enable the CleverTap plugin in an active ChatGPT chat:

    1. Open a new chat in ChatGPT.
    2. Click the **+** icon at the bottom-left of the chat input. This opens the tools and connectors menu.
    3. Click **More**.
    4. Select **CleverTap** from the submenu. CleverTap appears in the list of plugins.
    5. Click **CleverTap** to enable it. The CleverTap icon appears in the chat input bar next to the **+** icon.

    The following image shows the view after you enable the CleverTap plugin:

    <Image src="https://files.readme.io/32a8a8f4f1f27c73020806fdcf34f98b184f3bb231ee9ccf5693d61494c38518-image.png" alt="The ChatGPT chat input with the More submenu open and CleverTap listed as a plugin." align="center" caption="CleverTap Plugin in Chat" border={true} />


    The following image shows the CleverTap plugin enabled:

    <Image src="https://files.readme.io/ab4869ee1e74a87ca52847c4e0d6e530242a4d83e347be722ec06d46fe6805ad-image.png" alt="The ChatGPT chat input bar with the CleverTap icon shown next to the plus icon, confirming the plugin is enabled." align="center" caption="Plugin Enabled" border={true} />


    ## Verify the Connection

    Once CleverTap is active in the chat, run the following test query:

    **Test Prompt:** What are the projects on CleverTap that my account is currently part of?

    **Expected Response:** ChatGPT displays a "Called tool" indicator and replies with your CleverTap projects grouped by region (US, Singapore, Europe, and so on).

    The following image shows ChatGPT's response with CleverTap accounts listed:

    <Image src="https://files.readme.io/2d0df97bef7d9730449ac4714f028d6a6d8d80db60bceb1f2d722eb024d1f2ce-image.png" alt="ChatGPT's response to the test prompt, showing a &quot;Called tool&quot; indicator and listing the account's CleverTap projects grouped by region, including US, Singapore, and Europe." align="center" width="60%" caption="Verify Connection" border={true} />


    # Troubleshooting

    The following issues may arise when connecting CleverTap MCP to ChatGPT:

    | Issue                                                                                 | Cause                                                                                               | Fix                                                                                                                                                                                                                                 |
    | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | The CleverTap icon does not show in the chat input                                    | The plugin is not enabled in the current chat.                                                      | Click the **+** icon, click **More**, and select **CleverTap**. Repeat for each new chat.                                                                                                                                           |
    | Nothing happens after you click **Connect**                                           | The sign-in window was blocked as a pop-up.                                                         | Allow pop-ups for ChatGPT in your browser and click **Connect** again.                                                                                                                                                              |
    | The connection fails after you click **Cancel** on the CleverTap window               | The connection was not approved.                                                                    | Click **Connect** again and approve the connection in the CleverTap window.                                                                                                                                                         |
    | The plugin connects, but ChatGPT does not return your projects                        | The MCP URL does not match your account's region, or your user does not have access to the account. | Compare the MCP URL with the [Region-wise URLs](https://staging.docs.user.clevertap.net/docs/clevertap-mcp-server-integration-guide#region-wise-urls) table. If the URL is correct, ask your CleverTap admin to review your access. |
    | ChatGPT can no longer access CleverTap after it worked earlier                        | Your sign-in expired.                                                                               | Disconnect the CleverTap plugin, reconnect it, and sign in again.                                                                                                                                                                   |
    | ChatGPT replies that CleverTap MCP is available only on Core, Pro, and Ultimate plans | Your CleverTap account is on a different plan.                                                      | Contact your CleverTap Customer Success Manager to discuss your options.                                                                                                                                                            |
  </Tab>

  <Tab title="Cursor">
    # Integration Steps

    The following steps help you integrate CleverTap MCP in Cursor:

    1. [Add the CleverTap MCP Server](doc:clevertap-mcp-server-integration-guide#add-the-clevertap-mcp-server)
    2. [Connect and Authenticate](doc:clevertap-mcp-server-integration-guide#connect-and-authenticate)
    3. [Confirm the Tools Availability](doc:clevertap-mcp-server-integration-guide#confirm-the-tools-availability)
    4. [Run a Test Query](doc:clevertap-mcp-server-integration-guide#run-a-test-query)

    ## Add the CleverTap MCP Server

    To add the CleverTap MCP server manually in Cursor, follow these steps:

    1. Open Cursor, and then click **Cursor > Cursor Settings > Tools & MCPs**.
    2. Under _Installed MCP Servers_, click **Add Custom MCP**. This opens `mcp.json`.
    3. Add the following entry to `mcp.json`:

       ```json
       {
         "mcpServers": {
           "CleverTap": {
             "url": "https://<region>.mcp.clevertap.com/mcp"
           }
         }
       }
       ```

       For information on region-wise URLs, refer to [Region-wise URLs](doc:clevertap-mcp-server-integration-guide#region-wise-urls).
    4. Save the file and switch back to the _Cursor Settings_ tab.

    ## Connect and Authenticate

    The following steps explain how to connect and authenticate the CleverTap MCP server in Cursor:

    1. In _Tools & MCPs_, find CleverTap under _Installed MCP Servers_. It shows a "Needs authentication" status.
    2. Click **Connect**.
    3. Complete the CleverTap login and authorization in the browser window that opens.

    Once connected, CleverTap shows as active, with a Logout option and a green toggle. It also shows a live tool count, for example, 24 tools, 2 prompts, 3 resources enabled.

    ## Confirm the Tools Availability

    Click the tool count dropdown, or **Show more**, next to CleverTap to expand and view the full list of available tools.

    The following image shows the expanded list of CleverTap MCP tools available in Cursor:

    <Image src="https://files.readme.io/d9fa82973163530f737769f0026f7bbe3582fc3289fd22927ed0afa4cdc62a65-image.png" alt="The Cursor Tools &amp; MCPs settings with the CleverTap server expanded to show its list of available tools." align="center" caption="Available CleverTap MCP tools" border={true} />


    ## Run a Test Query

    In a Cursor chat or agent session, run the following test query:

    **Test Prompt:** What are the projects on CleverTap that my account is currently part of?

    **Expected Response:** Cursor calls the CleverTap tool and replies with your CleverTap account email and a list of projects grouped by region.

    # Troubleshooting

    The following issues may arise when connecting CleverTap MCP to Cursor:

    | Issue                                                                                | Cause                                                                                                                                                    | Fix                                                                                                                                                                                                                                                                          |
    | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | CleverTap does not appear under _Installed MCP Servers_                              | The JSON in `mcp.json` is invalid, or the file is not saved.                                                                                             | Check the entry against the sample in [Add the CleverTap MCP Server](https://staging.docs.user.clevertap.net/docs/clevertap-mcp-server-integration-guide#add-the-clevertap-mcp-server), fix any missing braces or commas, and save the file.                                 |
    | CleverTap shows "Needs authentication"                                               | You have not completed the CleverTap sign-in.                                                                                                            | Click **Connect**, then complete login and authorization in the browser window that opens.                                                                                                                                                                                   |
    | Nothing happens after you click **Connect**                                          | The browser window was blocked as a pop-up.                                                                                                              | Allow pop-ups in the browser that Cursor opens, then click **Connect** again.                                                                                                                                                                                                |
    | The connection fails after you click **Cancel** on the CleverTap window              | The connection was not approved.                                                                                                                         | Click **Connect** again and approve the connection in the CleverTap window.                                                                                                                                                                                                  |
    | The server connects, but Cursor does not return your projects                        | The URL in `mcp.json` still contains the `<region>` placeholder, does not match your account's region, or your user does not have access to the account. | Replace `<region>` with your region code and compare the URL with the [Region-wise URLs](https://staging.docs.user.clevertap.net/docs/clevertap-mcp-server-integration-guide#region-wise-urls) table. If the URL is correct, ask your CleverTap admin to review your access. |
    | Cursor can no longer access CleverTap after it worked earlier                        | Your sign-in expired.                                                                                                                                    | Click **Logout** next to CleverTap, click **Connect**, and sign in again.                                                                                                                                                                                                    |
    | Cursor replies that CleverTap MCP is available only on Core, Pro, and Ultimate plans | Your CleverTap account is on a different plan.                                                                                                           | Contact your CleverTap Customer Success Manager to discuss your options.                                                                                                                                                                                                     |
  </Tab>

  <Tab title="Databricks">
    # Integration Steps

    The following steps help you integrate CleverTap MCP in Databricks:

    1. [Register the CleverTap MCP Server](https://staging.docs.user.clevertap.net/docs/clevertap-mcp-server-integration-guide#register-the-clevertap-mcp-server)
    2. [Try in Playground](https://staging.docs.user.clevertap.net/docs/clevertap-mcp-server-integration-guide#try-in-playground)

    ## Prerequisites

    Before you connect, confirm the following:

    - A Databricks workspace where you can create an MCP service in a catalog and schema.
    - Single sign-on (SSO) access to the CleverTap Dashboard. Each Databricks user signs in to CleverTap with their own account; credentials are not shared.
    - The CleverTap MCP server URL for your region. For information on region-wise URLs, refer to [Region-wise URLs](https://staging.docs.user.clevertap.net/docs/clevertap-mcp-server-integration-guide#region-wise-urls).
    - Pop-ups are allowed for your Databricks workspace. The CleverTap sign-in opens in a new window.

    ## Register the CleverTap MCP Server

    The following steps explain how to register the CleverTap MCP server in Databricks:

    1. In the Databricks left navigation, click **AI Gateway**, select the **MCPs** tab, and click **+ MCP** at the top right.

    <Image src="https://files.readme.io/57057c0f661324805a4308d7d84b27fc8ce193d915a48ce6a2829d864497fdd7-image.png" align="center" caption="Add MCP" border={true} />


    2. Click **Connect an existing MCP server**.

    3) Enter the CleverTap MCP server URL `https://<region>.mcp.clevertap.com/mcp` and click **Check**.&#x20;

       For information on region-wise URLs, refer to [Region-wise URLs](https://staging.docs.user.clevertap.net/docs/clevertap-mcp-server-integration-guide#region-wise-urls).

    4) Set the catalog, schema, and service name:

       - **Catalog and schema:** Retain the default or browse to another.
       - **Service name:** Enter a name, for example, `clevertap_mcp_<region>`. You cannot change this name after creation.
       - **Authentication:** Retain the default, **OAuth (automatic, DCR)**.

       <Image src="https://files.readme.io/93905a8d67deb371b3c2d40c99240977be13103519ca6cfe86d6d2e288c489a5-image.png" align="center" caption="Create MCP Service" border={true} />


    5. Click **Sign in to us1.mcp.clevertap.com**. A new window opens. Log in to CleverTap if prompted, review the permissions, and click **Connect**.

    <Image src="https://files.readme.io/a1e2f8a3d633840c0b8de74a5dd3d1b5f15fb4f8696edc754782c26d0510ea49-image.png" align="center" caption="Sign in to CleverTap" border={true} />


    6. Under _Tools_, keep **All tools** selected, or pick specific tools, and then click **Create MCP Service**.

    <Callout icon="📘" theme="info">
      ### Note

      The _Tools_ section may briefly show an _Error POSTing to endpoint_ message at this point. **(@Afzal/ Sunil should we mention this?)** The message does not block anything. Databricks still creates the service and loads the tools on the next screen.
    </Callout>

    7. Once Databricks creates the service, the service page opens with the status **Active** and the CleverTap tools listed, for example, `list_my_accounts`, `select_account`, and `list_campaigns`.

       The _Get started_ section on the same page provides ready-made setup for Genie, cURL, Python, Claude Code, Cursor, and other clients.

    <Image src="https://files.readme.io/815d2a256d1099ad7d8b42a7022bc2b91cdc50ad68cbfe829db0819fd02665b3-image.png" align="center" caption="Get Started" border={true} />


    ## Try in Playground

    On the service page, click **Try in Playground**. Run the following test query:

    **Test Prompt:** List my CleverTap accounts.

    **Expected Response:** For example, Playground calls the CleverTap tool and replies with your CleverTap accounts.

    # Troubleshooting

    The following issues may arise when connecting CleverTap MCP to Databricks:

    | Issue                                                                                                                     | Cause                                                                                                                                      | Fix                                                                                                                          |
    | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
    | Tool list shows _OAuth token exchange failed_ with HTTP status 403 and `invalid_grant`_Unknown or invalid refresh token_. | The refresh token Databricks stored for your sign-in is no longer valid. This can happen after a connection sits unused for several weeks. | Click **Revoke credentials** on the service page and sign in again. Retrying does not help, since it resends the same token. |
    | Nothing happens after you click **Sign in**                                                                               | The sign-in window was blocked as a pop-up.                                                                                                | Allow pop-ups for the Databricks workspace and click **Sign in** again.                                                      |
  </Tab>
</Tabs>

# Next Steps

After you connect, see [CleverTap MCP](doc:clevertap-mcp) for the tools you can use and example prompts to try.

# FAQs

The following are the frequently asked questions:

### What is MCP?

MCP (Model Context Protocol) is an open standard that enables AI assistants, such as Claude, to connect directly to external tools and data sources. Instead of copying and pasting data into a chat, MCP lets Claude fetch live data from a platform such as CleverTap and act on it in real time, all within the same conversation.

### Does enabling the connector in Settings automatically activate it in every chat?

No. You need to turn it on per chat or session. For example, in Claude, ChatGPT, or Cursor, open the connectors or MCP menu and turn on the CleverTap toggle for each new chat. In Databricks, attach the CleverTap MCP service each time you start a new Playground or Genie session.

### Is it possible to work with multiple CleverTap accounts in one chat session?

Yes. Your AI client can list the accounts you can access in your connector's region and switch between them in the same session by specifying the account name or ID.

<br />

<br />