# Hermes Agent - Live Location Support

## What

Add live location awareness to Hermes Agent via Telegram. When a user shares their live location, Hermes receives continuous GPS updates and can proactively provide location-relevant information.

## Why

Location + time is context. An AI that knows where you are can offer weather alerts, nearby recommendations, safety info, and geofence-based triggers -- things that require knowing your position, not just your intent.

This is a gateway feature, not a skill or MCP. The data pipeline needs to exist before downstream tools can use it.

## Current State

Hermes' Telegram adapter (`gateway/platforms/telegram.py`) already handles one-time location pins via `_handle_location_message()`. What's missing:

1. **Live location updates** -- Telegram sends these as `edited_message` events. Hermes doesn't register a handler for them, so updates after the initial pin are dropped.
2. **Location persistence** -- Each location message is treated as a one-off conversation turn. No storage of "where the user is right now" across messages.
3. **Context injection** -- The agent doesn't automatically know the user's location unless they explicitly send it.

## What to Build

### Phase 1: Gateway Changes (PR to NousResearch/hermes-agent)

- Add `edited_message` handler for `filters.LOCATION` updates in the Telegram adapter
- Store latest known location per user in the session store (lat, lon, timestamp, accuracy)
- Inject current location into the conversation context when available
- Respect user intent -- only track when user explicitly shares live location, not from one-time pins

### Phase 2: Location-Aware MCPs (separate repos)

Data source tools that consume lat/lon:
- Weather at coordinates
- Nearby places (restaurants, gas, pharmacy, etc.)
- Air quality index
- UV index / sunset-sunrise
- Tide times (coastal)

These are standard MCPs. Any MCP that takes lat/lon as input fits.

### Phase 3: Location Skill

Behavioral logic:
- "You're near X, want me to check if they're open?"
- Weather alerts for current location
- Commute pattern learning
- Geofence triggers (arrive at work = DND, arrive home = lights on)

## Implementation Notes

### Telegram Live Location API

- User taps "Share Live Location" in Telegram, chooses duration (15 min / 1 hr / 8 hr)
- Bot receives initial `message` with `location`, then `edited_message` updates with new coordinates
- Updates include `latitude`, `longitude`, `live_period`, `heading`, `speed`, `accuracy`
- Telegram throttles updates when app is backgrounded

### Key File

`gateway/platforms/telegram.py` -- line 530-540 is where message handlers are registered. Need to add an `edited_message` handler for location.

### Testing Concern

Can't run a second Hermes instance on the same machine (port/bot token conflicts). Options:
- Make changes to running install, test with live Telegram messages, then extract diff
- Use Hermes' test suite (pytest) for unit testing the handler logic
- Spin up a test bot token for integration testing

## Target Repo

Fork from: `https://github.com/NousResearch/hermes-agent`
PR target: `NousResearch/hermes-agent`

### CONTRIBUTING.md Priority Alignment

This falls between "new tools" and "robustness" in their priority list. It's a gateway infrastructure change, not a skill. The CONTRIBUTING.md says most things should be skills, but this genuinely can't be a skill -- the data never reaches the agent without the gateway change.

## Open Questions

- Should location data persist across sessions or reset when the session ends?
- Should there be an opt-in/opt-out mechanism beyond Telegram's native "stop sharing"?
- How to handle multiple users sharing location on the same Hermes instance?
- Privacy: should location data be included in trajectory/session logs?
