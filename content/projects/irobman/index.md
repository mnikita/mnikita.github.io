+++
title = "Intelligent Robot Manipulation Project Lab"
weight = 2
date = 2025-03-01
draft = false
summary = "A vision-guided manipulation pipeline on the Franka Panda, with automatic build-site selection, three-point corner hypotheses, hierarchical perception, and recoverable task orchestration."
categories = ["Robotics", "Robot Manipulation"]
tags = ["Robotic Manipulation", "Computer Vision", "ROS", "MoveIt", "Franka Panda", "Task Planning"]
card_image = "demo-panda.png"

[params]
featured = true
weight = 2
showInPostList = true
center_figures = true

[[params.deliverables]]
name = "Project report"
url = "report.pdf"
kind = "pdf"

[[params.deliverables]]
name = "Demo video"
url = "#demo-video"
kind = "video"

[[params.deliverables]]
name = "Mid-term demo"
url = "#midterm-demo"
kind = "video"

[[params.deliverables]]
name = "Code"
kind = "code"
note = "forthcoming"
+++

{{< video src="irobman_demo_x3.mp4" id="demo-video" alt="Final real-robot demonstration of the cube-building pipeline, played at 3× speed." >}}

*Final demonstration (playback is accelerated 3×).*

{{< video src="pre-midterm_demo_small2.mp4" id="midterm-demo" alt="Mid-term real-robot demonstration of cube building, without hierarchical perception, adaptive grasping, or recovery." >}}

*Mid-term demonstration. This run has no hierarchical perception, no adaptive grasping, and no recovery.*

**Project Lab: Intelligent Robotic Manipulation - PEARL Lab, TU Darmstadt - Five-person team**

I developed key perception and orchestration components of a robotic manipulation pipeline that detects randomly placed cubes, selects a free building location, and assembles a target structure. The integrated system was demonstrated on a **real Franka Panda with a wrist-mounted ZED stereo camera**.


## My contributions

| Contribution | Problem it solves |
| --- | --- |
| **Automatic free-space detection** | Finds a building location from the current scene instead of relying on an empty, predefined spot |
| **Robust corner point detection** | Applies edge detection and filters for robust and accurate corner points |
| **Three-point corner hypotheses** | Constructs a fourth square corner from three candidates, reducing the candidate search needed for geometric face detection and yaw angle computation |
| **Image-based pose estimation** | Robust depth map lookups from detected corner points and image-camera-world conversion enabled picking up cubes |
| **Motion planning** | Adding walls to the motion planning scene, already built cubes or detected cubes and updating them, enabled safe trajectories and adaptive grasping |
| **Hierarchical perception and task queues** | Combines broad scene coverage with close-up pose estimates, then schedules scans and detected cubes separately |
| **State-machine orchestration and recovery** | Coordinates perception and motion, handles failures at the right level, and persists progress for restart |

These contributions formed the architecture and algorithmic core of my work within the team. The complete project also included pose-estimation alternatives, grasp execution, and structure generation.

## The task: perceive, choose, grasp, build

{{< side-figure src="pipeline-overview.png" alt="Overview of global scanning, local pose estimation, picking, and placing under a behavior layer.">}}


Random cube placement creates more than a detection problem. A building site may already be occupied; a distant camera view may give inaccurate poses; neighboring cubes may block the gripper; and a failed motion should not discard the entire building process.

The system addresses these dependencies through a **global scan → local scan → pick → place** loop. ROS actions separate detection and motion execution, while the behavior layer maintains the task state.

## 1. Choose where to build from the scene

A fixed build location can overlap randomly placed cubes. I used the image's edges as an occupancy cue, expanded them through dilation, and masked out table boundaries and unreachable image regions. A distance transform then selects the pixel with the largest clearance from marked occupancy.

![Detected cube centers, their cluster center, and the automatically selected build position.](global-detection.png)

*Global scan: red marks cube positions, orange marks the cluster center, and green marks the selected building location.*

![Masked occupancy edges alongside the distance transform used to locate free building space.](free-space.png)

*The largest-clearance point in the masked image becomes the structure's anchor. Stereo depth and frame transformations map it into the robot's world frame.*

This makes the build location responsive to the observed layout. A simple but effective image-space clearance heuristic.

## 2. Look globally, estimate locally

The global scan supplies coarse cube locations. The robot then approaches local viewpoints to estimate poses near the image center, where perspective effects are smaller. Cubes rejected near one view's edge can be revisited from a better scan position.

For square-face detection, my reduced corner search considers **triplets of candidate contour points**, constructs the fourth point, and scores the resulting quadrangle using edge lengths and angles. This exploits known cube geometry instead of independently enumerating every four-point combination and remains robust in cases where only three corner points are detected.

![Algorithm for constructing a fourth square corner from each candidate triplet.](corner-triplets.png)

*Three candidate points define a hypothesized square face. Geometric scoring selects a suitable quadrangle*

![Locally detected cube corners inside the central-view filter.](local-corners.png)

*The central-view filter focuses pose estimation on favorable viewpoints. The hierarchical scan process provides coverage beyond the current close-up view.*

The pipeline also handles missing stereo-depth values using the median of valid samples within a neighborhood or detected face. Camera intrinsics and ROS transforms connect image measurements to world coordinates.

### Measured perception accuracy

The team compared image/yaw, depth-based, and point-cloud/ICP pose methods against ArUco marker estimates. Under **good lighting**, the report gives the following average position-RMSE values:

| Method | All evaluated cubes | Centrally viewed cubes |
| --- | --- | --- |
| Image / yaw angle | 18.5 mm | **1.18 mm** |
| Depth-based | 13.3 mm | **2.32 mm** |
| Point cloud | 10.6 mm | **4.57 mm** |

For centrally viewed cubes, average yaw RMSE was 5.94°, 2.86°, and 3.39°, respectively. These results support the choice to separate scene discovery from close-up estimation. They describe the reported perception evaluation, rather than end-to-end placement accuracy.

![ArUco reference poses compared with estimated cube poses.](pose-comparison.png)

*Marker-based reference measurements make the perception comparison inspectable.*

## 3. Orchestrate the task with explicit queues

My behavior layer uses a SMACH state machine and three queues:

- **Local scan positions:** where the robot should inspect next.
- **Detected cube poses:** which observed cubes are available to manipulate.
- **Target cube poses:** which placements remain in the intended structure.

When detected cubes run out, the robot requests the next local scan. When scan positions run out, the system can request a new global scan, allowing additional cubes to be supplied without redefining the complete task. Already placed cubes are filtered from later detections using stored target poses.

![SMACH states, transitions, and the three task queues connecting perception and manipulation.](state-machine.png)
{width="0.9"}

*Queue state separates sensing progress from building progress. Successful placements advance the target queue; failed scans or picks can be skipped, while placement failures stop for intervention.*

A Detection Action Server handles perception requests; a Motion Action Server handles arm and gripper actions. This division lets task-level behavior request operations such as “pick cube” while primitive motion details remain in the execution layer.

![Detection and motion action servers connected to perception and pick-and-place states.](action-servers.png)
{width="0.7"}

*ROS action clients connect the behavior states to specialized execution servers, keeping orchestration independent of individual detection or motion routines.*

Progress, including the queues, is saved to disk. After a serious error, the system can reload that state and resume after operator intervention. This provides explicit restart behavior rather than requiring every build to begin with an empty task state.

## 4. Handle grasp constraints and structured placement

The integrated pipeline uses MoveIt planning-scene constraints, approach and retreat poses, and grasp checks. For clustered cubes, it represents neighbors as collision objects and tries a 90° gripper rotation if the initial descent cannot be planned. If neither grasp orientation is feasible, the cube can be skipped.

![Neighbor collision models, a blocked grasp attempt, and an alternative gripper orientation.](adaptive-grasp.png)

*Adaptive grasp planning: neighboring cubes can block the first approach; rotating the gripper provides another candidate without changing the cube target.*

The project also represents target structures as layered grids, generates a bottom-up placement order, and chooses gripper orientations using neighboring placements.

![Three example cube structures supported by the target representation.](structure-designs.png)

*The target representation supports several structure layouts.*

## Demonstrated outcome and lessons

**The final demonstration showed the integrated pipeline building a tower on the real Panda.** Beyond the demo, the report documents quantitative perception comparisons, automatic build-site selection, hierarchical task execution, and explicit failure-handling mechanisms.

The most useful engineering lesson was that perception quality depends on the robot's viewpoint, and successful manipulation depends on more than perception accuracy. Calibration checks found an approximately 1.5 cm systematic positioning offset and a roughly 1° table-frame tilt - large enough to matter despite central-view pose estimates.

The next improvements would be automated camera/robot calibration, integrated placement verification, and repeated end-to-end evaluation across layouts and lighting conditions. Placement verification was prototyped but was not integrated into the final pipeline.

## Resources and credits

- **[Report (PDF)](report.pdf):** detailed methods, perception evaluation, and system diagrams.
- **[Demo video](#demo-video) and [Mid-term demo](#midterm-demo)**
- **My role:** key perception and behavior architecture; free-space selection, three-point corner hypotheses, image-based pose estimation, hierarchical queues, and state-machine orchestration.
- **Team:** The Blockbusters, a five-person project team.
- **Lab:** PEARL Lab, TU Darmstadt.

