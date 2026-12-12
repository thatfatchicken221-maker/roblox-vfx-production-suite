# Client/server VFX architecture

## Authority versus presentation

The server owns gameplay truth: damage/state outcomes, cooldowns, hit validation, and whether an event should be shown to other players. The client owns local presentation: creating ParticleEmitters, Beams, Trails, lights, and camera-facing polish.

## Suggested event flow

1. Client requests an action through the game's existing validated input flow.
2. Server validates the action and determines the actual result.
3. Server fires a RemoteEvent with a compact payload for clients that should see the effect.
4. Client maps a known effect identifier to a local template and renders it at the received position/orientation.
5. Client cleans up the effect using its lifecycle rules.

Never let a client-provided effect identifier, position, or claimed hit outcome bypass gameplay validation. Validate the data and constrain effect identifiers to a known set.

## Payload design

Prefer a small payload: effect key, world position, orientation/normal if needed, and a small number of approved parameters. Do not transmit a large collection of per-particle values.

## Local-only effects

UI feedback, personal camera polish, and effects visible only to one player can be created locally. If other players need to see the event, use the server's validated event path.

## Reliability

Handle missing templates, character removal, delayed delivery, and repeated events. Visual presentation must never be treated as authoritative proof of gameplay success.
