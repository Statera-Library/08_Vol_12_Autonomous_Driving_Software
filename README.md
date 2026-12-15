<!-- PAI-SG-LINKS:BEGIN -->
## Project Links

- [Project Portal](https://statera-library.github.io/#repo-08_vol_12_autonomous_driving_software)
- [Statera Library Portal](https://statera-library.github.io/)
<!-- PAI-SG-LINKS:END -->

# Autonomous Driving Software

> **Repository Status: Manuscript Upload in Progress**  
> The manuscript and technical materials for this repository are currently being prepared and uploaded. Please check back for updates.

## About This Volume

**Autonomous Driving Software** presents the system-level engineering foundations for autonomous ground vehicles and outdoor autonomous mobile robots (AMRs), from perception and environment interpretation through driving decisions and physically executable motion. A capable autonomy stack cannot be judged by an object detector, planner, or controller in isolation. Its performance depends on consistent sensor timing, reference frames, calibration, environmental understanding, reliable localization, behavior arbitration, kinematically feasible trajectory generation, closed-loop actuation, and supervision of failures or intended-functionality limitations. This volume organizes twelve manuscript chapters into a coherent software lifecycle and emphasizes explicit operational design domains, measurable integration contracts, degraded behavior, and traceable verification. The examples include outdoor service, patrol, and industrial mobility contexts. Concepts borrowed from automated road vehicles are presented as useful engineering references, not automatic declarations of SAE classification or road-vehicle homologation for every AMR platform.

**Chapter 01 — Autonomous Driving Fundamentals** establishes the conceptual scope of an automated driving system and the division of responsibility between the operator and automation. The manuscript introduces SAE J3016 Levels 0 through 5 as a road-vehicle framework whose distinctions may help engineers reason about outdoor AMR autonomy, without implying that those levels are a formal classification for all robots. The chapter connects automation concepts with the operational design domain (ODD), supervisory intervention, fallback behavior, and deployment limits. A robot's ability to follow a route does not by itself demonstrate autonomy under every weather, traffic, terrain, or pedestrian condition. Engineering requirements should identify which environmental conditions are supported, which functions run continuously, and which events demand a minimal-risk maneuver or operator assistance. By defining scope before implementing algorithms, teams obtain a measurable basis for architectural choices, test scenarios, and operational acceptance.

**Chapter 02 — AV Software Architecture** organizes the autonomous driving stack into device interfaces, synchronized sensor processing, perception, localization, environmental interpretation, behavioral decisions, trajectory generation, low-level control, and independent safety supervision. It emphasizes that timestamps, coordinate frames, calibration metadata, lifecycle management, and diagnostics form shared infrastructure across the entire pipeline. Cameras, LiDAR, radar, GNSS, IMUs, wheel encoders, and vehicle networks have different data rates and failure characteristics, yet downstream modules require a consistent estimate of the world. Well-defined contracts between software nodes should specify message validity, frame conventions, stale-data handling, resource limits, and degraded operating modes. This layered structure supports component substitution and regression testing, but integration tests must still verify end-to-end behavior under scheduling delays, partial sensor loss, and contradictory observations. The architecture is a means of controlling coupling and risk, rather than proof that any individual stack meets production safety requirements.

**Chapter 03 — Sensor Processing Pipeline** follows raw measurements from device drivers through decoding, filtering, calibration, temporal synchronization, coordinate transformation, and preparation for fusion. Camera frames, LiDAR packets, radar returns, GNSS fixes, inertial readings, and odometry cannot be treated as observations of one instant simply because they arrive together. Hardware or sufficiently controlled timestamps, clock discipline, buffering, interpolation, and motion compensation are essential when the platform moves during acquisition. Sensor extrinsics and intrinsic calibration determine whether observations align in a shared vehicle frame. Invalid ranges, dropped packets, out-of-sequence messages, temperature drift, mounting vibration, and changing exposure conditions must be represented in quality metadata and health monitoring. The chapter therefore treats latency distributions, throughput, and measurement uncertainty as engineering interfaces, not afterthoughts. A carefully designed pipeline enables perception and localization modules to distinguish genuine environmental changes from artifacts introduced by acquisition and transport.

**Chapter 04 — Drivable Area Estimation** studies the distinction between apparently empty space and terrain a particular robot can traverse safely. The original manuscript presents geometric ground segmentation, camera-based scene interpretation, free-space representations, occupancy information, and traversability reasoning. LiDAR height discontinuities and surface normals can identify obstacles and slopes, while image segmentation contributes appearance and semantic cues; neither modality eliminates uncertainty under occlusion or adverse conditions. Outdoor AMRs must consider vehicle dimensions, minimum ground clearance, wheel configuration, traction, surface compliance, curb height, loose terrain, standing water, and slope limits. Results should be expressed in consistent coordinates with uncertainty, confidence, and freshness information, allowing planners to reason conservatively when evidence is missing. A costmap or free-space polygon should not silently convert unobserved regions into safe routes. This chapter links sensor interpretation to physical mobility constraints and shows why traversability must be validated against actual platform behavior.

**Chapter 05 — Object Detection and Tracking** addresses the perception of dynamic and static actors in three-dimensional space. Its opening section introduces Bird's-Eye View (BEV), pillar-based, and voxel-based representations that organize LiDAR and other sensor features into spatial structures suitable for learned detection. A detector may estimate object class, location, dimensions, heading, and confidence, but a planning system also needs consistent identities, velocities, trajectories, and uncertainty over time. Tracking connects detections across observations through association, prediction, and state estimation; calibration and timing errors can cause track fragmentation, false motion, or duplicate objects. Pedestrians, vehicles, bicycles, barriers, and unfamiliar objects present different motion and appearance characteristics. Engineers should assess precision and recall as well as localization error, delay, false positives, track continuity, and performance in difficult illumination or weather. Perception outputs become useful only when their latency and confidence are propagated to prediction and collision-avoidance decisions.

**Chapter 06 — Behavior Planning** converts an interpreted scene and a mission objective into an explicit driving decision before a continuous trajectory is computed. The manuscript contrasts rule-based methods, learned decisions, and hybrid architectures. Typical behaviors include route following, yielding, stopping, negotiating an intersection, bypassing an obstacle, approaching a docking target, and entering a minimal-risk condition. A behavior planner consumes ego state, tracked objects, predicted movement, drivable-area constraints, map semantics, mission priority, and applicable operational rules. Finite-state machines, behavior trees, and decision logic offer traceable transitions, while learning-based methods may address complex interactions but require additional evidence of robustness and bounded behavior. Conflicting goals such as efficiency, progress, comfort, and safety should be resolved through explicit priorities. Engineers must verify transition guards, stale-information handling, operator overrides, and fallback paths, since a logically valid high-level decision can become hazardous if its environmental assumptions are incorrect.

**Chapter 07 — Trajectory Generation** translates a chosen behavior into a time-parameterized motion that can be executed by steering, drive, and brake systems. The source distinguishes a geometric path from a trajectory containing timing, velocity, acceleration, curvature, and possibly jerk. Polynomial curves, splines, lattice methods, and optimization-based formulations provide different ways to produce candidate motions; the selected method must respect the platform's kinematic and dynamic constraints. For outdoor AMRs, turning geometry, steering limits, braking distance, tire-ground interaction, payload stability, and available free space affect feasibility. Candidate trajectories should be checked against static obstacles, moving-object predictions, uncertainty margins, and the expected response time of the controller. The planner also requires a defined response to sudden obstacle appearance, stale localization, actuator saturation, or a change in ODD conditions. Smooth trajectories alone are not sufficient: realizable, collision-avoiding, temporally consistent motion must be demonstrated at the vehicle interface.

**Chapter 08 — Control Integration** closes the loop between planned motion and measured vehicle behavior. The manuscript begins with longitudinal and lateral control separation, where speed, acceleration, and braking are coordinated with heading, curvature, and cross-track tracking. A trajectory reference is compared with estimated pose, velocity, yaw rate, steering state, and other feedback before actuator requests are issued. This architecture must account for communication delay, sensor noise, actuator dynamics, saturation, tire or terrain conditions, and differing update rates across modules. Outdoor platforms may use differential drive, Ackermann steering, articulated steering, or independent multi-wheel steering, so control allocation and low-level interfaces must match the actual drivetrain. Supervisory limits should prevent commanded motion from exceeding validated speed, acceleration, steering, and braking envelopes. The chapter connects control laws with software contracts, watchdogs, and end-to-end testing so that an accurate simulated trajectory is not mistaken for guaranteed physical tracking performance.

**Chapter 09 — Safety and Redundancy** treats safe autonomous operation as a property of the complete perception–planning–control system. It introduces SOTIF considerations alongside fault detection, runtime supervision, redundant sensing, health monitoring, watchdogs, fallback behavior, and constrained operation. Functional safety generally addresses malfunctioning electrical or electronic behavior; SOTIF examines hazards that can arise from limitations of intended functionality even without an obvious component fault. Examples include a healthy camera that becomes ineffective under glare, a correct inference runtime that misinterprets an unfamiliar object, or a planner that acts on stale localization. Redundancy is useful only when failures are sufficiently independent and inconsistencies are detected; simply adding another sensor or computer does not establish safety. The design must define diagnostic coverage, degraded modes, emergency-stop authority, communication loss behavior, and acceptable stopping distances. Evidence from tests, analysis, field observation, and hazard reasoning is required before making operational safety claims.

**Chapter 10 — HD Map and Localization** explains how a structured environmental reference supports reliable vehicle pose estimation and semantically constrained route planning. The manuscript introduces NDS, OpenDRIVE, and Lanelet2 as map-format or ecosystem references and describes geometric, topological, and regulatory information such as paths, lanes, boundaries, stop locations, and right-of-way constraints. For an outdoor AMR, these concepts may be adapted to campuses, industrial sites, logistics yards, or other defined environments. Localization combines map observations with GNSS, inertial measurements, LiDAR, cameras, and wheel odometry, depending on sensor configuration and deployment needs. Coordinate reference systems, transformations, calibration, map freshness, and temporal consistency are critical when converting global route information to vehicle-local control targets. Engineers must treat localization confidence and map mismatch as inputs to operational decisions rather than assume a map is permanently correct. Route feasibility remains constrained by live obstacles and the platform's traversability characteristics.

**Chapter 11 — SOTIF and Safety Validation** develops the intended-functionality safety perspective into structured evidence and test planning. Its opening material discusses ISO 21448, intended behavior, foreseeable misuse, performance limitations, and the operational design domain. Unlike fault-focused analysis alone, SOTIF asks whether functioning sensing and decision algorithms can still produce hazardous behavior in unusual, ambiguous, or insufficiently represented conditions. The chapter's engineering implications include identifying triggering conditions, classifying scenarios, defining safety constraints, examining known and unknown unsafe situations, and reducing residual risk through design changes and evidence. Scenario libraries should include occlusion, unusual objects, weather, surface conditions, interaction with pedestrians, degraded sensor quality, and the transitions at ODD boundaries. Simulation, controlled test tracks, hardware integration, and real-world data each contribute different forms of evidence; no single test environment is complete. The manuscript provides educational context, not a claim of ISO certification, regulatory approval, or validated deployment safety.

**Chapter 12 — Outdoor AMR Case Studies** integrates the prior architecture in application-oriented scenarios, beginning with autonomous security patrol. A patrol AMR differs from a passenger vehicle because it combines repeated mission routes, event observation, anomaly reporting, access constraints, and remote fleet supervision. The case material describes a stack incorporating LiDAR, cameras, GNSS/RTK, IMU, odometry, localization, obstacle detection, traversability, behavior planning, trajectory generation, control, safety monitoring, and mission orchestration. Field operation additionally requires docking or charging workflows, network interruption handling, remote assistance, software updates, and secure audit trails. Operational boundaries must identify which speed, visibility, surface, weather, traffic, and pedestrian conditions are supported. A representative case should be evaluated using mission success, intervention frequency, tracking error, stopping distance, availability, and incident or near-miss evidence, along with defined failure-injection tests. These studies illustrate engineering integration patterns rather than documenting completed certification or production performance.

The engineering sequence across the volume moves from **understanding the operating domain** to **representing sensor observations**, **selecting safe behaviors**, **constructing feasible trajectories**, and **executing closed-loop motion**. Each handoff should expose units, timestamps, coordinate frames, validity, confidence, delay budgets, and failure responses. Source code and models alone are insufficient: reproducible datasets, scenario coverage, logging, runtime observability, simulation evidence, hardware tests, and on-site validation are required to understand the limits of the entire system. Safety monitoring should retain the authority to reject decisions or enter a minimal-risk condition when assumptions no longer hold.

Within the **Statera Library** and the **Physical AI Spider Grid (PAI-SG)**, the robotics software stack aligns with **Edge AI**, **On-Premise AI**, and **Cloud AI** responsibilities. Edge intelligence provides physically situated perception, time-critical planning, control, and safety interfaces. On-Premise AI can support simulation, fleet-specific data processing, coordinated model evaluation, and engineering validation, while Cloud AI can support large-scale model development, shared knowledge, and cross-site fleet analysis. These capabilities complement, but cannot replace, local execution and independent safety mechanisms. This repository is a technical manuscript and educational reference; its presence does not certify any product, satisfy ISO 21448 or ISO 26262 by itself, or establish that a particular robot meets regulatory or operational safety acceptance criteria.

---

## Chapter Directory

- [Chapter 01 — Autonomous Driving Fundamentals](Chapter_01_Autonomous_Driving_Fundamentals/)
- [Chapter 02 — AV Software Architecture](Chapter_02_AV_Software_Architecture/)
- [Chapter 03 — Sensor Processing Pipeline](Chapter_03_Sensor_Processing_Pipeline/)
- [Chapter 04 — Drivable Area Estimation](Chapter_04_Drivable_Area_Estimation/)
- [Chapter 05 — Object Detection and Tracking](Chapter_05_Object_Detection_and_Tracking/)
- [Chapter 06 — Behavior Planning](Chapter_06_Behavior_Planning/)
- [Chapter 07 — Trajectory Generation](Chapter_07_Trajectory_Generation/)
- [Chapter 08 — Control Integration](Chapter_08_Control_Integration/)
- [Chapter 09 — Safety and Redundancy](Chapter_09_Safety_and_Redundancy/)
- [Chapter 10 — HD Map and Localization](Chapter_10_HD_Map_and_Localization/)
- [Chapter 11 — SOTIF and Safety Validation](Chapter_11_SOTIF_and_Safety_Validation/)
- [Chapter 12 — Outdoor AMR Case Studies](Chapter_12_Outdoor_AMR_Case_Studies/)

---

# Statera Working Group — Physical AI Knowledge Initiative

## About This Working Group

The **Statera Working Group** is an open technical knowledge initiative focused on **Physical AI, autonomous robotics, embodied intelligence, robot software, AI infrastructure, and intelligent mobility systems**. It develops structured technical manuscripts and engineering references that bridge fundamental research, simulation, and practical implementation.

The **Statera Library** organizes these materials into topic-specific repositories to make engineering knowledge accessible for education, reproducible experiments, and technical collaboration. The initiative is coordinated by **Richard Minsoo Go** and encourages interdisciplinary contributions from robotics developers, software architects, autonomous-driving specialists, and AI researchers.

---

## Physical AI Spider Grid (PAI-SG)

![Physical AI Spider Grid](assets/Spider_Grid.png)

The **Physical AI Spider Grid (PAI-SG)** connects physical robotic systems with **Edge AI**, **On-Premise AI**, and **Cloud AI**. Edge AI supports local sensing, control, and physically deployed intelligence. On-Premise AI supports engineering validation, AI development, cross-robot learning, and collective computing. Cloud AI supports shared knowledge, large-scale collaboration, and lifecycle coordination. Autonomous driving software connects sensor information, scene understanding, behavior decisions, trajectory generation, and closed-loop control. Fleet knowledge and AI development may be shared across the grid, while time-critical vehicle safety remains the responsibility of on-robot controllers and validated local infrastructure.

---

## Global Collaboration

The Statera Working Group welcomes robotics engineers, simulation developers, physical-AI researchers, educators, academic groups, and technical organizations interested in creating interoperable, measurable, and reproducible engineering foundations. Contributions should respect organizational confidentiality, intellectual property, and the boundaries between research demonstrations and validated products.

---

## Research, Contribution, and Donation

The materials in this repository support technical education, engineering research, and interdisciplinary knowledge exchange. Research contributions, technical partnerships, sponsorship, and donations supporting the broader initiative are welcome.

---

## Contact

**Richard Minsoo Go**  
Statera Working Group

**Personal / Research Contact:**  
[gominsoo888@gmail.com](mailto:gominsoo888@gmail.com)

**Professional / Business Contact (Hills Robotics):**  
[minsoo.go@hillslogis.com](mailto:minsoo.go@hillslogis.com)

**LinkedIn:**  
[Richard Minsoo Go](https://www.linkedin.com/in/ACoAAE9zpOEBysVwMVitPiTSBZFTYakIHHJ9yEo)

---

**Physical AI Spider Grid (PAI-SG)**  
*Connecting Physical Intelligence — From Edge to Collective Intelligence — For a Smarter Real World*

**Many Robots · One Intelligence · A Smarter Tomorrow**
