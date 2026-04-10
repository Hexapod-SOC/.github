# Hexapod AI Robot

A modular hexapod robot project controlled via AI, combining mechanics, electronics, and software into one functional system. Built as a personal/side project using Rust, Python, and a variety of sensors for autonomous movement and environmental awareness.

Project PDF (SK): [SOC_HEXAPOD.pdf](https://raw.githubusercontent.com/Hexapod-SOC/.github/refs/heads/main/public/SOC_HEXAPOD.pdf)

---

## Overview

This hexapod robot has **six legs** (3 DOF each) for high stability and smooth movement over uneven terrain. Its control system is powered by a **Raspberry Pi 4**, with a **Raspberry Pi Pico** monitoring power. Movement is handled by **MG996R servos**, with advanced control logic using **Inverse Kinematics (IK)** and AI-assisted decision-making.  

Sensors include:

- **Camera** for vision and object tracking  
- **LiDAR** for distance measurement  
- **IMU** for orientation (accelerometer + gyroscope)  
- **GPS** for positioning  
- **Foot switches** for terrain contact  

The AI component runs on an external server, interfacing with the robot via an API. Voice commands are supported in English using a TTS system.

---

## Features

- Modular 3D-printed body and legs  
- Servo-driven movement with IK-based gaits  
- AI-assisted control for higher-level decision-making  
- Environmental sensing (LiDAR + camera + IMU + GPS)  
- Voice interaction using TTS  
- Web-based control interface  
- Battery-powered (Li-Po 2S 7.4V 5200 mAh) with UBEC regulation  

---

## Tech Stack

- **Hardware:** Raspberry Pi 4, Raspberry Pi Pico, MG996R servos, Li-Po battery, LiDAR, camera, IMU, GPS  
- **Software:** Rust for low-level control, Python for AI integration and prototyping, DietPi OS, Web interface (HTML/CSS/JS)  
- **Libraries/Frameworks:** OpenCV, PCL, ROS/ROS2, Rust embedded crates, TTS engine (Piper)

---

## Development

1. **Prototyping & Hardware Integration:**  
   - Modular 3D-printed chassis and leg assemblies  
   - Servo testing and IK-based movement implementation  
   - Custom PCB design for power and control  
   - Raspberry Pi Pico monitoring battery and failsafe conditions  

2. **Software & AI:**  
   - Rust and Python integration for movement and AI decision-making  
   - AI interprets commands and translates to robot actions  
   - LiDAR + camera + IMU for mapping and obstacle avoidance  
   - Web-based control interface and TTS feedback  

---

## Future Work

- Improve AI gait adaptation for uneven terrain  
- Full SLAM implementation for mapping unknown environments  
- Multi-hexapod swarm experiments  
- Advanced obstacle handling with combined sensor fusion  
- Voice command expansion and NLP integration  

---

## License

This project is for educational and personal use. Feel free to explore, modify, and contribute with proper attribution.

---

## Authors

- **Adam Grman** – Hardware, hardware-software integration, PCB design  
- **Michael Chobot** – Software, AI integration, documentation  
