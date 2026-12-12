# Auras, buffs and state transitions

## Treat an aura as a state visual
An ongoing effect needs stable identity, not repeated bursts. Define the state that owns it, who can see it, the character/part Attachment, visible start/end transitions, loop behaviour, reduced-effects representation and cleanup when the state or character ends.

## State identity
Different buffs should differ by silhouette, rhythm, motion, value hierarchy or shape. Colour may reinforce state but must not carry the only information.

## Character ownership
Track the actual character instance and body attachment that owns each effect. On CharacterRemoving, death, respawn or owner change:
1. disable continuous emitters;
2. disable Beams;
3. stop Trail recording and clear if necessary;
4. cancel tweens;
5. disconnect owner-specific connections;
6. destroy or reset the effect root.

Do not leave an aura attached to an obsolete rig.

## Performance
Auras multiply across players. Design low-density loops, share textures, avoid unnecessary lights and test the expected number of simultaneous characters. A low tier must still communicate the state.

## State transition matrix

| Transition | Required VFX behaviour |
|---|---|
| State added | create/enable once |
| State refreshed | update duration or reset a timer without duplicating |
| State stacked | reflect stack only when gameplay design requires it |
| State cancelled | stop/clear promptly |
| State expired | play brief exit, then cleanup |
| Character removed | clean immediately |
| Character replaced | bind to the new character only |

## Acceptance
Visual state matches game state through add, refresh, stack, cancel, expire and respawn.