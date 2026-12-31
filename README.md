# ScamShield

A personal anti-scam agent built for Fly.io Hack-mas 2026. Forward a suspicious message before you pay, and ScamShield returns a verdict, the exact phrase that gives the scam away, and what to do next.

## How it works

1. **Rule engine** — 17 deterministic checks for known scam patterns (safe-account transfers, impersonation, secrecy pressure, fake refunds, and more). High-risk matches return immediately.
2. **LLM semantic check** — messages the rules rate medium or miss go to an LLM via the OpenRouter connector. The LLM can only upgrade a verdict, never downgrade one, and treats the suspicious text strictly as data.
3. **Live web verification** — when a message names a company, service number, or link, ScamShield verifies it via the Tavily connector (max 2 searches, never opens links from the message). Only evidence that a domain or number is unofficial upgrades the verdict.

Screenshots are OCR'd in the browser; the image never leaves the device, and the recognized text is shown for confirmation before checking.

## Security

API keys live in Fly.io Sprites connectors, never inside the Sprite — so a prompt-injection attempt inside a scam script has no key to steal.

## Status

Built during Hack-mas (Dec 26, 2026 – Jan 1, 2027). Live demo URL and demo post to be added at submission.

## Limits

Text-only judgment cannot catch voice/video deepfakes. Brand-new scam scripts depend on the LLM and web-verification layers. When in doubt, stop and call the official number yourself — never the one in the message.
