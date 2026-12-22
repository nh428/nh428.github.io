---
layout: post
title: 'Self-Driving Robot'
description: 'An autonomous ROS2 robot that maps a space with LiDAR SLAM and guides a person through it using a wearable tracker.'
image: /assets/img/thumbs/lidar.jpg
context: 'Spring 2026 to present. Started as a two-person final project for ECE 5725, Embedded Operating Systems.'
skills: ['ROS2', 'SLAM', 'LiDAR', 'Raspberry Pi', 'Python', 'Path planning', 'Motor control', 'CAD']
---

#### Objective
My mission was to design a device that helps the visually impaired navigate spaces where traditional guiding methods may not be practical. For example, in a lab or office where a person only walks around once in a while, a discreet, user-activated device may make more sense than the constant presence of a guide dog.

{% include fig.html src="proj-2/robot.webp" alt="Two-wheeled robot with a LiDAR module and Raspberry Pi" w="400" %}

#### Solution
The system has two parts: an autonomous robot that explores and maps a space, and a wearable that tracks a person's position and warns them if they drift toward an obstacle.

The robot uses a Raspberry Pi and a LiDAR module to run SLAM, mapping a space while it drives through it. Custom pathfinding algorithms steer it until the map is complete, and a safe path is planned through the result. The wearable is a Pi Zero with an IMU that follows the person by counting their steps, and it reports their position to the robot over Wi-Fi. If they stray from the path, a piezoelectric buzzer goes off until they are back on it.

I started this project with my classmate Kaelem Bent. I led the LiDAR, mapping, and robot side, and Kaelem led the wearable tracker and the wireless link. I have kept developing it since the course ended. Our [full course report](https://nh428.github.io/ECE_5725_FinalProject/#intro) has a more in-depth writeup.

{% include fig.html src="proj-2/overall_system_arch.webp" alt="System block diagram of the robot, LiDAR and ROS2 stack, wearable, and path monitoring" %}

#### Technicals

##### SLAM + LiDAR
I am using a SLAMTEC C1 LiDAR scanner with [Alex Karavaev's ros2_laser_scan_matcher](https://github.com/AlexKaravaev/ros2_laser_scan_matcher), a laser odometry module for ROS2 that uses CSM (canonical scan matching). The LiDAR node publishes to the odometry node, which feeds the SLAM node, which feeds my visualization software. I run the Pi headless over a DDS server to save as much RAM as possible for SLAM.

I am looking into optimizing this stack further. I have started rebuilding it to be closer to bare metal, and I am considering an FPGA to process sensor data with lower latency. The main hurdle is doing the scan matching math in Verilog, which I am chipping away at.

{% include fig.html src="proj-2/lidar_map.webp" alt="LiDAR map of a hallway with obstacles" cap="SLAM map of a hallway with obstacles." w="450" %}

##### Pathfinding
I wrote three pathfinding algorithms, each aimed at a different environment: open rooms, hallways, and mazes. Each one runs as its own ROS node and sends commands to the motor controller. They read the LiDAR scan as an array of distances and angles, run convolutions to compress it, then score possible directions using heuristics suited to the environment. The open room algorithm favors exploration, for example, while the hallway one favors moving forward. Other factors include distance to objects, turning angle, gap width, and how far the LiDAR can be trusted.

The chosen direction is a vector, which is converted to PWM signals for the left and right motors. Each algorithm can run continuously while the robot moves, or in a step mode that separates movement from calculation, which was a big help for debugging. This view in RViz2 shows the field of view cone, the top five target positions, and the final target vector.

<figure class="fig"><video width="400" height="344" src="/assets/img/projects/proj-2/pathfinding.mp4" autoplay loop muted playsinline controls aria-label="Pathfinding algorithm running live in RViz2"></video><figcaption>Pathfinding running live in RViz2.</figcaption></figure>

As a proof of concept, I also wrote an A* script that finds the best path from the robot's start to its end position once mapping is done. I tuned it to keep space around obstacles and limit the number of turns, so the path is easier for a person to follow. The wearable's position is then checked against that path.

{% include fig.html src="proj-2/path_overlay.webp" alt="Planned robot path compared with the tracked path of a person" cap="Planned path against the person's tracked steps." w="450" %}

##### Robot
The first robot was a simple flat frame with two drive wheels and a caster, carrying the LiDAR, Raspberry Pi, breadboard, battery pack, and two inexpensive motors. I designed the enclosures and mounts in SolidWorks. I have since moved to smaller N20 motors with built-in encoders for more precision, and I am working on a smaller, lighter frame that fits through tighter gaps.

##### Wearable Step Tracker
A BNO055 IMU connected to a Pi Zero measures acceleration, and peak detection picks out each step. The heading of each step tells us which way the person moved, which gives a running estimate of their position. It worked as intended, but was limited by time and the course's $100 budget. I am confident that a second version can be smaller and more accurate.

<div class="fig-row">
{% include fig.html src="proj-2/step_signal.webp" alt="Step signal with detected steps" cap="Detected steps." %}
{% include fig.html src="proj-2/xyz_acc.webp" alt="X, Y, and Z acceleration over time" cap="Raw acceleration." %}
</div>

#### What I'm improving
- **Mapping accuracy.** The new encoder motors are read by a dedicated ESP32 motor controller, running in parallel with the Pi. Having both encoders and LiDAR measure position, with less delay, should reduce the drift that builds up over time. Eventually I want the robot to run alongside its user almost indefinitely.
- **Smarter pathfinding.** I am writing a control unit that runs several algorithms in parallel, compares each one's planned path to the best path found so far, and favors whichever is doing best. The aim is for the robot to notice that it is in a hallway or a large room and act accordingly.
- **Usability.** I am redesigning the chassis to balance the weight and shrink its profile. For the wearable, I am looking at swapping the Pi Zero for a smaller ESP32-C3, and the loud buzzer for a discreet vibration motor.
