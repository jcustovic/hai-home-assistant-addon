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

**HAI's status as sensors:** the integration also shows, on the **HAI** device, whether HAI is connected to your provider and can reach Home Assistant, your budget (in HAI credits), the chat model and today's commands; with Builder (PRO) enabled, a **HAI Builder (PRO)** device shows its budget, jobs and the drafts waiting for your approval. Read only; use them on a dashboard or in an automation.

## Lists, trends and updates

*"Add milk to the shopping list"*, *"what's on my to-do list?"*, *"mark the milk done"*: HAI reads and changes the to-do lists you already have in Home Assistant; it never creates one, and **removing an item asks you first**. *"How warm was the living room last month, week by week?"* reads Home Assistant's long-term statistics. *"Are there any updates?"* lists what Home Assistant has waiting; HAI cannot install updates.

## Pictures from your cameras

Ask for one in the chat page, the PWA or Telegram: *"show me the garden camera"*. HAI takes one snapshot and shows it under the answer; the AI model never sees it. The picture is kept on your own device (in the add-on's data for this page, and on your phone for the PWA) so it is still there when you reopen the chat; it is removed when you delete the conversation. Your provider never stores it. Switch it off under **Account → Settings**, or for one camera under **Home** (on the camera). Assist shows only words: there HAI says which camera it took and that the picture is on this page, under **History**.

## What the AI knows about your home

Every new chat starts with a summary made on your device from what it knows: your rooms by floor with the things you control in each, what each room measures and detects, your people, cameras, energy meters and the facts you share. Under **Home → What the AI knows** you see exactly what it is, and choose its size with a slider (up to 3,000 words; 1,200 by default) and a **Regenerate** button. A bigger summary describes more of your home and costs more with every message, because it is sent with each one; a home that needs fewer words uses fewer. What does not fit is added to the messages it is about, and the AI looks up anything else.

## Your own AI model (advanced)

Instead of the model your provider gives you, HAI can use **a model you run yourself** (a local LLM) or your own account with an AI company. It is under **Account → Settings → Your own model**. This is for people who are comfortable running a model server; **there is no guarantee about the quality of the answers**, and a small model may misunderstand, be slow or fail to use the home's tools. Your provider's model stays the easy choice.

**What your model must offer.** HAI speaks one interface to every model, and yours has to speak it too:

1. **An OpenAI-compatible chat API.** You enter the *base address*; HAI calls `POST <address>/chat/completions` on it. Usual addresses (change the host to the machine that runs it, and use that machine's network address, not `localhost`, unless it runs inside this very container):
   - Ollama: `http://<host>:11434/v1`
   - LM Studio: `http://<host>:1234/v1` (turn on *Serve on local network*)
   - vLLM and llama.cpp's `llama-server`: `http://<host>:8000/v1`, or `:8080/v1` for `llama-server`
   - your own cloud account: the address the company gives for its OpenAI-compatible API, with your key
2. **Tool calling** (the OpenAI `tools` field, and `tool_calls` in the answer). The assistant switches and reads things only through tools, so a model that does not support them cannot work. Choose a model that says it supports tools or function calling.
3. **A context window of at least 16,000 tokens.** One of HAI's requests is about 15,000 tokens. **Ollama's default is 4,096 and cuts the start of a request off without an error**: set `OLLAMA_CONTEXT_LENGTH=16384` (or `num_ctx` in a Modelfile) and restart it. In LM Studio raise *Context Length* when you load the model.
4. **The `usage` field** (token counts) in the answer. Streaming is used when the server offers it, otherwise the whole answer is read at once.
5. **The model name** exactly as your server lists it (for Ollama, as `ollama list` shows it, for example `qwen3:14b`), and an **API key** only if your server asks for one. Plain `http://` is fine on your home network.

**Try it first.** Fill in the address, the model and, if needed, the key, and press **Test**. It sends three small requests with made-up text (nothing about your home): does it answer in the expected format, does it call a tool, and is the context large enough. It says in plain words what is wrong and how to fix it. A large model on a modest machine can need a minute or more, the first time while it loads. Then switch **Use my own model** on; it applies from the next message.

**What changes while it is on**
- Every model call (chat, AI suggestions and the translation of names) goes to your model. Nothing is sent to your provider's AI service.
- **The Builder** (only if your provider enabled it) always uses your provider's Builder model for now, whatever you choose here. Using your own model there may come later.
- There is no budget, no cap and no cost on the page, only token counts.
- Your provider (HAI Control) is told only that you use your own model, nothing else: the address, key and model name stay in this add-on's data folder.
- **Safety stays in HAI's code, not in the model.** A weak model cannot unlock a door, open the garage or switch on a hob without your Yes.
- If it is switched off, too slow or unreachable, the assistant says so plainly. Alexa answers within a few seconds, so a slow local model will often make Alexa say it is still working; ask "what happened" afterwards.

Where to read more: the **Test** result, the ⓘ next to *Your own model* on that page, and this section.

## Your data

Settings, the model of your home, chat history and usage are stored in this add-on's data folder and are
included in Home Assistant backups (the add-on is stopped for a moment while the backup is taken).
**Uninstalling the add-on deletes this data.** To start over, use *Re-enroll* in the page header.

## Support access, Alexa, Telegram and the PWA

The add-on keeps one outbound connection to your provider (HAI Control). Through it your provider's support can use the add-on's page **for a limited time, only when you ask them to and they open it**: while it is open a notice at the top of every page says so and has a button to end it, and **Account → Connection → Allow support access** switches it off for good. The same connection carries the optional Alexa skill (**Account → Alexa, Telegram & PWA** shows a code to link your Alexa account); sensitive actions such as unlocking are never done by voice. It also carries the optional Telegram bot (the same page shows a link that connects a Telegram chat); there a sensitive action is asked with a Yes and a No button first. And it carries the optional PWA, an installable chat page for your phone: **Account → Alexa, Telegram & PWA → PWA** shows a code and an address to open **on your phone** (in Safari on an iPhone), add to the home screen and link there. It takes typed or spoken messages and can read answers aloud, using your phone's own speech (the phone's recogniser may send audio to its maker; HAI never receives audio); a sensitive action is asked with Yes and No buttons first.

## Network

The add-on only makes outbound connections (to your provider, and to your ha-mcp). Port 8099 is open on
your own network for the page and for the Home Assistant integration; nothing needs to be opened on your router.
