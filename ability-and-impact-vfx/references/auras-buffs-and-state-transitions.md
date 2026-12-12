# V4 Auras, buffs and persistent state transitions

## An aura is a state-owned visual

A persistent aura communicates an ongoing condition. It needs a stable identity, a defined owner, a clear start/end transition and a lifecycle bound to the real game state. Do not create a new aura every frame or on every state refresh.

## Visual identity

Different states should differ through a combination of:
- silhouette or spatial arrangement;
- motion rhythm and direction;
- material/edge language;
- value hierarchy;
- hue as a supporting cue.

Do not rely on colour alone. Keep the persistent layer quieter than a one-shot ability peak so it does not constantly dominate the scene.

## State transition map

| Transition | Expected behaviour |
|---|---|
| Added | Create/enable once and play a concise entry |
| Refreshed | Update duration or reset timing without duplicating |
| Stacked | Change appearance only if gameplay rules require it |
| Cancelled | Stop continuous systems and resolve the exit |
| Expired | Play brief exit, then remove |
| Owner removed | Clean immediately |
| Character respawned | Bind only to the new character |

## Rig ownership and cleanup

Track the exact character instance and attachment. On CharacterRemoving, death, respawn or ownership change:
1. stop continuous emitters;
2. disable active Beams;
3. stop Trails and Clear when needed;
4. cancel tweens and tasks;
5. disconnect owner-specific connections;
6. destroy the old effect root;
7. attach a new instance only after the new owner exists.

Never allow an aura on a previous character to remain after respawn.

## Performance and visual comfort

Auras multiply across every visible character. Design a low-noise loop, limit expensive transparent overlap and dynamic lights, and define the reduced tier. Check that persistent movement does not create distraction or hide character readability.

## Acceptance

Verify add, refresh, stack, cancel, expire, character removal, respawn and several simultaneous players. Confirm there is exactly one active effect per valid state owner.
