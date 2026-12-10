---
layout: project
title: Sphero 2.0 Dissection
description: Exploring the System Dynamics of a Sphero Robot
technologies:
  - MATLAB
featured: false   # change to true to always show this project on your home page
image: /assets/images/sphero_cover.jpg
imagealt: Sphero 2.0 SPRK+ Version
---

## Project Overview

MAE 3260 – Fall 2026 | Cornell University

The objective of this project was to study the Sphero Robot, which is a small robotic ball that can be controlled through a mobile device. The Sphero was dissected to better understand its internal components, including its motors, sensors, and driving mechanism. Using system dynamics concepts learned throughout MAE 3260, a mathematical model and block diagram was developed, system parameters were estimated, and the steady-state behavior of the system was analyzed.

## List of MAE 3260 skills and concepts explored
- Steady State Behavior 
- Block Diagrams 
- System Parameter Estimation  
- Feedback Control

## Dissection and Overview

The Sphero 2.0 is a spherical robot that can be controlled through a mobile device. Unlike remote-controlled vehicles, the Sphero had its entire driving mechanism within the spherical shell. The robot moves using two internal motor-driven wheels. They work by applying a force to the inside of the shell, causing it to rotate and move along a surface. By controlling the motion of the motors, the robot is able to change its speed and direction. 

While doing our dissection, we aim to gain a better understanding of the internal mechanical and electrical components and how they work together to produce motion. Through this report we plan to develop a simplified mathematical model of the system by using a first-order ODE and its corresponding transfer function. We will also create block diagrams, look into feedback control and how it can be used to maintain the desired speed and direction and also consider how the extremal disturbances such as friction affect the performance of the system.

## Components

![Sphero Components]({{ "/assets/images/sphero-components.png" | relative_url }})

*Figure 1. Components of the Sphero 2.0, labeled.*

![Sphero Charging pad Components]({{ "/assets/images/sphero-charging-pad.png" | relative_url }})

*Figure 2. Components of the Sphero 2.0 charging pad, labeled.*

### Component Descriptions
Outer shell: Protects the internal components and also acts as the rolling surface of the robot.

Spring-loaded stabilizing arm: Provides the contact between the internal driving mechanism and the outer shell, helping stabilize.

Drive wheels: They work in translating the rotational motion produced by the motors to the inside of the spherical shell.

Dual brushed DC motors: Generate the torque necessary to move the robot. Also allow for the changing in speed and the direction.

Inductive charging coil: Allows the robot to receive power from its charging station.

Battery packs: Store and supply electrical energy to the motors and electronic components.

Main circuit board: Processes user inputs and sensor information. It also controls the operation of the motors.

Internal casing: Holds the mechanical and electrical components in place and maintains their alignment.

Bottom casing: Encloses and protects the electrical components of the charging station.

Small circuit board and charging coil: Supply and regulate the power used for inductive charging.

Plastic bottom stand: Provides structural support for the charging station.

Weights: Add mass to the base to prevent unwanted movement and improve stability.

## Mathematical Modeling

We chose to model the Sphero as a simplified rotational system driven by a motor torque (Tm). The system is characterized by a rotational moment of inertia (J) and a viscous damping coefficient (b) to account for mechanical losses, for example, bearing friction. It also experiences an external disturbance torque (Td) which represents additional resistance that can be caused by changes in surface conditions (such as moving from a smooth surface onto carpet), inclines, or other external forces. We assume these disturbances are applied through the external shell and internal drive mechanism to the motor shaft. Assuming rigid-body rotation and neglecting the electrical dynamics of the motor, the system is modeled as a first order ODE with respect to angular velocity. 

![Simplified Mechanical Model]({{ "/assets/images/mechanical-model.png" | relative_url }})

*Figure 3. Diagram of simplified first order mechanical model.*

Below in Figure 4 is the transfer function derivation for our system. The transfer function was obtained by applying the Laplace transform to the governing equation under zero initial conditions. The disturbance torque Td was set to zero to isolate the relationship between the driving torque and the angular velocity of the Sphero. The resulting transfer function represents a first order system with one real pole and no finite zeroes. For positive values of rotational inertia and damping, the pole lies in the left half of the s-plane, indicating that the open-loop system is stable.

![Transfer Function Derivation]({{ "/assets/images/transfer-function.png" | relative_url }})

*Figure 4. Transfer Function Derivation for Simplified Model.*

Below in Figures 5 and 6 are the open-loop block diagrams for our mechanical model, with and without disturbances.

![Open Loop Block w D]({{ "/assets/images/open-loop.png" | relative_url }})

*Figure 5. Open-loop block diagram without disturbances.*

![Open Loop Block w/o D]({{ "/assets/images/open-loop-d.png" | relative_url }})

*Figure 6. Open-loop block diagram with disturbances.*

## Feedback Control

Depending on the intention of using a sphero, as we have learned that you can use an app to play games with it. This made us think that it most likely has some type of feedback control and if it didn’t here were how it might be implemented. 

One of the potential goals accomplished by adding a feedback control system to a Sphero would be following a specific trajectory.

Without a feedback system (open-loop system), the Sphero could drift due to:
Uneven surfaces
External disturbances or collisions
Small variations in the motors or battery voltage

Implementing a feedback control system helps remove the small errors and correct the disturbances that may occur by measuring the Sphero’s actual behavior and reacting to it. 

![Block Diagram of basic Feedback Control]({{ "/assets/images/feedback-block.png" | relative_url }})

*Figure 7: Block Diagram of Basic Feedback Control.*

Using a similar model as shown above, the controller could be able to improve stability, reduce tracking errors, and reject disturbances all of which could be beneficial when playing games with the Sphero and would potentially increase the number of games that can be made for the Sphero. 

We looked at two models of controllers that could be useful in implementing in the Sphero 2.0, a PID control and a differential-drive control which have both been used in similar applications.
