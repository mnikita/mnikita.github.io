+++
title = "D.R.I.L.L. - A One-Button Browser Game"
weight = 6
date = 2023-07-01
draft = false
summary = "A released Unity arcade game with procedural terrain, terrain-dependent steering, audiovisual feedback, and local highscores, built as a Serious Games team project."
main_image = "/projects/drill/assets/cover.png"
categories = ["Projects", "Games"]
tags = ["Unity", "Game Development", "Serious Games", "Procedural Generation", "Interaction Design", "2D", "Browser Game"]
[params]
featured = true
weight = 6
showInPostList = true
center_figures = true

[[params.deliverables]]
name = "Play in browser"
url = "https://games-bond.itch.io/drill"
kind = "play"

[[params.deliverables]]
name = "Development diary"
url = "dev-diary.pdf"
kind = "pdf"
+++

**A complete, playable Unity game built around one button.** D.R.I.L.L. turns a continuous descent toward Earth's core into a challenge of steering, timing, and risk: avoid rocks and moving fireworms, collect uranium, and use dynamite to clear nearby obstacles and collect rewards.

**Desktop + keyboard:** open the game page, select **Run game**, then **Start**. Hold **Space** to curve right; release it to curve left. The drill keeps moving downward. The project was designed for desktop, rather than mobile play.

**Context:** Serious Games Course, summer semester 2023, practical team project. **Team:** Christian Maurer, Daniel Maurer, and Nikita Maurer.

## The design challenge

The course required one-button control. That constraint makes the movement model central: the player cannot stop to plan, so steering, terrain, hazards, and feedback must remain understandable while the world scrolls.

Our solution combines continuous downward motion with a left/right turning decision. The camera follows the drill vertically while keeping the full playfield width visible. Horizontal screen wrapping adds escape routes, and rotation limits preserve downward progress instead of letting the player travel sideways indefinitely.

We delivered the gameplay loop, procedural terrain and object placement, menus, progression, audio, visual effects, and a published browser build. Development used **Unity**. No external sprites were used - all self-made, group-written dialogue, and speech generated using **ElevenLabs**.

## Movement: one input, terrain-dependent behavior

![Gameplay screenshot illustrating the drill's horizontal screen-wrapping behavior.](assets/screen-wrapping.png)
{width="0.8"}

*Dev-diary Figure 2.1. Crossing a horizontal boundary moves the drill to the opposite edge while its descent continues. The camera does not pan sideways.*

Holding or releasing Space gradually changes the drill's rotation. The implementation constrains that rotation so the drill retains at least a 10-degree downward inclination relative to horizontal. A `TrailRenderer` makes its path visible.

The turning radius changes with the current terrain. Soft brown layers permit tighter turns; hard gray layers produce wider arcs. Using two visually distinct materials makes the change in control predictable rather than arbitrary.

![Two terrain types with annotated circles showing their different turning radii.](assets/terrain-steering.png)
{width="0.6"}

*Dev-diary Figure 3.3. Terrain communicates handling: a larger radius in the hard layer requires earlier steering. The circles illustrate the mechanic; they are not measured trajectory errors or a physics-validation result.*

## Obstacle System

We introduce obstacles to add difficulty and challenge the player:
- Static obstacles: rocks of varying size
- Dynamic obstacles: fire worms moving in circular paths
- Collision system with a three-hit failure condition

![Static and dynamic obstacles.](assets/obstacles.png)
{width="1.0"}


## Procedural generation and runtime structure

The gameplay scene contains the drill, generated terrain and objects, and the HUD. Separate scenes handle the menu, introduction, and ending.

| Component | Responsibility | Implementation documented in the diary |
| --- | --- | --- |
| **Drill controller** | Movement, input, wrapping, and terrain-dependent turning. | Per-frame rotation updates, position bounds, and layer-provided `turnSpeed`. |
| **Layer generator** | Extend terrain ahead of the player and remove passed sections. | Prefab-based generation with a distance check every 0.5 seconds. |
| **Layer object placement** | Populate each section with collectibles and hazards. | Random positions tested for sufficient clearance using `Physics2D.OverlapCircleAll`. |
| **Collision and damage** | Manage three lives and communicate hits. | `OnTriggerEnter2D`, a temporary invulnerability coroutine, sprite tint, particles, and screen shake. |
| **HUD and progression** | Display lives, score, collected uranium, and remaining depth. | Continuously updated UI and normalized progress along the descent. |
| **Scenes and persistence** | Narrative timing, return to menu, and local scores. | Coroutines, animation control, and `PlayerPrefs` for the last score and top three. |

![Original schematic of terrain sections, depth milestones, alternating layers, and the core.](assets/layer-generation.png)
{width="0.8"}

*Dev-diary Figure 3.2. Four sections are built from six randomly selected soft/hard layers each. Deeper sections use darker colors and can configure different obstacle counts.*

Object placement proceeds in phases: uranium groups, fireworms, rocks, then dynamite. For each object, the generator makes a bounded number of random placement attempts. If it cannot find a position with sufficient clearance, it moves on rather than searching indefinitely. This avoids overlaps locally, but does not establish that every generated route is traversable.

For runtime cleanup, the generator tracks spawned layers and their objects, removing them after they leave the visible area. The diary describes this as a performance optimization; it provides no frame-rate, memory, or profiling measurements.

## Adding choices beyond avoidance

![Uranium arranged in collectible patterns and a dynamite pickup beside the drill.](assets/collectibles.png)

*Dev-diary Figure 5.2. Collectible patterns encourage deliberate routes. Dynamite clears rocks, collects nearby uranium, and leaves a crater effect.*

Avoidance alone gives the player little reason to choose a more difficult path. Uranium creates a competing objective: take a risk to increase the score, or prioritize survival. The documented scoring rule is:

`score = currentDepth + 10 × collectedUranium`

Dynamite adds a way to change the immediate environment. Contact triggers an area query, destroys nearby rocks, and collects uranium in range. These mechanics allow players who reach the same maximum depth to achieve different scores.

## Feedback and progression

A collision removes one of three lives, destroys the contacted obstacle, and briefly makes the drill invulnerable. Red tint, particles, and screen shake make the event visible; the protection window prevents immediate repeated damage. After the third hit, the drill stops and a breakdown effect precedes the return to the menu.

Depth milestones trigger timed dialogue and spoken commentary from the fictional character Zark. These moments advance the story and explain gameplay while a progress indicator shows the remaining descent.

![Zark's milestone dialogue acknowledging the player's progress.](assets/milestone-dialogue.png)

*Dev-diary Figure 4.1. Text and generated speech are coordinated through timed updates, with animated dialogue-panel transitions.*

![Highscore screen listing three locally stored scores.](assets/highscores.png)
{width="0.8"}

*Dev-diary Figure 5.1. Local persistence gives completed runs a replay objective.*

## Outcome and limitations

The team completed and published a browser-playable game with an intro, controllable descent, generated hazards and collectibles, damage and success endings, narrative milestones, and persistent local highscores. The dev diary documents the implementation through successive course milestones.

This project adds an interactive-systems perspective to my portfolio: continuous control, scene and state management, procedural content, and feedback integrated into a playable experience.

## Resources

- **[Play D.R.I.L.L. on itch.io](https://games-bond.itch.io/drill)**.
- **[Development diary](dev-diary.pdf)** report (in German).
