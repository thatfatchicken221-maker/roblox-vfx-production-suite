# VFX QA and release checklist

## Visual QA

- [ ] The effect communicates the intended gameplay message.
- [ ] Silhouette and focal moment are readable at gameplay distance.
- [ ] It works against representative bright and dark backgrounds.
- [ ] No unwanted text, symbols, asset placeholders, or texture seams appear.
- [ ] The effect does not obscure important characters, UI, or scene geometry.
- [ ] Timing, fade, and colour fit the game's VFX family.

## Functional QA

- [ ] Correct trigger and anchor are used.
- [ ] Client/server event path matches the gameplay requirement.
- [ ] Missing template or invalid payload fails safely.
- [ ] Repeated activation does not duplicate persistent loops unintentionally.
- [ ] Cancellation and character removal stop the effect.
- [ ] Emitters, Beams, Trails, tweens, lights, and connections are cleaned up.
- [ ] Trails do not leave unwanted segments after the owner disappears.

## Performance QA

- [ ] Test with expected simultaneous players and VFX.
- [ ] Test a low-end/mobile quality setting.
- [ ] Check heavy overlap and repeated triggers.
- [ ] Confirm no unbounded loops or growing Instance count.
- [ ] Confirm the lower-quality version retains essential gameplay information.

## Release record

Record effect name/version, template location, trigger, owner/anchor, duration, client/server path, expected concurrent count, texture IDs, quality fallback, test devices/scenes, known issues, and last Studio validation.

Never report “tested” or “optimised” without having run the effect in Studio and observed it under the stated conditions.
