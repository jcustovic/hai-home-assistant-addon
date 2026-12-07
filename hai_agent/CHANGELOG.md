# Changelog

## 0.1.0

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
- Pictures from your cameras: "show me the garden" gives a snapshot on the page, in the PWA and in Telegram. The AI never sees the picture and nothing is kept; switch it off under Account → Settings, or per camera under Home.
- Energy questions in one step: "how much power did the fridge use this month?", "which device used the most today?".
- A question about a sensitive action, and its answer, are in your language (German, English or Croatian; others in English for now).
- A PWA (an installable chat page for your phone), linked from Account → *PWA* with a one-time code: type or speak to HAI from anywhere, answers read aloud, a sensitive action asked with Yes and No buttons first; an iPhone look and an Android look; German, English and Croatian. On an iPhone's installed app speaking is not reliable yet: use the keyboard's own microphone.
- An Alexa skill, linked from Account → *Alexa* with a one-time code; unlocking and other sensitive actions are never done by voice.
- ha-mcp 9.3.0 or newer is recommended: it tells a router's CPU temperature from a room's.
- Advanced: use **your own AI model** (a local LLM such as Ollama, LM Studio, vLLM or llama.cpp, or your own cloud account) under Account → Settings, with a **Test** button and a description of what the model must offer; see the documentation. No guarantee about the quality of the answers.
- The chat page has your conversations on the side (like other assistants), suggestions on the empty page and a tidier bar; History's button on a Builder command opens the job in the Builder tab.
- The summary the AI starts every chat with now describes your rooms by floor with their devices, what each room measures and detects, your people, cameras, energy meters and your facts; you choose its size (up to 3,000 words) with a slider and a *Regenerate* button under Home → What the AI knows.
