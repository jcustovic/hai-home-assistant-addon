# Changelog

## 0.1.0b4

- **Builder (PRO) on your phone.** When you link a phone, tick *Also allow Builder (PRO)* (off by default; a switch per
  phone afterwards, yours alone). The HAI app then shows **Chat | Builder**: start a job, follow it, approve or reject
  what it proposes, answer its questions. A phone sees only its own jobs. New things and changes to what the Builder
  made can be approved on the phone; deleting, your own automations and dashboards are approved on the Builder tab.
  With notifications on, you are told when a job is ready.
- **A cheaper Builder.** It reads Home Assistant's best-practices guide once per job instead of once per message, keeps
  it where the provider can cache it, and a follow-up ("change it to 15:31") starts from what the job just saved.
- **"Who is at home?"** HAI knows your zones (home, work, school) and who is in which, without coordinates.
- **Groups.** "Turn off the downstairs group" is judged by what is in it: a group holding a lock asks you first. The
  Builder can make light, switch, fan, media player, sensor, event and calendar groups, and show a switch as a light or
  a fan.
- **Account → Usage** has charts, and the Builder's own figures when you have it. A refreshed page opens the tab you
  were on. The Builder's lists are clean tables with filters and search.
- **Support in your own Home Assistant** (off by default, only you can switch it on): during a support session you
  opened, your provider can also see your Home Assistant; the Supervisor and add-ons stay closed.

## 0.1.0b3

- **Done means done.** When HAI switches a light, a plug, a cover or a lock, it says "done" only once the device shows
  the change; otherwise it says it *did not respond* or *did not change (still on)*.
- **Many things at once.** *"How many lights are on?"*, *"what's the average temperature?"*, *"turn off the lights in
  the living room"*, *"close all the blinds"*: one step each. Switching everything in a room or more than 20 things
  asks you first.
- **A fuller health check.** *"Any errors in Home Assistant?"*, *"why is Tuya not working?"*, *"is my Zigbee OK?"*,
  *"when was my last backup?"*, *"is Whisper installed?"*: failed integrations, repairs, the Zigbee and Z-Wave networks,
  Home Assistant's log (old errors told as old), add-ons and backups. HAI only reads them.
- **Assist in one click.** Account → **Integrations** (the new name of *Alexa, Telegram & PWA*, tidied up) has an
  **Assist** card: *Use HAI* makes HAI the agent of a voice assistant, *Switch back* undoes it.
- **"Turn it off" means what HAI just told you about**, and a device's setting is found when you name both ("the TV's
  internet").
- Builder (PRO): a dashboard may use a custom card that is installed in your Home Assistant.

## 0.1.0b2

- **Notifications on your phone from the HAI app.** In the HAI app's menu, switch on *Notifications*: HAI can then tell you there when a timer is up, a reminder fires, or when you ask ("send a notification to the HAI app: …"). Something you write in the app with no device named comes back to it. In Account, next to a linked phone, *HAI app on this phone* can be the person's default device. The words are encrypted to your phone and never stored by your provider. Your provider has to have it set up; on an iPhone it works in the installed app.
- Support access: the notice no longer makes the page scroll, and the support agent is not shown an *End support access* button they cannot use (they close it from their side).

## 0.1.0b1

The first beta. From now on each release has a new version, so Home Assistant offers the update by itself (an install of the earlier test version 0.1.0 has to be reinstalled once).

- First add-on release: HAI as a Home Assistant add-on, with the page inside Home Assistant (ingress) and on port 8099.
- Inside Home Assistant the page asks for no chat password (you are already logged in there).
- Account → **Reset chat password** (inside Home Assistant) replaces a forgotten one without re-enrolling.
- When ha-mcp stops answering, the assistant says so (in the chat and in Assist) and where to fix it, and the page shows a warning.
- Account → **Home Assistant (ha-mcp)** changes the ha-mcp address without re-enrolling (for example after reinstalling ha-mcp).
- The add-on announces itself to Home Assistant: the HAI integration appears as *Discovered*, with nothing to type, and follows a password reset by itself.
- It asks before anything sensitive in all 24 official EU languages (unlocking, opening a garage or gate, router and power switches, smoke detectors), and before anything but switching off a hob, oven or stove.
- Questions about the past: "when was the window last opened?", "how long was the heating on?" (up to a week back).
- It goes by what you mean: the kind of thing you name, the room, and what you really use (counted on this device); when a room has nothing of that kind it says so. Home → Rooms & devices suggests device settings and diagnostics to hide; nothing is hidden without you.
- Names that are new or still missing in your languages are translated automatically after a refresh, at most once a day within a monthly limit (Home → Languages, can be switched off).
- Support access: your provider can use the add-on's page for a limited time when you ask, with a notice and an end button; Account → *Allow support access* switches it off.
- A Telegram bot, linked from Account → *Telegram*; a sensitive action is asked with Yes and No buttons first. `/new` (or the bot's menu) starts a new conversation, and the first message after HAI has forgotten the chat does too.
- Pictures from your cameras: "show me the garden" gives a snapshot on the page, in the PWA and in Telegram; in Assist and on Alexa HAI says it is on the page under History. The AI never sees the picture; it is kept only on your own device. Switch it off under Account → Settings, or per camera under Home.
- Energy questions in one step: "how much power did the fridge use this month?", "which device used the most today?".
- A question about a sensitive action, and its answer, are in your language: all 24 official EU languages.
- A PWA (an installable chat page for your phone), linked from Account → *PWA* with a one-time code: type or speak to HAI from anywhere, answers read aloud, a sensitive action asked with Yes and No buttons first; an iPhone look and an Android look; German, English and Croatian. On an iPhone's installed app speaking is not reliable yet: use the keyboard's own microphone.
- An Alexa skill, linked from Account → *Alexa* with a one-time code; unlocking and other sensitive actions are never done by voice.
- ha-mcp 9.3.0 or newer is recommended: it tells a router's CPU temperature from a room's.
- Advanced: use **your own AI model** (a local LLM such as Ollama, LM Studio, vLLM or llama.cpp, or your own cloud account) under Account → Settings, with a **Test** button and a description of what the model must offer; see the documentation. No guarantee about the quality of the answers.
- The chat page has your conversations on the side (like other assistants), suggestions on the empty page and a tidier bar; History's button on a Builder command opens the job in the Builder tab.
- The summary the AI starts every chat with now describes your rooms by floor with their devices, what each room measures and detects, your people, cameras, energy meters and your facts; you choose its size (up to 3,000 words) with a slider and a *Regenerate* button under Home → What the AI knows.
- Questions about what happened and why (Home Assistant's logbook and an automation's last run), the weather, your calendars, and "is anything broken?" with low batteries and pending updates.
- Timers, a notification now, reminders that check something on a schedule and only tell you when it matters, and reports ("every day at 4pm tell me how much electricity we used"), with their own **Reminders** tab.
- Shopping and to-do lists: add, tick off and remove items (removing asks first); trends over weeks and months from Home Assistant's long-term statistics.
- With the integration, HAI's status as sensors on the **HAI** device (connection, budget in credits, model, today's commands) and, with Builder (PRO), on a **HAI Builder (PRO)** device.
- Answers on the page and in the PWA show bold, lists and links.
- The documentation has been rewritten, with examples of what to ask.
