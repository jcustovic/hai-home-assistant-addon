# Changelog

## 0.1.0

- First add-on release: HAI as a Home Assistant add-on, with the page inside Home Assistant (ingress) and on port 8099.
- Inside Home Assistant the page asks for no chat password (you are already logged in there).
- Account → **Reset chat password** (inside Home Assistant) replaces a forgotten one without re-enrolling.
- When ha-mcp stops answering, the assistant says so (in the chat and in Assist) and where to fix it, and the page shows a warning.
- Account → **Home Assistant (ha-mcp)** changes the ha-mcp address without re-enrolling (for example after reinstalling ha-mcp).
- The add-on announces itself to Home Assistant: the HAI integration appears as *Discovered*, with nothing to type, and follows a password reset by itself.
