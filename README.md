Applied Robotics Track
# 🛸 Hands-On Drone Engineering Curriculum

**Build. Fly. Localize. Control. Autonomize.**

A practical, engineering-first curriculum designed to take learners from **drone fundamentals to autonomous robotic flight systems**, with strong emphasis on **hands-on building, real hardware, real control loops, and real-world constraints**.

---

## 🎯 Course Philosophy
This course is **not simulation-only** and **not theory-only**.

You will:
- Build real drone subsystems
- Work with real sensors and flight controllers
- Implement real control loops
- Understand failures, noise, drift, latency, and safety
- Learn how robotics principles apply **on flying systems**, not just ground robots

The curriculum blends:
- Robotics
- Embedded systems
- Control theory
- Perception & localization
- Autonomous navigation

---

## ✅ Course Pre-requisites
- Basic science knowledge (physics, math fundamentals)
- Comfort with logical thinking
- Prior programming experience is helpful but not mandatory

---

## 📘 Curriculum Overview
---

### Module 1: Introduction to Drones as Robotic Systems
**From remote-controlled vehicles to autonomous robots**

#### Topics
- Evolution of drones as robotic platforms
- UAVs vs ground robots: constraints and tradeoffs
- Drone types (multirotor, fixed-wing, hybrid)
- Real-world applications and system requirements
- Overview of autonomy stack: sensing → state estimation → control → planning

#### Hands-On
- Drone system teardown (conceptual)
- Mapping components to robotics architecture blocks

---

### Module 2: Drone Hardware & Physical Build
**Understanding the machine you will control**

#### Topics
- Frame design, materials, vibration isolation
- Motors, ESCs, propellers: thrust, torque, efficiency
- Power systems, batteries, BMS, safety
- Flight controller hardware (MCUs, IO, timing constraints)
- Wiring, grounding, EMI considerations

#### Hands-On
- Component selection exercise
- Power and propulsion sizing calculations
- Hardware integration walkthrough

---

### Module 3: Sensors & State Estimation (Localization Foundations)
**How drones know where they are**

#### Topics
- IMU fundamentals (accelerometer, gyroscope)
- Magnetometer, barometer, GPS
- Sensor noise, bias, drift
- Coordinate frames and transformations
- Introduction to sensor fusion

#### Hands-On
- Sensor data visualization
- Understanding raw vs filtered signals
- Drift and noise experiments

---

### Module 4: Localization & State Estimation
**From raw sensors to reliable position estimates**

#### Topics
- State representation (position, velocity, attitude)
- Complementary filters
- Introduction to Kalman Filters (conceptual)
- GPS-based localization
- Indoor positioning challenges

#### Hands-On
- Localization pipeline walkthrough
- Failure cases: GPS loss, magnetic interference
- Estimation vs ground truth discussion

---

### Module 5: Flight Dynamics & Control Systems
**The heart of stable flight**

#### Topics
- Rigid body dynamics for drones
- Attitude vs position control
- Control loops: P, PI, PID
- Control frequency and latency
- Stability, oscillation, and damping

#### Hands-On
- PID tuning intuition
- Observing unstable vs stable control
- Understanding controller limits

---

### Module 6: Flight Controllers & Firmware
**From control theory to real execution**

#### Topics
- Flight controller firmware architecture
- Control loops scheduling
- Flight modes: manual, stabilized, autonomous
- Calibration procedures
- Safety and arming logic

#### Hands-On
- Flight controller configuration
- Calibration workflow
- Understanding logs and telemetry

---

### Module 7: Navigation & Path Planning
**From point A to point B—safely**

#### Topics
- Waypoints and mission planning
- Trajectory vs path planning
- Constraints: velocity, acceleration, safety
- Return-to-home logic
- Failsafe navigation strategies

#### Hands-On
- Waypoint mission design
- Analyzing path feasibility
- Failure recovery scenarios

---

### Module 8: Perception & Obstacle Awareness
**Seeing the world from the air**

#### Topics
- Basics of drone perception
- Range sensors and vision concepts
- Obstacle detection vs avoidance
- Limitations of onboard perception
- Safety-first perception design

#### Hands-On
- Obstacle avoidance concepts walkthrough
- Understanding false positives / negatives
- Real-world perception challenges

---

### Module 9: Payloads & Applied Robotics
**Drones as working robots**

#### Topics
- Gimbals and stabilization
- Sensor payload integration
- Delivery and release mechanisms
- Spraying and precision application systems
- Payload-control interaction

#### Hands-On
- Payload integration planning
- Tradeoffs between payload weight and endurance
- Mission-specific design thinking

---

### Module 10: Safety, Regulations & Real-World Operations
**Engineering responsibly**

#### Topics
- Airspace classification
- Certification and registration
- Remote ID and compliance
- Risk assessment and flight planning
- Privacy and security considerations

#### Hands-On
- Mission risk analysis
- Compliance checklist creation
- Operational best practices

---

### Module 11: Advanced Topics & Future Trends
**Where drone robotics is heading**

#### Topics
- Long-range and endurance optimization
- Multi-drone systems (conceptual)
- IoT integration
- Autonomy trends in UAVs
- Custom drone design for industry use cases

#### Hands-On
- Capstone design discussion
- Architecture tradeoff analysis

---

## 🎓 Learning Outcomes
By the end of this course, learners will be able to:
- Understand drones as complete robotic systems
- Design and reason about hardware, sensors, and power systems
- Implement and tune flight control and stabilization
- Understand localization and state estimation
- Plan and evaluate safe navigation and paths
- Integrate payloads and perception systems
- Operate drones safely within real regulatory frameworks
- Think like a robotics engineer, not just a drone pilot

---

## 🛠️ Who This Course Is For
- Aspiring robotics engineers
- Drone enthusiasts who want real engineering depth
- Students preparing for robotics, UAV, or autonomy careers
- Professionals moving into robotics or autonomous systems
- Founders building drone-based products

---

## 📌 Key Differentiator
✔ Hardware-first  
✔ Robotics-centric  
✔ Control & localization focused  
✔ Real-world constraints emphasized  
✔ Industry-relevant thinking
