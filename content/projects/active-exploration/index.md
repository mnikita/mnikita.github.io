+++
title = "Active Exploration beyond System Identification"
weight = 4
date = 2025-09-01
draft = false
summary = "Extending ASID toward unsupervised skill discovery: parameter-selective exploration, six learned policy configurations, and simulation-based system identification with CEM and REPS."
categories = ["Robot Learning", "Robot Manipulation"]
tags = ["Robot Learning", "Reinforcement Learning", "Skill Discovery", "System Identification", "MuJoCo", "Soft Actor-Critic"]
main_image = "project_img.png"

[params]
featured = true
weight = 3
showInPostList = true

[[params.deliverables]]
name = "Research report"
url = "https://mnikita.github.io/irobman2-web/"
kind = "link"

[[params.deliverables]]
name = "Code"
url = "https://github.com/mnikita/irobman2"
kind = "code"
+++

**Nikita Maurer - Lab on Intelligent Robotic Manipulation II - PEARL Lab, TU Darmstadt - Summer 2025**

Can a robot discover different manipulation behaviors by choosing **which physical properties to learn about**?

I investigated this question by extending ASID's information-driven exploration objective with parameter-specific weights. In a simulated Franka Panda–rod environment, I trained policies to emphasize information about the rod's center of mass, friction, or mass while suppressing another component. The experiments produced contrasting interactions and exposed a central challenge: different reward weights do not necessarily produce disentangled skills.

**Highlights:** six policy configurations - SAC in MuJoCo - CEM/REPS identification comparison - reward-design and parameter-coupling analysis.

![A policy trained to emphasize center-of-mass information and suppress friction information interacts with a simulated rod.](inertia-friction.gif)

*Learned exploration in simulation: emphasizing center-of-mass information produces repeated rod rotation. The animation includes the trajectory's reward components.*

## What I contributed

- **Implemented and evaluated a weighted Fisher-information objective** for parameter-selective exploration.
- **Developed the system-identification implementation:** CEM and REPS optimizers, offline action replay, and an experimental policy-rollout alternative.
- **Engineered the learning signal:** parameter-specific information scaling, finite-difference settings, signed reward clipping, and proximity-based shaping to encourage interaction.
- **Ran and analyzed the experiments:** six pairwise weighting configurations, parameter-wise information traces, learned trajectories, and identification convergence.

I used the original ASID authors' publicly available exploration module as the starting point. My work focused on system identification, the objective extension for skill discovery with weight callibration and reward shaping, and experimental analysis.

## The idea: choose an information direction

ASID trains exploration policies to generate trajectories that reveal unknown dynamics. My extension asks whether changing the relative value of that information can produce different behaviors without specifying a task such as pushing or grasping.

The reward combines the diagonal Fisher-information components with signed weights. For example, **+1.0 for center-of-mass information and −0.5 for friction information** encourages interactions informative about one property while discouraging sensitivity to another. Swapping those weights reverses the preference.

I tested both directions for each pair among **center of mass, friction, and mass**, giving six separately trained policy configurations. The report calls the center-of-mass offset “inertia”; that label refers to the rod's mass-distribution parameter, rather than its complete inertia tensor.

| Stage | Purpose |
| --- | --- |
| Estimate sensitivity | Perturb simulated parameters and measure their effect on subsequent observations |
| Shape the intrinsic reward | Scale and weight each parameter's information contribution |
| Train with SAC | Learn interactions under the selected reward configuration |
| Inspect behavior and information | Check whether distinct motion reflects distinct parameter sensitivity |

The objective rewards physical information rather than a named manipulation task. It still uses access to simulator parameters and a hand-designed proximity term, so the exploration is not free of inductive bias.

## Results: contrasting interactions, incomplete disentanglement

### Center of mass versus friction

![Policy emphasizing friction information while suppressing center-of-mass information.](friction-inertia.gif)

*Reversing the information preference changes the interaction: the friction-focused policy brushes across the rod while producing little rod motion.*

The center-of-mass-focused policy repeatedly rotates the rod; the friction-focused policy shows surface-brushing behavior. These are qualitative examples of controllable exploration. Their training curves are unstable, so they do not establish a consistently reliable skill repertoire.

![Training return and parameter-wise information returns for the center-of-mass-focused policy.](inertia-friction-training.png)

*Inspecting the individual information signals helps explain behavior beyond a single scalar return. The blue arrow marks the evaluation checkpoint selected for animation.*

### A high reward does not prove a distinct skill

![Policy trained to emphasize friction information over mass information.](friction-mass.gif)

*The friction-versus-mass experiment reveals coupled responses: both information components rise together, despite their opposite reward weights.*

![Training curves for the friction-focused, mass-suppressed configuration.](friction-mass-training.png)

*This policy reaches a high return, but its component traces indicate that the objective has not cleanly separated the physical sensitivities.*

The friction-focused configuration reached a reported return around 10,000, yet mass and friction information followed similar trends. That is a useful negative result: optimizing the weighted scalar signal can succeed without achieving the intended behavioral distinction. The experiments did not verify the hypothesis that this weighting would discover grasping.

Across the remaining mass/center-of-mass pair, behavior and returns were also inconsistent. The full report presents all six configurations and their trajectories.

## Reproducing the identification stage

Before extending the objective, I evaluated active exploration and parameter fitting in the ASID rod environment.

![Four evaluation trajectories from the trained center-of-mass exploration policy, with their reward traces.](sysid-exploration.gif)

*Exploration learns to interact with the rod without receiving its true center-of-mass location as an observation; the blue sphere is a visualization aid.*

For identification, I created a reference trajectory in a separately configured simulator. The reference used a center-of-mass offset of −0.1 m and friction parameter 1.0; fitting began from +0.1 m and friction 3.0. This tests recovery from a substantial dynamics mismatch in simulation.

Each optimizer used **25 iterations with 96 candidate samples per iteration**. Offline fitting replayed the reference actions; the alternative reran the policy under candidate dynamics.

![Trajectory-mismatch objective across CEM and REPS identification variants.](sysid-objective.png)
{width="0.8"}

*REPS reduced the plotted mismatch from roughly 0.82 to 0.11 offline (about 87%) and 0.67 to 0.12 in the policy-rollout variant (about 82%). Offline fitting reached its plateau sooner. CEM retained substantially higher mismatch in this implementation.*

![Estimated center-of-mass and friction parameters across optimization iterations.](sysid-parameters.png)
{width="1.0"}

*The center-of-mass estimates approach the reference more closely than their initialization, but overshoot it. Friction estimates drift below the reference, with offline REPS approaching zero instead of the configured value 1.0.*

This demonstrates improved trajectory matching, while exposing a distinction between matching observations and recovering the true parameters. The friction drift warrants checking identifiability, optimizer bounds, and the objective. Physical-robot transfer was not evaluated; the CEM result also leaves open an implementation or tuning issue.

## Challenges

**Information components have different sensitivities.** A negatively weighted component could dominate the reward and teach the robot to avoid contact. Simple maximum normalization did not work well; parameter-specific scaling and finite-difference settings were more useful.

![A policy avoids interaction when negative information contributions dominate its reward.](information-imbalance.gif)

*An informative failure mode: the agent can improve its objective by avoiding the very interaction the experiment is meant to encourage.*

**Useful information requires contact.** I added a squared-distance penalty to encourage proximity to the rod. A small persistent term helped sustain interaction, but stronger shaping could favor proximity over informative behavior.

**Physical parameters are coupled.** Friction and mass can affect the same motion. Opposing weights therefore do not guarantee independent control over the resulting information signals. Future work could use off-diagonal Fisher terms or other coupling-aware objectives.

## Experimental scope and next steps

Each of the six skill policies was trained for **250,000 steps**, approximately **five CPU hours**, with 30-step episodes and a shared pretrained initialization. Evaluation occurred every 5,000 steps and averaged four parallel episodes. Skill-discovery runs used fixed dynamics and rod poses, rather than domain randomization; animated examples were selected from each policy's highest-return evaluation checkpoint.

The next questions are whether adaptive normalization stabilizes training, whether coupling-aware rewards yield more distinct behaviors, and whether the behaviors improve downstream learning. Longer runs, independent training seeds, randomized conditions, and downstream transfer tests would strengthen that evaluation.

**The outcome is a research prototype for steering information-seeking behavior, with clear examples of both behavioral variation and objective failure.** Downstream balancing, a validated grasping skill, and deployment on a physical robot were outside the evaluated scope.

## Resources and credits

- **[Full report and all animations](https://mnikita.github.io/irobman2-web/)**
- **[Project code](https://github.com/mnikita/irobman2)**
- **Author:** Nikita Maurer.
- **Context:** Lab on Intelligent Robotic Manipulation II, Summer 2025, PEARL Lab, TU Darmstadt.
- **Starting framework:** [ASID project](https://weirdlabuw.github.io/asid/) and [original exploration implementation](https://github.com/WEIRDLabUW/asid).

