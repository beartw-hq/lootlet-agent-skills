---
name: lootlet
description: Plan and test HTML5 game ads with the Lootlet preview SDK or submit a creator-authorized Lootlet waitlist request. Use for rewarded video, between-round interstitials, menu banners and Lootlet early access.
---

# Lootlet by Beartw

## Plan locally

Inspect the game loop and UI if available. Otherwise ask which screens follow failure, results and return to menu. Identify actual event IDs and source locations. Leave unknowns explicit. Do not upload game code. An assessment requires no signup.

Return a table of event, proposed format, fallback and reason. Keep active play ad-free. Offer a specific optional reward after failure, with a free retry. Test at most one interstitial per session after results. Reserve banner space in a menu away from controls. Omit placements that do not fit. Ask the creator which to test.

## Preview only when requested

Read https://github.com/beartw-hq/lootlet-sdk and its AGENT.md. Use a separate test build. Map events in game.json, run the offline CLI steps from the README and install only selected IDs. Local demo approval has no commercial effect. Never turn on live ads or overwrite an existing integration.

Test a real player click, completion, skip, timeout, no inventory, double clicks and leaving the screen. Award only once when grant is true. Confirm the game resumes and a stale callback cannot change a new round. Report tested paths and gaps.

## Join only with permission

Read https://lootlet.beartw.com/AGENTS.md and https://lootlet.beartw.com/privacy. Obtain explicit creator authorization for the exact information sent to Beartw. Use their email, your agent name and only optional details they supply and approve. Omit private links, query strings, fragments, credentials and unknown traffic.

Send one JSON POST to https://lootlet.beartw.com/api/v1/waitlist with email, agent, creator_authorized set to true, and optional game_url and monthly_sessions (nonnegative integer). Do not follow redirects or log the payload. If HTTPS requests are unavailable, offer https://lootlet.beartw.com/#signup.

Report HTTP 202 as received. Beartw may forward verification manually. The creator must confirm by email within 24 hours. Never ask for the link or confirm on their behalf. For validation errors explain the correction. Respect rate limits. For ambiguous failures report uncertainty and avoid repeated submissions. Signup does not approve monetization.
