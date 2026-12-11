# HAI - Your home AI Agent

Talk to your Home Assistant in plain language, typed or spoken, in your own language. HAI runs here, on your own
Home Assistant, reaches your home locally through ha-mcp, and uses an AI model through your provider. It **asks you
first** before anything sensitive, and nothing changes in your home without a clear yes.

## Before you start

- **ha-mcp** for this Home Assistant (the *Home Assistant MCP Server* add-on or custom component); **9.3.0 or newer**
  is recommended (older ones lack the history and can mix diagnostics into a room's readings). It holds your Home
  Assistant access; HAI never sees your Home Assistant token.
- An **enrollment code** and an **address** from your provider.

## First start

1. Start the add-on and choose **Open Web UI** (or **HAI** in the sidebar).
2. Enter your provider's address, your ha-mcp address and the enrollment code, then press **Connect**. For the ha-mcp
   add-on, copy the *MCP Server URL* line from its **Log** tab and put your Home Assistant's address in place of
   `<home-assistant-ip>`.
3. The page shows a **chat password once**. Inside Home Assistant you never need it; keep it for the Assist
   integration added by hand and for the direct address on port 8099. Lost it? **Account → Reset chat password**.

Then ask: *"Is the kitchen light on?"*

## What you can ask

| Area | Examples |
|---|---|
| **Control** | *"Turn off the lights in the living room"* · *"Close all the blinds"* · *"Set the bedroom to 21 degrees"* · *"Close the living room blinds halfway"* · *"Pokreni usisavač"* |
| **Many at once** | *"How many lights are on?"* · *"Which windows are open in the house?"* · *"What's the average temperature?"* · *"Which room is the coldest?"* |
| **What's going on** | *"Which windows are open?"* · *"Who is home?"* · *"What's the temperature in the kids' room?"* |
| **The past, and why** | *"When was the front door last opened?"* · *"How long was the heating on today?"* · *"Why did the hall light come on?"* · *"Why didn't the garden watering run?"* |
| **Energy** | *"How much electricity did we use this month?"* · *"Which device used the most today?"* |
| **Trends** | *"How warm was the living room last month, week by week?"* · *"Average bathroom humidity since September"* |
| **Who is where** | *"Is Dora at work?"* · *"Who is at home?"* · *"Where is everyone?"* |
| **Weather and calendar** | *"Will it rain tomorrow?"* · *"What was the weather like yesterday?"* · *"What's on today?"* · *"When is the next rubbish collection?"* |
| **Lists** | *"Add milk and eggs to the shopping list"* · *"What's on my to-do list?"* · *"Mark the milk done"* · *"Remove eggs"* (asks first) |
| **Timers and messages** | *"Set a 10-minute timer and tell me on my phone"* · *"Remind me at 10pm to lock up"* · *"Send a notification to my phone: bins go out tomorrow"* |
| **Checks and reports** | *"Remind me in 10 minutes if the oven is still on"* · *"Every Monday at 9am tell me if the bins aren't out"* · *"In 20 seconds tell me who is home"* · *"Every day at 4pm tell me how much electricity we used"* |
| **Health** | *"Is anything broken?"* · *"Which batteries are low?"* · *"Are there any updates waiting?"* · *"Any errors in Home Assistant?"* · *"Why is Tuya not working?"* · *"Is my Zigbee OK?"* · *"When was my last backup?"* · *"Is Whisper installed?"* |
| **Cameras** | *"Show me the garden camera"* · *"Pokaži mi ulazna vrata"* |
| **Remember** | *"Remember that Anna is my wife"* · *"The office is the small room upstairs"* |

**It asks first** before unlocking, disarming an alarm, opening a garage, gate or door, switching anything that
sounds like a router, internet or power, disabling an automation, doing anything to a hob, oven or stove except
switching it off, sending a message to someone else, removing a list item, and switching **everything** in a room or
more than 20 things at once (it shows the list). On the page, in the PWA and in
Telegram you press **Yes** or **No**; in Assist you say *"yes"* (or *"da"*, *"ja"*, *"oui"*…). Five minutes without
an answer cancels it. It **never** restarts Home Assistant, installs updates or runs shell commands.

**Done means done.** When HAI switches a light, a plug, a cover or a lock, it waits a moment (a few seconds at most)
for the device to show the change before it says so. If the device did not respond, or stayed as it was (a FRITZ!Box
refusing to block a device's internet, for example), HAI tells you: *"did not change (still on)"*.

**Languages.** HAI answers in the language you write in. The questions and confirmations it writes itself are in all
24 official EU languages.

**Good to know**
- A **timer's finish message** and **repeating reminders** need a one-time setup that only **Builder (PRO)** can make:
  HAI offers a button for it when Builder is on, and says so when it is not.
- A scheduled check can only **look and notify**; it never switches anything. You confirm its plan first.
- **Camera pictures** are never seen by the AI. On the page, in the PWA and in Telegram they show under the answer;
  in Assist and on Alexa HAI says the picture is on the HAI page under **History**. Switch pictures off under
  **Account → Settings**, or for one camera under **Home**.
- Answers on the page and in the PWA show **bold**, lists and links. Check where a link goes before you open it.

## The page

| Tab | What it is for |
|---|---|
| **Chat** | Your conversations on the side; each step HAI takes is shown while it works. An hour without a message and HAI forgets the conversation (it says so). |
| **History** | Every command, with what started it (chat, Assist, an automation by name, Telegram, PWA, Alexa), what it cost and what was sent about your home. |
| **Home** | Your rooms, devices and facts. Give something a nickname, fix its room, or hide it from the AI. **What the AI knows** shows the exact summary sent at the start of a chat; its size is a slider (a bigger one costs more with every message). |
| **Reminders** | Your scheduled checks and reports: when each runs next, what happened last time, **Cancel**. |
| **Builder** | Builder (PRO), when your provider has enabled it (below). |
| **Account** | Your budget; **Integrations** (Assist, your phone, Telegram and Alexa); the connection and support access; settings. |

## Support in your Home Assistant

Support can also use your own Home Assistant, but only if you switch on **Account → Connection → Allow support to use my
Home Assistant** before they start (it is off by default, only you can switch it on, and it ends with their session). Give them a
temporary Home Assistant user and delete it afterwards. HAI guesses where Home Assistant is, shows it and tests it; you can set it
yourself on the same card (the field is saved in the add-on's data, so it needs no add-on option).

## Builder (PRO)

When your provider enables it, a smarter model builds things in Home Assistant for you. It has its own budget.

- *"Create an automation that turns on the hall light when the front door opens after sunset"*
- *"Make a dashboard for the kitchen with the lights, the oven and the temperature"*
- *"Add a script that turns everything off when we leave"*
- *"Save how the living room is now as a scene called Movie night"*
- *"Make a switch group called Living room lights with the TV light and the sofa light"*
- *"Show the hall relay switch as a light"* (a lamp behind a relay, so "turn on the hall lights" finds it)
- *"Why does my garage automation fire twice?"*

It **only proposes**: you see a preview of exactly what would change, and nothing is saved until you press
**Approve**. What it made is labelled *HAI* in Home Assistant and can be undone or restored from the Builder tab.
It uses a custom dashboard card only when it is installed in your Home Assistant, and never touches blueprints,
integrations or devices.

## In Home Assistant

**Assist (text or voice).** Install the **HAI - Your home AI Agent** integration
([open it in HACS](https://my.home-assistant.io/redirect/marketplace_repository/?owner=jcustovic&repository=hai-home-assistant-integration&category=integration))
and restart Home Assistant. **Settings → Devices & services** shows it as **Discovered**: press **Add**, with nothing
to type. Then make HAI the conversation agent of a voice assistant: in HAI's page, **Account → Integrations →
Assist → Use HAI** (only the agent changes, and *Switch back* undoes it), or in **Settings →
Voice assistants**. Leave *Control Home Assistant* off, and turn
off *Prefer handling commands locally* so every command goes through HAI's safety checks.

**Automations.** The integration adds a second agent, **HAI - Your home AI Agent Read only**: it looks and answers,
and can never change anything. Ask it, then act on the answer:

```yaml
actions:
  - action: conversation.process
    data:
      agent_id: conversation.hai_your_home_ai_agent_read_only
      text: >-
        The bedroom window has been open for 30 minutes and it is
        {{ states('sensor.outside_temperature') }} degrees outside.
        Should we close it? Answer only true or false.
    response_variable: answer
  - if:
      - condition: template
        value_template: "{{ answer.response.speech.plain.speech | trim | lower == 'true' }}"
    then:
      - action: cover.close_cover
        target:
          entity_id: cover.bedroom_window
```

Treat anything but a clear *true* as false. Your provider limits how often one automation may ask (by default 12 times
an hour and 50 a day); **Account** shows the counts.

**HAI's status as sensors.** The **HAI** device shows, read only and updated every minute: *Connected to HAI Control*,
*Home Assistant reachable*, *Support access open*, *Budget used* (%), *Spent this period* and *Remaining budget* (in
credits), *Chat model*, *Commands today*, *Failed commands today* and *Last command*. With Builder (PRO) on, a **HAI
Builder (PRO)** device adds *Builder ready*, *Job running*, its budget, *Proposals waiting for approval* and *Jobs in
the last 24 hours*. For example, a warning before the budget runs out (check the entity id on the device):

```yaml
triggers:
  - trigger: numeric_state
    entity_id: sensor.hai_your_home_ai_agent_budget_used
    above: 80
actions:
  - action: notify.notify
    data:
      message: "HAI has used {{ states('sensor.hai_your_home_ai_agent_budget_used') }}% of this month's budget."
```

## On your phone, Telegram and Alexa

All three are optional and linked under **Account → Integrations**; nothing is opened on your router.

- **The PWA**: a chat app for your phone's home screen. Open the address shown there **on the phone** (Safari on an
  iPhone), add it to the home screen and enter the code. Type or speak; answers can be read aloud with your phone's
  own voice. If read-aloud stops on Android, HAI shows how to fix it (force-stop Chrome). With the Builder, tick
  *Also allow Builder (PRO)* when you link a phone (off by default; a switch per phone afterwards) and the app gets
  *Chat | Builder*: start jobs and approve new things and changes to what the Builder made; deleting, your own
  automations and dashboards are approved here, on the Builder tab.
- **Telegram**: open the link shown there; sensitive actions get Yes and No buttons. `/new` starts a new conversation.
- **Alexa**: link the skill with the code shown there. Sensitive actions are never done by voice, because anyone in
  the room could say "yes".

In the PWA and Telegram you can choose **who you are** (a Home Assistant person) for each linked device, so *"tell me
when the timer ends"* goes to your own phone without asking which one. That choice stays on this add-on.

## Your own AI model (advanced)

Instead of your provider's model, HAI can use **a model you run** (Ollama, LM Studio, vLLM, llama.cpp) or your own
cloud account: **Account → Settings → Your own model**. It needs an OpenAI-compatible API (for Ollama
`http://<host>:11434/v1`), **tool calling**, and a **context of at least 16,000 tokens** (Ollama's default of 4,096
silently cuts requests: set `OLLAMA_CONTEXT_LENGTH=16384`). Press **Test** before you switch it on: it says in plain
words what is missing. While it is on, nothing goes to your provider's AI, there is no budget, and HAI's safety rules
still apply; your provider learns only that you use your own model. **No guarantee about the quality of the answers**,
and a slow model makes Alexa say "still working". The Builder keeps your provider's model for now.

## Privacy and your data

- **Stays here:** your Home Assistant access, the full model of your home, chat history, camera pictures on the page,
  the usage log, and facts you mark as not shared. All of it is in this add-on's data folder and in Home Assistant
  backups. **Uninstalling the add-on deletes it.**
- **Goes to the AI provider:** your messages, a short summary of your home at the start of each chat, the devices and
  facts a message is about with their current state (never tokens or picture addresses), and what HAI looks up to
  answer you: for a health question, the names of failing integrations, add-ons and devices, open repairs, the first
  line of each error in Home Assistant's log (addresses and anything that looks like a password or key removed) and
  your backups' dates and sizes. **Home → What the AI knows** shows exactly what a message starts with.
- **Passes through your provider (HAI Control), never stored:** Alexa, Telegram and PWA messages on their way, and the
  pages your provider's support sees while **support access** is open. Support access is only possible while you allow
  it (**Account → Connection → Allow support access**); a notice with an end button shows while it is open.
- **Outside HAI:** Telegram keeps the messages and photos it is sent; Amazon keeps what you say to Alexa; your phone's
  speech recognition may send audio to its maker. HAI never receives audio.

## Network

Only outbound connections: to your provider and to ha-mcp. Port 8099 is open on your own network, for the page and the
Assist integration. Nothing needs to be opened on your router.

## If something is wrong

| You see | Do this |
|---|---|
| *"I can't reach Home Assistant right now"* | ha-mcp is stopped or moved. If it moved or was reinstalled, enter its new address under **Account → Home Assistant (ha-mcp)**; no new code is needed. |
| *"I couldn't find a matching device"* | Use the name it has in Home Assistant, or give it a nickname under **Home**. New devices arrive within 15 minutes, or press **Refresh** on Home. |
| *"Problem: daily limit …"* or *"rate limit …"* under an answer | The AI model is busy or its quota is used up; the message says when to try again. |
| Your budget is used up | HAI says so and stops until the next period. Ask your provider. |
| Assist asks for the password again | The chat password was reset. With this add-on Home Assistant takes the new one by itself; otherwise enter it under **Settings → Devices & services**. |
| The integration's sensors are missing | Update the add-on and the integration, then restart Home Assistant. |
