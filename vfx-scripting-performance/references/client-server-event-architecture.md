# Client/server event architecture for VFX

## Divide responsibility

The server decides the game outcome. The client renders the visual representation.

Server responsibilities:
- validate ability use and cooldown;
- determine the actual state/result;
- calculate or validate the event position;
- decide which clients should receive the event;
- send a small event identifier and required presentation data.

Client responsibilities:
- map a known effect key to a local template;
- place and animate the effect;
- handle local camera or quality presentation;
- clean up the effect;
- ignore malformed or unknown payloads.

## Reliable versus unreliable events

Use RemoteEvent when event ordering and reliable delivery matter. Consider UnreliableRemoteEvent for ephemeral cosmetic events when losing or reordering a message is acceptable. Do not use an unreliable event for gameplay truth, score, damage, inventory, or state transitions that must be reliable.

Keep payloads small. Do not replicate every particle, every position update, or large template objects. Avoid high-frequency event spam; use one event for an effect trigger and render the details locally when possible.

## Event payload design

A minimal cosmetic payload may contain:
- allowlisted effect key;
- validated world position;
- optional orientation or surface normal;
- small bounded style variant;
- optional source/owner identifier if the client needs to track attachment.

Do not accept arbitrary asset IDs, arbitrary instance paths, or client-declared success as trusted instructions.

## Client dispatch checklist

1. Verify event key is a string and appears in the local allowlist.
2. Verify position and optional orientation types.
3. Reject missing templates and malformed values safely.
4. Clamp any variable that could create unbounded instances or visual intensity.
5. Spawn from known local templates only.
6. Clean up on expiry and character removal.

## Local-only effects

Use a local effect when the visual is private feedback, camera polish, or purely local ambience. If other players need to see a game event, send the validated outcome through the server's event flow.

## Testing

Use Studio client/server testing and network simulation. Default local testing can hide network timing problems; test with realistic inbound/outbound delay and multiple clients.