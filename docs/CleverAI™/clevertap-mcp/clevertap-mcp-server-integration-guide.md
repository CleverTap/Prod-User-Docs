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

CleverTap MCP (Model Context Protocol) connects CleverTap directly to AI clients, including Anthropic Claude, ChatGPT, and Cursor. This guide helps you get the CleverTap MCP up and running in your preferred AI client so you can start interacting with your CleverTap account using natural language. For more information on MCP Tools, refer to [CleverTap Tools Reference](doc:clevertap-mcp).

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  MCP is currently in Beta. Starting 15 December 2026, MCP will be available only on Core, Pro, and Ultimate plans. If you’re on a different plan, contact your account manager to discuss your options for continued access.
</Callout>

# Supported AI Clients

The CleverTap MCP server is compatible with the following AI clients:

- Anthropic Claude (web, desktop, and mobile)
- ChatGPT
- Cursor

<Callout icon="📘" theme="info">
  ### **Access Limitations**

  MCP access requires CleverTap SSO login. RBAC authorization applies the same way it does on the CleverTap dashboard.
</Callout>

<Tabs>
  <Tab title="Anthropic Claude">
    # Integration Steps

    The following steps help you to integrate CleverTap MCP in Claude:

    1. [Add Custom Connector](doc:clevertap-mcp-server-integration-guide#add-custom-connector-1)
    2. [Connect the CleverTap MCP](doc:clevertap-mcp-server-integration-guide#connect-the-clevertap-mcp)
    3. [Enable in a Chat](doc:clevertap-mcp-server-integration-guide#enable-in-a-chat)
    4. [Verify the Connection](doc:clevertap-mcp-server-integration-guide#verify-the-connection)

    ## Add Custom Connector

    To add a custom connector manually in Claude, follow the steps:

    1. Open Claude > _Profile icon > Settings > Customize > Connectors._
    2. Click **+Add** to choose _Add custom connector_.
    3. Enter the connector details:
       - Name: `CleverTap`
       - URL: `https://<region>.mcp.clevertap.com/mcp`

         For information on region-wise URLs, refer to [Region-wise URLs](doc:clevertap-mcp-server-integration-guide#region-wise-urls).
    4. Click **Continue**. You will be prompted with the Authentication window.
    5. Verify the details and click **Add**.
    6. You will be redirected to the CleverTap dashboard for SSO login.
    7. Follow the prompts to complete sign-in. Once authenticated, your CleverTap MCP connector is ready to use.

    The following image shows the _Add custom connector&#x20;_&#x77;indo&#x77;_:_


    <Image src="https://files.readme.io/8afd38deaf7eb05163d7b0de7275af13d26336c8fa9f5a16b41e36039945a39f-image.png" align="center" width="70%" border={true} />


    ### Connect the CleverTap MCP

    The following steps explain how to connect the CleverTap MCP connector in Claude:

    1. Go to _Customize > Connectors > Browse Connectors_.
    2. Click **Connect** on CleverTap MCP.
    3. Click **Configure** after connecting. This shows the full list of tools and functionality available through the MCP.<br />The following image shows the _us1_ endpoint connector:


    <Image src="https://files.readme.io/e7dd99a6f0c9dd5256c92535514714cf6f19bd9636b5e9262ee86c381a9d384a-image.png" align="center" width="60% " border={true} />


    ## Enable in a Chat

    The following steps explain how to enable the CleverTap MCP connector within an active Claude chat session:

    1. Open a new chat in Claude to start a fresh conversation.
    2. Click the **+** icon at the bottom-left of the chat input. This opens the tools/connectors menu.
    3. Click **Connectors**. A menu appears.
    4. In the menu, locate CleverTap MCP and check its toggle:

    - If it is already ON, no action is needed.
    - If it is OFF, click the toggle to turn it ON.

    The following image shows the chat screen connector with the CleverTap MCP toggle enabled:


    <Image src="https://files.readme.io/2949e48ee48641a7b9f03bb0208c7db1da945e93b808909199a1aa63f8ae51bc-image.png" align="center" width="65%" caption="Enable Connector in Chat" border={true} />


    ## Verify the Connection

    Once the connector is enabled, run the following test query in the chat:

    **Test Prompt:** What projects are included in my account on CleverTap?

    **Expected Response:** Claude replies with your CleverTap account email and a list of projects grouped by region.

    The following image shows Claude's response with CleverTap projects listed:


    <Image src="https://files.readme.io/7da532fe9ad64ebdd1c9129dadaefb001656a2c17a9ae248de1b79d09b04d510-image.png" alt="Claude's response to the test prompt, showing it used the CleverTap MCP integration and listing the account's projects grouped by region, starting with the US region." align="center" width="65% " caption="Verify Connection" border={true} />


    <Callout icon="📘" theme="info">
      ### Note

      Once connected via web or desktop, CleverTap MCP is automatically available on the Claude mobile app. No separate mobile setup is required.
    </Callout>
  </Tab>

  <Tab title="ChatGPT">
    # Integration Steps

    The following steps help you to integrate CleverTap MCP in ChatGPT:

    1. [Add Custom Connector](doc:clevertap-mcp-server-integration-guide#add-custom-connector-1)
    2. [Enable in a Chat](doc:clevertap-mcp-server-integration-guide#enable-in-a-chat-1)
    3. [Verify the Connection](doc:clevertap-mcp-server-integration-guide#verify-the-connection-1)

    ## Add Custom Connector

    To add CleverTap as a custom app in ChatGPT, follow the steps:

    1. Open _ChatGPT > Profile icon > Settings > Plugins_.
    2. Click Browse Director&#x79;_&#x20;> Add > Add custom MCP server.&#x20;_&#x54;his displays the custom app creation form.
    3. Fill in the app details:
       - **Name:** `CleverTap`
       - **Description:** `CleverTap MCP server for analytics and engagement`(optional)
       - **MCP URL:**`https://<region>.mcp.clevertap.com/mcp`

         For information on region-wise URLs, refer to [Region-wise URLs](doc:clevertap-mcp-server-integration-guide#region-wise-urls).
       - **Authentication:**`OAuth` (default)
    4. Click **Create as a Plugin**. A confirmation prompt appears.
    5. Click **Continue.**
    6. A connection window is displayed with the MCP Details. Verify and click **Connect**.
    7. You will be redirected to the CleverTap dashboard for SSO login.
    8. Follow the prompts to complete sign-in. Once authenticated, your CleverTap MCP connector is ready to use.

    The following image shows the Add Custom MCP Server window:


    <Image src="https://files.readme.io/32b98afd1cd0381252db18791969f918174c5a262ea6faab6708a7f00bbc9cd9-image.png" align="center" width="70%" caption="Add Custom MCP Server" border={true} />


    The following image shows the MCP connector details:


    <Image src="https://files.readme.io/e3327b39584ab1dc8a90395fbe5873c35a67bcc8b7a2b2f08ed8588cad9d35f2-image.png" align="center" caption="Verify MCP Connector Details" border={true} />


    ## Enable in a Chat

    The following steps explain how to enable the CleverTap MCP connector within an active ChatGPT chat session:

    1. Open a new chat in ChatGPT to start a fresh conversation.
    2. Click the **+** icon at the bottom-left of the chat input. This opens the tools/connectors menu.
    3. Click **More**.
    4. Select _CleverTap_ from the submenu. CleverTap appears as a listed connector.
    5. Click **CleverTap** to enable it. The CleverTap icon appears in the chat input bar alongside the **+** icon.

    The following image shows the view after enabling the CleverTap connector:


    <Image src="https://files.readme.io/32a8a8f4f1f27c73020806fdcf34f98b184f3bb231ee9ccf5693d61494c38518-image.png" align="center" caption="CleverTap Plugin in Chat" border={true} />


    Once enabled, you can see the CleverTap icon appear in the chat input bar alongside the + icon.


    <Image src="https://files.readme.io/ab4869ee1e74a87ca52847c4e0d6e530242a4d83e347be722ec06d46fe6805ad-image.png" align="center" caption="Plugin Enabled" border={true} />


    ## Verify the Connection

    Once CleverTap is active in the chat, run the following test query:

    **Test Prompt:** What are the projects on CleverTap that my account is currently part of?

    **Expected Response:** ChatGPT displays a "Called tool" indicator and replies with your CleverTap projects grouped by region (US, Singapore, Europe, and so on).

    The following image shows ChatGPT's response with CleverTap accounts listed:


    <Image src="https://files.readme.io/2d0df97bef7d9730449ac4714f028d6a6d8d80db60bceb1f2d722eb024d1f2ce-image.png" alt="ChatGPT's response to the test prompt, showing a &quot;Called tool&quot; indicator and listing the account's CleverTap projects grouped by region, including US, Singapore, and Europe." align="center" width="60% " caption="Verify Connection" border={true} />

  </Tab>

  <Tab title="Cursor">
    # Integration Steps

    The following steps help you to integrate CleverTap MCP in Cursor:

    1. [Add the CleverTap MCP Server](doc:clevertap-mcp-server-integration-guide#add-the-clevertap-mcp-server)
    2. [Connect and Authenticate](doc:clevertap-mcp-server-integration-guide#connect-and-authenticate)
    3. [Confirm the Tools Availability](doc:clevertap-mcp-server-integration-guide#confirm-the-tools-availability)
    4. [Run a Test Query](doc:clevertap-mcp-server-integration-guide#run-a-test-query)

    ## Add the CleverTap MCP Server

    To add the CleverTap MCP server manually in Cursor, follow the steps:

    1. Open _Cursor > Cursor Settings > Tools & MCPs_.
    2. Under _Installed MCP Servers_, click **Add Custom MCP**. This opens `mcp.json`.
    3. Add the following entry to `mcp.json`.

    The following is a sample entry:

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

    1. In _Tools & MCPs_, locate CleverTap under _Installed MCP Servers_. It shows a "Needs authentication" status.
    2. Click **Connect**.
    3. Complete the CleverTap login and authorization in the browser window that opens.

    Once connected, CleverTap shows as active, with a Logout option, a green toggle, and a live tool count, for example, 24 tools, 2 prompts, 3 resources enabled.

    ## Confirm the Tools Availability

    Click the tool count dropdown, or **Show more**, next to CleverTap to expand and view the full list of available tools.

    The following image shows the expanded list of CleverTap MCP tools available in Cursor:


    <Image src="https://files.readme.io/d9fa82973163530f737769f0026f7bbe3582fc3289fd22927ed0afa4cdc62a65-image.png" align="center" caption="Available CleverTap MCP tools" border={true} />


    ## Run a Test Query

    In a Cursor chat or agent session, run the following test query:

    **Test Prompt:** What are the projects on CleverTap that my account is currently part of?

    **Expected Response:** Cursor calls the CleverTap tool and replies with your CleverTap account email and a list of projects grouped by region.
  </Tab>
</Tabs>

# Region-wise URLs

Refer to the following table to identify the MCP server URL for your account's region:

| Region            | MCP URL                                                                  |
| ----------------- | ------------------------------------------------------------------------ |
| Europe            | [https://eu1.mcp.clevertap.com/mcp](https://eu1.mcp.clevertap.com/mcp)   |
| India             | [https://in1.mcp.clevertap.com/mcp](https://in1.mcp.clevertap.com/mcp)   |
| United States     | [https://us1.mcp.clevertap.com/mcp](https://us1.mcp.clevertap.com/mcp)   |
| Singapore         | [https://sg1.mcp.clevertap.com/mcp](https://sg1.mcp.clevertap.com/mcp)   |
| Indonesia         | [https://aps3.mcp.clevertap.com/mcp](https://aps3.mcp.clevertap.com/mcp) |
| Middle East (UAE) | [https://mec1.mcp.clevertap.com/mcp](https://mec1.mcp.clevertap.com/mcp) |

# FAQs

### What is MCP?

MCP (Model Context Protocol) is an open standard that enables AI assistants, such as Claude, to connect directly to external tools and data sources. Instead of copying and pasting data into a chat, MCP lets Claude securely fetch live data from a platform such as CleverTap and act on it in real time, all within the same conversation.

### Does enabling the connector in Settings automatically activate it in every chat?

No. You need to turn it on per chat. Click the **+** icon in the chat input, open Connectors, and toggle CleverTap ON for each new session.

### Is it possible to work with multiple CleverTap projects in one chat session?

Yes. Claude can list all projects linked to your account and switch context between them within the same session when you specify the project or region by name.

<br />