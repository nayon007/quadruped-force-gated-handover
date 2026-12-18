<div align="center">

# Bounded-Admittance Whole-Body Control with Force-Gated Object Handover for Quadruped Loco-Manipulation

**Md Hafizur Rahman, Muhammad Faizan Mysorewala, Ramy Rashad, Sami El-Ferik**

King Fahd University of Petroleum & Minerals (KFUPM) · University of Sharjah

![status](https://img.shields.io/badge/paper-under%20review-orange)
![venue](https://img.shields.io/badge/submitted%20to-Robotics%20and%20Autonomous%20Systems%20(Elsevier)-blue)
![stack](https://img.shields.io/badge/ROS%20Noetic-Gazebo%2011-lightgrey)

<img src="media/demo.gif" width="680" alt="One complete pick-and-handover trial">

<sub>One complete trial in simulation, played at 6x speed. The robot picks up a bottle, walks to the receiver,
holds the bottle out and lets go only when its wrist force shows that the receiver has taken it.</sub>

</div>

> **About this repository.** This is a project page for my master's research at KFUPM. It shows
> the method, the videos and the main results. The paper is under review, so the source code, the
> trial data and the manuscript are kept private for now. I will release them when the paper is
> published.
>
> **Follow-on work:** the branch [`b2-z1`](../../tree/b2-z1) shows the same controller moved to a
> second robot, the **Unitree B2 quadruped with a Unitree Z1 arm**, as a step towards real hardware.

---

## Video

<div align="center">
<a href="video/handover_supplementary_video.mp4">
<img src="media/video_thumbnail.jpg" width="720" alt="Supplementary video: click to play">
</a>

**[▶ Watch the supplementary video (2 min 46 s)](video/handover_supplementary_video.mp4)**

</div>

| Time | Chapter |
|---|---|
| 0:00 | Introduction and the problem |
| 0:18 | Framework |
| 0:29 | One complete handover |
| 1:00 | Perception |
| 1:10 | Study 1: bounded admittance on vs off |
| 1:36 | Study 2: weak receiver |
| 1:50 | Study 2: no receiver |
| 2:03 | Study 3: 1.2 kg payload |
| 2:22 | Results |
| 2:37 | Limitations |

---

## The problem

When a robot hands an object to a person, it should let go only **after the person has taken the
weight**. If it lets go too early, the object falls. If it never lets go, the person has to pull
it out of the gripper.

On a legged robot with an arm this is harder than on a fixed arm:

- The load change at the hand travels through the **floating base** down to the feet, so the
  whole body feels it.
- The **compliance** that keeps the robot balanced also changes the wrist force, and that wrist
  force is the signal that should trigger the release.

So the balance controller and the release decision cannot be designed separately. This work
designs them together.

## What the robot does

<p align="center"><img src="media/key_moments.jpg" width="100%" alt="Six key moments of one trial"></p>

1. **Stands up** from lying down.
2. **Finds and picks the bottle.** The wrist camera locates the bottle, and the arm grasps and lifts it (a, b).
3. **Finds the receiver and the table.** The head camera locates the receiver's hand and the table's front edge.
4. **Walks to the receiver.** It turns and steps to a stance that keeps its body a safe distance from
   the table, which stands in for the person, while the hand can still reach the delivery point (c).
5. **Holds the bottle out** in the receiver's grasp zone and waits (d).
6. **Releases on force.** When the receiver closes and takes the load, the wrist unloads, the
   release gate confirms the transfer and the gripper opens (e).
7. **Retreats** and returns the arm to where it started (f).

If nobody takes the bottle within a time limit, the robot puts it back on the table instead of
dropping it in the air. **The robot and the receiver do not exchange any messages.** The robot
learns that the receiver has taken the bottle only from the force it feels at its wrist.

## Method

<p align="center"><img src="media/framework.png" width="100%" alt="Framework block diagram"></p>

The system is one ROS control stack with five parts:

| Part | What it does |
|---|---|
| **Perception** | The wrist RGB-D camera finds the bottle. The head RGB-D camera finds the receiver's hand (YOLOv8 segmentation with a colour fallback) and measures the table edge from depth. |
| **Task supervisor** | Two state machines (below) run the pick and the handover. They choose where the robot should stand from the table gap and the arm's reach, and they enforce time limits so the robot never waits forever. |
| **Centroidal model predictive control (MPC)** | Plans the motion of the base, legs and arm together at 100 Hz over a 1 s horizon (OCS2), standing still or stepping in a trot. |
| **Whole-body control (WBC)** | A hierarchical quadratic program turns the plan into joint torques at 1 kHz. A Cartesian impedance law drives the arm, and a **bounded admittance** layer lets the arm and the base give way to an outside pull, but only within set limits. |
| **Force-gated release** | Watches the filtered wrist force while the robot holds the object out. When the wrist unloads in the direction of the receiver's pull and stays unloaded for a set time, it opens the gripper. |

**Why bounded admittance?** A stiff arm resists the receiver's pull, so the receiver cannot take
the weight and the wrist force barely changes. A fully soft arm would make the whole robot sway.
Bounded admittance sits between them: the arm and base yield to the receiver, so the load moves
to the receiver's hand and the wrist sees a clear unloading signal, but the yield is capped so
the robot stays balanced.

<p align="center"><img src="media/fsm.png" width="100%" alt="Pick and handover state machines"></p>

### What the robot senses during a handover

The video and the logged signals of one trial, frame by frame. While the robot holds the bottle
out, the wrist unloading signal stays flat. When the receiver closes and takes the weight, the
signal rises past the threshold, the gripper opens and the bottle stays in the receiver's hand.

<p align="center"><img src="media/handover_signals.gif" width="100%" alt="Video synchronised with the wrist unloading signal"></p>

## Evaluation

All experiments run in **Gazebo 11 / ROS Noetic** on a simulated **Unitree Aliengo** quadruped with a
**Kinova JACO2** arm. The receiver is a scripted robotic hand that stands in for a person's hand:
it reacts only to what a person would see (the bottle settling in its grasp zone).

**47 trials in three controlled studies**, each changing one factor and keeping everything else fixed:

| Study | Question | What changes |
|---|---|---|
| **S1** | Does the compliance layer matter? Does adding finger effort to the release rule help? | Bounded admittance on / off × two release rules |
| **S2** | Does the gate release only when the receiver really takes the load? | Receiver: normal, delayed, weak, absent |
| **S3** | What limits the mass the robot can hand over, and why? | Payload from 0.5 to 1.5 kg |

Every trial runs unattended in a fresh simulation and records a video, the settings and the key
signals. The outcome of a trial is read from where the bottle actually went, not from the
controller's own flags.

## Main results

- **Bounded admittance is what makes the handover work.** With it, **all 10 handovers transferred
  the load**. With it bypassed and everything else the same, **none did**: the stiff arm kept the
  closing receiver from taking the weight.
- **The release gate needs a filtered wrist force.** With the filter, the gate released only after
  the receiver had closed (except once, after the bottle had already slipped). It correctly
  **withheld the release** from a weak receiver that closed without taking the load, and from an
  absent receiver.
- **Compliance has a cost.** The same compliance let the bottle slip in the grasp during the carry
  in 11 of 21 attempts. Stiffening the arm during the carry and softening it only for the hold is
  the next step.
- **Balance was never the limit.** Grasp retention, the receiver's hold and arm sag set the payload
  limit, not the robot's balance.

<table>
<tr>
<td width="50%"><img src="media/ba_off_withheld.gif" alt="Bounded admittance off"><br><sub><b>S1, bounded admittance off.</b> The receiver closes, but the stiff arm keeps the load. The force evidence stays below the threshold and the gate correctly does not release.</sub></td>
<td width="50%"><img src="media/weak_receiver.gif" alt="Weak receiver"><br><sub><b>S2, weak receiver.</b> The hand closes only a quarter of the way and does not take the load. The release is withheld.</sub></td>
</tr>
<tr>
<td width="50%"><img src="media/payload_1p2kg.gif" alt="1.2 kg payload"><br><sub><b>S3, 1.2 kg.</b> The arm sags and the bottle stops out of the receiver's reach, so the receiver never closes and the robot returns the bottle to the table.</sub></td>
<td width="50%"><img src="media/no_receiver.gif" alt="No receiver"><br><sub><b>No receiver.</b> No release during the waiting time. The bottle is placed back on the table and the arm lifts clear.</sub></td>
</tr>
</table>

## Contributions

1. **A pick-and-handover framework for a quadruped manipulator** that combines camera perception,
   supervisory state machines, centroidal MPC, whole-body control with bounded admittance, and a
   force-gated release in one control stack.
2. **A force-gated release for legged handover**, and a test of when its force evidence can be
   trusted, with and without a receiver.
3. **Three controlled studies**, each changing one factor: the controller's compliance and release
   rule, the receiver's behaviour, and the payload.
4. **An explanation of why the system fails where it fails**, based on signals the controller does
   not write itself (where the bottle went relative to both hands, the planned stance and the
   hand's position error).

## Limitations

- All results are from simulation. Sensor noise, actuator dynamics and state estimation on a real
  robot will differ.
- The receiver is a scripted robotic hand, not a person. A person's timing and forces vary much more.
- Trial counts are small (five per condition in S1 and S2, three per mass in S3).
- The three-finger top grasp of a smooth bottle often lost it during the carry when the arm was compliant.

## What came next

The controller is being moved to the robots in our lab, a **Unitree B2 quadruped with a Unitree Z1
arm**. The same pick and handover now runs on the B2+Z1 in simulation with the compliant arm.
Videos and the step-by-step validation are on the [**`b2-z1` branch**](../../tree/b2-z1).

## Tools

ROS Noetic · Gazebo 11 · OCS2 (centroidal MPC) · hierarchical QP whole-body control · YOLOv8 · Python and C++

## Citation

The citation will be added here when the paper is published.

## Acknowledgement

Supported by King Fahd University of Petroleum and Minerals through the Interdisciplinary Research
Center for Smart Mobility and Logistics under Grant INML2627.

---

<sub>© 2026 the authors. All rights reserved. The videos and figures on this page come from a manuscript
under review. Please do not reuse them before publication.</sub>
