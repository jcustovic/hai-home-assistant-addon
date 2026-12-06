# HAI - Your home AI Agent

Chat with your Home Assistant in plain language, typed or by voice. HAI runs here, on your own Home
Assistant, talks to your home locally, and uses an AI model through your provider's service.

## Before you start

- A **ha-mcp** server for this Home Assistant (the *Home Assistant MCP Server* add-on or custom component).
  It holds your Home Assistant access; this add-on never sees your Home Assistant token. Version 9.3.0 or newer
  is recommended: with an older one a diagnostic reading (a router's CPU temperature) can be listed with a room's
  sensors.
- An **enrollment code** and an **address** from your provider.

## First start

1. Start the add-on, then choose **Open Web UI** (or the *HAI* entry in the sidebar).
2. Enter your provider's address, the address of your ha-mcp, and the enrollment code. Press **Connect**.
   For the ha-mcp add-on, copy the line *MCP Server URL* from its **Log** tab and put your Home Assistant's address
   in place of `<home-assistant-ip>`. If ha-mcp moves or is reinstalled later, change the address under **Account →
   Home Assistant (ha-mcp)**; no new code is needed.
3. The page shows a **chat password once**. You don't need it inside Home Assistant (you are already logged
   in there), only for the direct address on port 8099 and for the integration below. Lost it? Open the page in
   Home Assistant → **Account** → **Reset chat password**: you get a new one, the old one stops working, and
   nothing else changes.

Then try *"Is the kitchen light on?"*

## Use it from Assist (text or voice)

Install the **HAI - Your home AI Agent** integration and restart Home Assistant. Once this add-on is set up and
running, **Settings → Devices & services** shows it as **Discovered**: press **Add**, and that is all (this add-on
gives Home Assistant its address and chat password, and updates them after a password reset). Then choose it as
the conversation agent of a voice assistant.

To add it by hand instead: install the integration ([open it in HACS](https://my.home-assistant.io/redirect/marketplace_repository/?owner=jcustovic&repository=hai-home-assistant-integration&category=integration); repository `jcustovic/hai-home-assistant-integration`), restart Home Assistant,
add it ([set it up](https://my.home-assistant.io/redirect/config_flow_start/?domain=hai_agent), or *Settings → Devices & services*), enter the address `http://<your Home Assistant address>:8099` and the chat password, and choose
it as the conversation agent of a voice assistant. Leave Home Assistant's own "Control Home Assistant" off, and
turn off "Prefer handling commands locally" if every command should go through HAI's safety checks.

**From an automation:** the integration also adds a second agent, **HAI - Your home AI Agent Read only**. An automation
can call it with `conversation.process`, keep the answer, and branch on it (for example "should we close the window?
Answer only true or false"). It only looks and answers: it cannot change anything. If the message names the automation,
it may read that automation's latest run. See the onboarding guide of the project for an example.

## Pictures from your cameras

Ask for one in the chat page, the PWA or Telegram: *"show me the garden camera"*. HAI takes one snapshot and shows it under the answer; the AI model never sees it and nothing is kept. Switch it off under **Account → Settings**, or for one camera under **Home** (on the camera). Assist shows text only, so ask there for the picture in one of the other places.

## Your data

Settings, the model of your home, chat history and usage are stored in this add-on's data folder and are
included in Home Assistant backups (the add-on is stopped for a moment while the backup is taken).
**Uninstalling the add-on deletes this data.** To start over, use *Re-enroll* in the page header.

## Support access, Alexa, Telegram and the PWA

The add-on keeps one outbound connection to your provider (HAI Control). Through it your provider's support can use the add-on's page **for a limited time, only when you ask them to and they open it**: while it is open a notice at the top of every page says so and has a button to end it, and **Account → Connection → Allow support access** switches it off for good. The same connection carries the optional Alexa skill (**Account → Alexa, Telegram & PWA** shows a code to link your Alexa account); sensitive actions such as unlocking are never done by voice. It also carries the optional Telegram bot (the same page shows a link that connects a Telegram chat); there a sensitive action is asked with a Yes and a No button first. And it carries the optional PWA, an installable chat page for your phone: **Account → Alexa, Telegram & PWA → PWA** shows a code and an address to open **on your phone** (in Safari on an iPhone), add to the home screen and link there. It takes typed or spoken messages and can read answers aloud, using your phone's own speech (the phone's recogniser may send audio to its maker; HAI never receives audio); a sensitive action is asked with Yes and No buttons first.

## Network

The add-on only makes outbound connections (to your provider, and to your ha-mcp). Port 8099 is open on
your own network for the page and for the Home Assistant integration; nothing needs to be opened on your router.
