+++
title = "Adapting Shape Assembly of Robot Swarms"
weight = 3
draft = false
summary = "From swarm control theory to mobile robots: mean-shift assembly, dynamic targets, and onboard obstacle avoidance, evaluated in 50-robot simulation and physical Pi-puck experiments."
categories = ["Robotics"]
tags = ["Swarm Robotics", "Distributed Control", "Motion Control", "Sim-to-Real", "Webots"]
date = 2025-09-01
main_image = "led_star.png"

[params]
featured = true
weight = 1
showInPostList = true

[[params.deliverables]]
name = "Code"
url = "https://github.com/mnikita/shape-assembly-public"
kind = "code"

[[params.deliverables]]
name = "Paper"
url = "drs_paper.pdf"
kind = "pdf"
+++

**Distributed Robotics Project by Nikita Maurer and Matheus Latorre Cavini**

We built a swarm shape-assembly system that lets mobile robots organize into a target region without assigning individual destinations. Starting from a published mean-shift controller, I adapted the method to differential-drive Pi-pucks, integrated infrared obstacle avoidance, and developed the software for defining, scheduling, and executing changing formations.

**Highlights:** 50-robot simulation - approximately 90% star coverage in 20 s - dynamic R → O → B reconfiguration - sensor-based obstacle avoidance - physical swarm experiments.


![Video shows progression from static assembly to changing shapes, obstacle interaction, and physical robots. Label simulation, hardware, and any playback speed changes.](demo.mp4)

## Why shape assembly?

A shape can specify a region for a swarm to occupy, rather than a fixed formation with a destination assigned to each robot. Local redistribution then allows the swarm to spread into gaps and respond to a changing target without solving a new global assignment problem.

The practical challenge is making those rules work on robots that must turn before driving sideways, sense nearby obstacles imperfectly, and coordinate through limited neighbor information. This project connects a published swarm-control method to that implementation problem.

## What we built

- **Swarm controller:** reimplemented shape entry, mean-shift exploration, and neighbor interaction; connected image-grid occupancy to robot poses and wheel commands.
- **Platform adaptation:** converted planar velocity commands into differential-drive control and integrated an adapted Bubble Rebound maneuver using eight infrared proximity sensors.
- **Dynamic-shape infrastructure:** built a keyframe scheduler, shape-pose interpolation, shape switching, and a broadcast service with locally cached shape grids.
- **Authoring and observability:** implemented a PyQt5 shape editor and LED feedback for robot state, position, and speed.
- **Evaluation:** implemented and analyzed simulation experiments for static coverage, shape reconfiguration, and moving targets with obstacles, alongside physical Pi-puck deployment and testing.


## How the controller works

Each robot combines three local velocity components:

1. **Enter:** approach the desired region using a grayscale boundary expansion of the target image.
2. **Explore:** move toward a high density of nearby unoccupied target cells, creating room for robots behind and redistributing into gaps.
3. **Interact:** repel nearby robots and align motion with neighbors. In obstacle scenarios, add an evasion component from onboard proximity readings.

For obstacle evasion, the eight sensor readings form a weighted proximity vector. The controller selects a perpendicular direction that best agrees with the intended motion, allowing it to steer around an obstacle rather than only retreat from it. The combined command is mapped into wheel speeds using heading and position errors.


![Shape entry brings robots into the target; mean-shift exploration redistributes them toward gaps; interaction regulates separation and collective motion.](control_terms.png)
{width="0.75"}


### Communication and the main loop

The architecture separates **shared task information** from **per-robot motion decisions**. The Global Shape and Positioning System supplies localization and the target's shape, pose, and motion. Each robot then repeats the same conceptual loop:

![Overview](overview.png)
{width="0.8"}


Shape images are distributed once and cached locally. Runtime messages identify the active shape and update its pose and dynamics, avoiding repeated transmission of full image grids. The motion policy uses neighborhood information; the evaluated system still depends on shared localization and shape infrastructure. Physical poses come from camera-based ArUco tracking.

### What extends the starting method?

The starting point is [Sun et al.'s mean-shift shape-assembly method](https://doi.org/10.1038/s41467-023-39251-5). Shape entry, gap-seeking exploration, interaction, and moving-shape behavior originate in that work.

Our contribution is the **Pi-puck implementation and adaptation** in python: differential-drive execution, onboard IR-based evasion, a modular communication/control architecture, dynamic-shape scheduling, and evaluation across simulation and hardware. We also implemented the supporting shape editor, grid/world transformations, and visualization tools. These form a working experimental system around the controller.

## Results: from assembly to adaptation

### 50 robots assemble simple and complex shapes

Static experiments used random, collision-free starting positions in a 3 × 3 m simulated arena.

| Target Shape | Coverage | Approximate time | Additional finding |
| --- | --- | --- | --- |
| Star | 90% | 20 s | Entering rate reaches 100%; distribution-uniformity error approaches 0.03 around 30 s |
| Snowflake | 80% | 40 s | Coverage and distribution stabilize despite a more complex boundary |

The star result demonstrates both attraction into the target and redistribution within it. The uniformity measure approaches zero as spacing becomes more even. Entering rate and coverage capture different outcomes: all robots can enter the shape while some target regions remain unoccupied.

![Fifty robots self-organize into a star at 0, 5, 10, and 25 seconds.](white_star_edit.mp4)
{width="1.0"}

![Fifty robots self-organize into a snowflake at 0, 5, 30, and 60 seconds.](snow.png)
{width="1.0"}



### The swarm reconfigures when the task changes

A 50-robot experiment switched the target through **R → O → B**, changing both geometry and position over three 120-second stages. Robots reorganized using the same local controller, without per-robot destination assignments. The O retained gaps, showing how geometry and initialization affect convergence.


![One controller handles successive changes in target geometry and position. Snapshots show 0, 120, 240, and 360 seconds.](rob.png)
{width="1.0"}

### Obstacle avoidance works alongside a moving target

In a separate 2 × 1 m simulation, four robots followed a translating cross over a 10-second sequence while navigating obstacles. The illustrated run showed successful obstacle evasion without observed collisions. Robots nevertheless lagged behind the moving target near obstacles and did not remain within its region.

This experiment demonstrates integration of proximity sensing and shape control, and exposes the tradeoff between local avoidance and formation tracking.


![At 0, 5, and 10 seconds, robots steer around obstacles while the cross moves right. The sequence shows both obstacle clearance and growing tracking lag.](obs_new.png)
{width="1.0"}

### Deployment on physical Pi-pucks

We deployed and tested the system on physical robots, including groups larger than the eight-robot evaluation presented in the report. In that documented trial, eight Pi-pucks attempted a donut shape in a 2 × 1 m arena.

Most robots reached and distributed within the target's inner region, and state-based LED feedback reflected their position relative to the shape. Collisions and clustering around entry points prevented stable, complete assembly. The trial demonstrated execution of the integrated system on hardware and identified where further control and sensing work was needed.


![Eight-robot donut trial at 0, 10, and 40 seconds. LED feedback exposes the evolving robot states; clustering and incomplete coverage reveal deployment limitations.](real.png)
{width="1.0"}


## Potential application: coverage in a GPS-denied cave

A future application is deploying a swarm into a cave chamber for distributed inspection or environmental sensing. A traversable region from a map or exploration frontier could be represented as a target shape in a shared local coordinate frame. Shape entry would draw robots into that region; mean-shift exploration would redistribute robots toward areas not currently occupied by teammates, helping avoid crowding at the entrance; local avoidance would handle nearby robots and rock surfaces.

This would require replacing external camera tracking with relative localization or collaborative SLAM, updating the target as free space is discovered, and adding explicit communication-connectivity constraints. Velocity alignment encourages coordinated movement, but the implemented controller does not guarantee that the communication graph stays connected. Target-cell vacancy also describes current robot occupancy, and not memory of which areas have already been explored. Persistent exploration would need that additional map state.

## Lessons and next steps

The strongest simulation results came from coordinated local behavior, while deployment exposed the importance of the motion layer beneath it. Differential-drive robots repeatedly turn to realize planar commands, and obstacle evasion can compete with target tracking. Hardware performance was also sensitive to gains and proximity noise.

My next steps would be to evaluate a kinematics-aware local controller, filter proximity measurements, and measure collision rate and tracking error across repeated trials. A learned residual or local policy would be a useful research direction for adapting motion to sensing and actuation errors while retaining the swarm-level objective.

## Resources and credits

- **Code:** [shape-assembly-public](https://github.com/mnikita/shape-assembly-public)
- **Paper:** [*Adapting Shape Assembly of Robot Swarms*](drs_paper.pdf)
- **Lab:** Resilient Cyber-Physical Systems research lab, TU Darmstadt.
- **Method:** Sun et al., [*Mean-shift exploration in shape assembly of robot swarms*](https://doi.org/10.1038/s41467-023-39251-5), Nature Communications (2023).