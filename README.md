<div align="center">

# Moving the force-gated handover controller to a Unitree B2 + Z1

**Md Hafizur Rahman** · King Fahd University of Petroleum & Minerals (KFUPM)

![status](https://img.shields.io/badge/simulation-complete-brightgreen)
![hardware](https://img.shields.io/badge/real%20robot-in%20progress-orange)
![stack](https://img.shields.io/badge/ROS%20Noetic-Gazebo%2011-lightgrey)

<img src="media/b2z1/step1g_ba_handover.gif" width="680" alt="B2+Z1 pick and handover with a compliant arm">

<sub>Unitree B2 + Z1 in simulation, running the full task with MPC, whole-body control and bounded admittance on
the Z1: lie down → stand → pick (wrist rolled 90°) → search turn → walk to the receiver → hold out →
force-gated release → retreat.</sub>

</div>

> **About this branch.** The [`main` branch](../../tree/main) describes the method from my paper
> (under review), tested on a simulated Unitree Aliengo with a Kinova JACO2 arm. This branch shows
> the follow-on work: moving the same controller to the **Unitree B2 quadruped and Unitree Z1 arm**
> in our lab, as the step before real-hardware tests. The code is private until the paper is
> published; this page shows the method, the videos and the results.

---

## Videos

| | Video | What it shows |
|---|---|---|
| ▶ | [**Handover, compliant arm**](video/b2z1/b2z1_handover_compliant_arm.mp4) (2:07) | The full pick and handover on B2+Z1 with bounded admittance on the Z1. The body absorbs the receiver's pull. |
| ▶ | [**Handover, stiff arm**](video/b2z1/b2z1_handover_stiff_arm.mp4) (1:57) | The same task and scene with a stiff arm, for comparison. |
| ▶ | [**Stand, reach, walk, turn**](video/b2z1/b2z1_stand_reach_walk_turn.mp4) (1:21) | The basic test sequence every controller change had to pass first. |

All videos are screen recordings of Gazebo. The text bar at the top shows the simulated time,
the current task stage and the gait.

## Why move to a new robot

The paper's results are all from simulation on a robot we do not have. To test with people, the
controller has to run on the robot we own. The B2+Z1 is very different from the paper's robot:

| | Paper robot | Lab robot |
|---|---|---|
| Quadruped | Unitree Aliengo | Unitree **B2** (74.4 kg with the arm) |
| Arm | Kinova JACO2, 3-finger hand | Unitree **Z1**, single-jaw gripper |
| Wrist force/torque sensor | yes | **no** (the force must be estimated from joint torques) |

A heavier robot, a smaller arm with a different reach, and a gripper with one moving jaw meant
that the scene, the grasp, the gains and parts of the controller all had to change.

## How I approached it: one step at a time

I split the work into small sub-steps. Each sub-step has a numeric **pass limit**, and a change
is accepted only when every earlier sub-step still passes. Every run is recorded (video, key
frames, plots, terminal output), including the failed ones.

| Sub-step | What happens | Pass limit | Result |
|---|---|---|---|
| Stand-up | joint-PD stand-up from lying, no MPC | height 0.56 ± 0.02 m, tilt < 1.1° | 0.554 m, 0.07° |
| Stand | MPC + whole-body control take over | height ± 0.02 m within 5 s, tilt < 2.9° | 0.553 m, 0.4° |
| Hold | stand still for 10 s, arm at home | drift < 2 cm, tilt < 1.15° | 0.6–0.7 cm, 0.33° |
| Reach | gripper ± 10 cm forward / left / right / down, body still | gripper error < 3 cm after 5 s | 0.1–0.4 cm |
| Walk | trot 1 m at 0.25 m/s while carrying the arm | ≥ 0.9 m, tilt < 5.2° | 1.01 m, 1.4–1.7° |
| Turn | 90° on the spot | yaw error < 0.1 rad | 0.002 rad |
| Compliance | 20 N push on the Z1 wrist, standing and walking | stays up, arm yields and returns | ✅ |
| **Handover** | **the paper's full pick and handover** | **receiver holds the bottle at the end** | ✅ |

<p align="center"><img src="media/b2z1/step1_final.gif" width="640" alt="Stand, reach, walk and turn"><br>
<sub>The basic sequence: lie → joint-PD stand-up → MPC + whole-body control take over → hold → four arm reaches → walk 1 m → turn 90°.</sub></p>

<p align="center"><img src="media/b2z1/step1_final_sheet.png" width="100%" alt="Twelve frames of the basic sequence"></p>

The first recorded attempt, before any of the fixes, for comparison:

<p align="center"><img src="media/b2z1/step1_first_fail.gif" width="480" alt="First attempt: the robot falls"></p>

Getting from that first attempt to the final result took **131 recorded runs**. I documented
**58 distinct failures**, each with its cause and fix. Some examples:

- The B2 is about three times heavier than the paper's robot, so the base admittance gains had to be scaled with the mass ratio.
- During walking, the base admittance pulled the body towards the final target and fought the MPC's plan (10.6° tilt). The fix is a **walking-aware** admittance: while a step is planned, the base follows the MPC plan and only the arm stays compliant.
- The Z1's single jaw cannot wrap around a bottle like the JACO2's three fingers. The arm now **rolls its wrist 90°** so the jaws close sideways around the bottle's centre of mass.
- The Z1's wrist joint limit keeps the gripper level only above a certain height, so the table, the bottle position and the body height were re-derived for this robot.

## Compliance on the Z1

The same 20 N push on the Z1 wrist for 2 s, with three controllers. With bounded admittance the
gripper yields about three times more than with the stiff controller and returns once the push
ends, while the robot stays balanced.

<p align="center"><img src="media/b2z1/push_compare.png" width="85%" alt="Gripper displacement under the same push"></p>

## The handover on B2 + Z1

The paper's pick and handover logic runs unchanged. Everything specific to the robot goes through
a separate **robot profile**, so the paper's experiments still reproduce on the original robot.

| Delivery: waiting for the receiver | What the head camera sees |
|---|---|
| <img src="media/b2z1/step1g_ba_wait_receiver.png" width="420"> | <img src="media/b2z1/step1g_ba_head_camera.png" width="320"> |

**Compliant arm vs stiff arm, same task and scene:**

| | **Bounded admittance on the Z1** | Stiff arm |
|---|---|---|
| Outcome | ✅ transferred | ✅ transferred |
| Largest body tilt in the whole trial | **2.0°** | 12.7° |
| Peak wrist force while the receiver takes the bottle | **26.7 N** | 39.2 N |
| Base motion while the receiver pulls | **0.9 cm** | 2.0 cm |
| Receiver closes → robot releases | **3.0 s** | 6.5 s |
| Signal-to-noise of the unloading signal | **56** | 5.4 |
| Peak arm torque / Z1 rating | 0.89 | 1.00 (saturated) |

With the compliant arm, the receiver's pull is taken up by the arm and the base together: the body
barely tilts, the wrist force stays lower, and the release gate sees a much cleaner unloading
signal, so it releases about twice as fast. This is the behaviour the paper's controller is
designed to give, now on the B2+Z1.

<table>
<tr>
<td width="50%"><img src="media/b2z1/step1g_ba_handover.gif" alt="Compliant arm"><br><sub><b>Compliant arm</b> (bounded admittance).</sub></td>
<td width="50%"><img src="media/b2z1/step1g_stiff_handover.gif" alt="Stiff arm"><br><sub><b>Stiff arm.</b> Same task; the body tilts much more and the arm saturates its torque.</sub></td>
</tr>
</table>

## Towards the real robot

| Step | What | Status |
|---|---|---|
| 1 | B2+Z1 in simulation: stand, walk, compliance, full handover | ✅ complete |
| – | Laptop ↔ robot network; reading the robot's joints, IMU and battery at 500 Hz | ✅ done on our robot |
| 2 | Z1 alone on a bench: torque control, compliance, release from an estimated wrist force | next |
| 3 | Z1 mounted on the real B2 | planned |
| 4 | Full MPC + whole-body control on the real B2 | planned |

What still has to be built before the first real test:

- **State estimation.** In simulation the controller reads the true robot state. A leg-kinematics + IMU estimator is needed.
- **Hardware interface** for the B2 and the Z1 in one control loop.
- **Force without a sensor.** Our Z1 has no wrist force/torque sensor, so the release gate has to use a wrench estimated from the arm's joint torques, together with the gripper effort.
- **Realistic actuators in simulation** (motor limits, delays, noise) to reduce the sim-to-real gap.

## Tools

ROS Noetic · Gazebo 11 · OCS2 (centroidal MPC) · hierarchical QP whole-body control · Unitree SDK2 · Python and C++

---

<sub>© 2026 Md Hafizur Rahman. All rights reserved. The method shown here belongs to a manuscript under review.
Please do not reuse the videos and figures before publication.</sub>
