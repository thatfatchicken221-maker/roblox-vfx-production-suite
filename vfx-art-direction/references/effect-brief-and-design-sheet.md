# V4 Effect brief and premium design sheet

A brief is a build contract. A mood adjective such as “insane,” “glowy” or “AAA” is not a specification. Turn the request into a visual system that an artist or AI builder can construct consistently.

## 1. Gameplay and presentation brief

| Field | Required decision |
|---|---|
| Effect ID / version | Stable unique name |
| Gameplay meaning | What must the player understand? |
| Event truth | Anticipation, predicted cosmetic, validated confirmation, ambient state or UI |
| Trigger | Exact game state/event |
| Anchor | World CFrame, attachment, rig, surface or screen-space |
| Audience | Local, target, team, nearby clients or all |
| Camera | First person, third person, cinematic, distant |
| Duration | Start, peak, hold, loop, decay and cancellation |
| Frequency | Activations and expected overlap |
| Signature silhouette | Primary contour and negative space |
| Material identity | Energy, glass, crystal, mist, liquid, metal, etc. |
| Palette / value map | Focal value, supporting values, restrained accent |
| Depth strategy | Core, mid-layer, atmosphere, spatial separation |
| Lighting | Emissive blend, real light if needed, environment response |
| Motion grammar | Expand, orbit, travel, converge, fracture, dissolve, etc. |
| Camera composition | What must remain visible? |
| Quality tiers | Full, Reduced, Minimal |
| Dependencies | Meshes, textures, flipbooks, sounds, attachments |
| Acceptance | Observable pass/fail conditions |

## 2. Visual thesis

Use this formula:

> A [distinctive original hero form] communicates [gameplay meaning] through [material and value identity], supported by [depth/layer grammar], and peaks with [memorable timed beat] at [game event / camera view].

Avoid describing only colour or brightness. The thesis must define shape, material, depth and timing.

## 3. Layer contract

| Role | Purpose | Possible construction | Rule |
|---|---|---|---|
| Hero | Main read / identity | Mesh, Part, Beam, one dominant particle form | Must read alone |
| Structure | Volume, path or enclosure | Rings, arcs, shells, ribbons | Supports hero, never competes |
| Atmosphere | Scale and material depth | Sparse particles, low-opacity motion | Never becomes fog noise |
| Accent | Peak emphasis | Burst, thin streak, brief pulse | Short and controlled |
| World response | Real environment reaction | Light, surface interaction | Only when genuinely needed |

There is no quota. If three layers look worse than one, remove two.

## 4. Timing sheet

For every layer, record entry, rise, peak, hold, exit, easing, anchor and cancel behaviour. Mark which phase is synchronized to the validated gameplay event. Use one signature beat rather than many equally loud beats.

## 5. V4 acceptance scorecard

Score each item Pass / Revise / Not applicable:
- hero silhouette is recognisable with all polish disabled;
- primary/secondary hierarchy is obvious at a glance;
- material looks intentionally authored, not a generic particle texture;
- depth and perspective work from the actual camera;
- movement has a clear arc and satisfying acceleration/deceleration;
- peak moment is memorable and correctly timed;
- light and contrast preserve detail;
- effects never hide critical play information;
- details and transitions are clean at close range;
- the effect belongs to a consistent visual family;
- reduced tier retains its key information;
- cleanup and performance checks have real evidence.

**Any failed core item means Revise, not Pass.**

## 6. Release evidence

Attach the hierarchy, exact values, asset dependencies, Studio captures, camera angles, concurrency test, device/quality tested and unresolved issues. A written plan is not evidence that the effect has been built or validated.
