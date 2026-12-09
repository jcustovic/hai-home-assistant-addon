<img src="hai_agent/logo.png" alt="HAI" height="64">

# HAI - Your home AI Agent: Home Assistant add-on

[![Add this repository to my Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fjcustovic%2Fhai-home-assistant-addon)

An AI assistant for Home Assistant: talk to your home in plain language, typed or spoken, in your own language, from
its own page inside Home Assistant, from Assist and your automations, from your phone, Telegram or Alexa. Ask it to
switch things, what happened and why, how much energy you used, what's on your lists and calendar; set timers,
reminders and scheduled checks; see a camera. With **Builder (PRO)** it builds automations, dashboards, scripts and
scenes for you to approve. It asks before anything sensitive (unlocking, opening a garage door, switching on a hob or
oven), and your home stays local: HAI talks to Home Assistant on your network through ha-mcp.

## Install

1. Press the button above, or add `https://github.com/jcustovic/hai-home-assistant-addon` under
   **Settings → Apps → Install app → ⋮ → Repositories**.
2. Install **HAI - Your home AI Agent**, start it, and open its page (**Open Web UI** or the *HAI* sidebar entry).
3. Enter your provider's address, your ha-mcp address and your enrollment code.

To talk to it from Assist, add the **HAI - Your home AI Agent** integration
([`jcustovic/hai-home-assistant-integration`](https://github.com/jcustovic/hai-home-assistant-integration)): once it is
installed, Home Assistant offers HAI as *Discovered*, with nothing to type.

Everything else is on the add-on's **Documentation** tab ([`hai_agent/DOCS.md`](hai_agent/DOCS.md)).

## This repository

Only the add-on definition (`repository.yaml`, `hai_agent/`). The add-on runs the published image
`ghcr.io/jcustovic/hai-agent` (`amd64`, `arm64`); its version here changes only after that image is published.
