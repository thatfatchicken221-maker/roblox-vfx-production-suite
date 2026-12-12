# V4 Projectile travel, visual path and contact presentation

## Separate gameplay truth from the cosmetic path

A server-owned projectile or gameplay event determines the actual outcome. Clients may render a smoother cosmetic core, Beam, Trail or supporting particles, but the visual path never decides hit success.

## Choose a hero representation

- **Core mesh/part:** stable 3D form whose silhouette must be visible during travel.
- **Beam:** live connection between two endpoints.
- **Trail:** recorded history behind moving attachments.
- **Particles:** brief atmospheric/support elements around the hero path.

Select only what is necessary. The path should have one unmistakable focal element.

## Travel composition

Give the path a clear source, direction and destination. Keep the hero separate from its trail, control width and opacity, and preserve open space around the target. A path can be dramatic without occupying the entire screen.

Use a coherent motion rhythm: launch, acceleration, sustained travel, arrival/reveal and resolution. Stagger supporting details so they reinforce the core rather than obscure it.

## Validated contact sequence

When a real contact event is confirmed:
- use the validated event position;
- use the surface normal if supplied and relevant;
- transition or stop the travel visual;
- trigger the defined contact signature;
- resolve the prior Trail/Beam/particles;
- clean temporary anchors and connections.

Do not leave a trace at an obsolete position.

## Multiplayer presentation

Replicate a compact effect key and required positional data, not individual particles or per-frame visual objects. If a prediction is shown, ensure the system can reconcile or cancel it when server truth differs.

## QA matrix

Test hit, miss, obstruction, target movement, cancellation, latency, repeated launch, projectile deletion, teleport and respawn. Confirm the cosmetic sequence never contradicts actual gameplay.
