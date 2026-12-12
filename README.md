# PHOENIX — Human Robot Mimicry System

### Human Motion. Robotic Intelligence. Physical Possibilities.

**PHOENIX** is an experimental robotics project focused on creating a human-to-robot motion mimicry system using computer vision, robotics middleware and physics-based simulation.

The project uses **MediaPipe, Python, ROS 2 and Gazebo** to capture human arm movements, process joint angles and transmit motion commands to a simulated robotic arm.

The long-term vision is to develop intelligent human-machine interfaces that can support advanced robotics, assistive technology, rehabilitation and human-robot integration.

---

## 1. Project Mission

The primary objective is to develop a robotic system capable of interpreting human movements and reproducing them through a mechanical robotic arm.

The project follows an incremental engineering approach:

1. Capture human body movements using a camera.
2. Detect human body landmarks using computer vision.
3. Calculate joint angles and movement parameters.
4. Process motion data using filtering and control algorithms.
5. Transmit commands through ROS 2.
6. Reproduce human movements in Gazebo.
7. Develop more advanced motion tracking and physical hardware integration.

## 2. System Architecture

```text
           HUMAN ARM MOVEMENT
                    |
                    v
              USB CAMERA
                    |
                    v
              OPENCV / PYTHON
                    |
                    v
              MEDIAPIPE POSE
                    |
                    v
          HUMAN JOINT ESTIMATION
                    |
                    v
          FILTERING & CONTROL
                    |
                    v
                 ROS 2
                    |
                    v
             ROS-GZ BRIDGE
                    |
                    v
              GAZEBO SIM
                    |
                    v
          PHOENIX ROBOTIC ARM
```

### Technologies

| Technology | Purpose |
|---|---|
| Python | Main controller and motion processing |
| OpenCV | Camera capture and image processing |
| MediaPipe | Human pose landmark detection |
| NumPy | Vector mathematics and joint-angle calculations |
| ROS 2 | Robotic communication and middleware |
| Gazebo | Physics-based robot simulation |
| ROS-GZ Bridge | Communication between ROS 2 and Gazebo |
| URDF | Robot structure and joint definitions |

## 3. Robotic Arm Architecture

The current simulated robotic arm contains five revolute joints.

| Joint | Function | Angular Range |
|---|---|---|
| J1 | Shoulder rotation | -360° to +360° |
| J2 | Shoulder elevation | -90° to 0° |
| J3 | Upper-arm axial rotation | -360° to +360° |
| J4 | Elbow flexion | 0° to +90° |
| J5 | Forearm axial rotation | -360° to +360° |

The joint limits are based on the current URDF model.

### Joint Command Mapping

| Joint | ROS 2 Topic |
|---|---|
| J1 | `/phoenix/j1_cmd` |
| J2 | `/phoenix/j2_cmd` |
| J3 | `/phoenix/j3_cmd` |
| J4 | `/phoenix/j4_cmd` |
| J5 | `/phoenix/j5_cmd` |

All joint commands use:

`std_msgs/msg/Float64`

Angles are converted from degrees to radians before publishing.

## 4. Current Development Status

**Completed and tested**

- [x] Human pose detection using MediaPipe.
- [x] Webcam integration using OpenCV.
- [x] Left-arm landmark extraction.
- [x] Human elbow-angle calculation.
- [x] Calibrated elbow-flexion mapping.
- [x] J4 Gazebo movement.
- [x] ROS 2 persistent publisher implementation.
- [x] ROS-Gazebo communication through YAML bridge configuration.
- [x] Individual Gazebo command tests for J1, J2, J3, J4 and J5.
- [x] Five ROS 2 command topics configured.

**Current development**

- [x] PHOENIX ALPHA 3.0 five-joint controller scaffold.
- [x] Independent joint limits and publisher architecture.
- [x] Independent filtering and velocity limiting.
- [ ] Validate J2 human-motion tracking.
- [ ] Implement calibrated J1 shoulder tracking.
- [ ] Implement reliable J3 upper-arm axial tracking.
- [ ] Implement reliable J5 forearm axial tracking.
- [ ] Integrate and validate coordinated five-joint mimicry.

**Important:** The current ALPHA 3.0 controller has provisional J2 tracking and retains the calibrated J4 mapping. J1, J3 and J5 are deliberately held at zero until reliable orientation tracking is implemented. Individual Gazebo joint command tests do not yet constitute complete five-joint human mimicry.

## 5. J4 Elbow Calibration

The existing J4 controller calculates the elbow's interior angle using three MediaPipe landmarks:

- Shoulder
- Elbow
- Wrist

The elbow flexion is calculated as:

\[
\theta_f=180^\circ-\theta_e
\]

The calibrated output is:

\[
J4=\operatorname{clip}
\left(
\frac{(\theta_f-28)\times90}{62},
0,90
\right)
\]

This maps the measured human elbow-flexion range to the robot's 0°–90° joint range.

### Motion Stabilization

The controller uses:

- Exponential low-pass filtering.
- Deadband control.
- Maximum angular velocity limiting.
- Pose-loss position holding.
- Periodic ROS 2 publishing.

These mechanisms help reduce unwanted motion caused by noisy landmark measurements.

## 6. Installation Requirements

### Operating System

- Ubuntu 26.04.1 LTS (development environment).
- ROS 2 Lyrical.
- Gazebo with ROS-GZ integration.

### Hardware

- Webcam.
- Computer capable of running Gazebo and MediaPipe.
- NVIDIA GPU is optional.

### Python Dependencies

- Python 3
- OpenCV
- MediaPipe
- NumPy
- ROS 2 Python client library (`rclpy`)
- ROS 2 standard messages (`std_msgs`)

### MediaPipe Model

Download the MediaPipe Pose Landmarker Lite model and place it in the project directory as:

`pose_landmarker_lite.task`

## 7. Project Setup

Clone the repository:

```bash
git clone https://github.com/gauravsonic02-web/HumanRobotMimic.git
```

Extract the zip file in the home directory

Enter the project directory:

```bash
cd HumanRobotMimic
```

Source ROS 2:

```bash
source /opt/ros/lyrical/setup.bash
```

Install the required Python dependencies using an appropriate Python environment:

```bash
python3 -m pip install mediapipe opencv-python numpy --break-system-packages
```

The ROS 2 Python packages should be available from the sourced ROS 2 installation.

## 8. Running PHOENIX

### Start Gazebo

Launch the world and robot using the project's Gazebo/ROS 2 simulation configuration.

### Start ROS-GZ Bridge

```bash
source /opt/ros/lyrical/setup.bash

ros2 run ros_gz_bridge parameter_bridge \
  --ros-args \
  -p config_file:=$HOME/Engineering/HumanRobotMimic/phoenix_bridge.yaml
```

### Run the ALPHA 3.0 Controller

```bash
cd ~/Engineering/HumanRobotMimic

source /opt/ros/lyrical/setup.bash

python3 phoenix_alpha_30.py
```

Press `Q` or `ESC` to stop the controller.

### Check ROS 2 Topics

```bash
ros2 topic list | grep phoenix
```

Expected topics:

```text
/phoenix/j1_cmd
/phoenix/j2_cmd
/phoenix/j3_cmd
/phoenix/j4_cmd
/phoenix/j5_cmd
```

## 9. Performance Monitoring

The controller measures:

- Camera processing FPS.
- MediaPipe inference time.
- ROS 2 publishing time.

Previous PHOENIX ALPHA 2.4 testing achieved approximately:

- 12.5 FPS overall.
- 31–33 ms per MediaPipe frame.
- Approximately 0.1 ms per frame for Gazebo command publishing.

These are observed development measurements, not guaranteed performance specifications.

## 10. Development Roadmap

### PHASE I — Computer Vision

- Human pose detection.
- Landmark extraction.
- Joint-angle estimation.
- Motion calibration.
- Noise reduction.

### PHASE II — Robotic Simulation

- Five-joint robotic arm.
- URDF-based robot description.
- Gazebo simulation.
- ROS 2 communication.
- Joint command validation.

### PHASE III — Intelligent Motion Control

- Five-joint human motion mapping.
- PID-based motion stabilization.
- Improved orientation estimation.
- Joint feedback.
- Collision avoidance.
- Coordinated movement.

### PHASE IV — Physical Robotics

- Mechanical arm fabrication.
- Servo and BLDC motor integration.
- Embedded control using STM32.
- Motor drivers and encoders.
- Real-time control.
- Safety and emergency-stop systems.

### PHASE V — PHOENIX HUMAN-MACHINE INTERFACE

Develop an advanced human-machine interface capable of translating human movement intentions into robotic actions.

Long-term research directions include:

- Assistive robotic limbs.
- Myoelectric control.
- Human-machine hybrid systems.
- Rehabilitation robotics.
- Physical AI.

---

## 11. Future Vision — PHOENIX

PHOENIX is intended to become more than a robotic arm simulation.

The long-term ambition is to investigate how mechanical systems, intelligent control and biological movement can work together to improve human capabilities.

The broader vision is a human-machine hybrid platform that could eventually contribute to assistive technologies for people with physical disabilities.

This is a long-term research ambition, not a claim of an existing medical device or validated clinical system.

---

## 12. Project Information

**Project:** PHOENIX — Human Robot Mimicry System  
**Development Stage:** Experimental robotics and simulation  
**Primary Language:** Python  
**Robotics Middleware:** ROS 2  
**Simulation:** Gazebo  
**Computer Vision:** MediaPipe and OpenCV  
**Control Architecture:** Joint-space command control

**Developer:** Gaurav Roy

---

## 13. Disclaimer

PHOENIX is an experimental engineering and research project.

The current implementation is intended for software development and simulation. It is not a certified medical device, prosthesis or human-rated robotic system.

Physical hardware deployment requires additional mechanical, electrical, software and clinical safety validation.

---

**PHOENIX — Engineering the Interface Between Humans and Machines.**
