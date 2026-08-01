<div align="center">

<!-- ═══════════════════ ANIMATED HEADER WAVE ═══════════════════ -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=180&section=header&text=%F0%9F%9A%81%20AI%20DRONE%20DELIVERY&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38" width="100%" />

<br/>

<!-- ═══════════════════ ANIMATED TYPING HEADER ═══════════════════ -->
<a href="#">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=2800&pause=600&color=00C6FF&center=true&vCenter=true&multiline=true&width=900&height=110&lines=%F0%9F%9A%80+Autonomous+Drone+Delivery+System;%F0%9F%9B%B0%EF%B8%8F+GPS+Navigation+%E2%80%A2+Computer+Vision+%E2%80%A2+Face+Recognition;%F0%9F%8D%93+Raspberry+Pi+5+%E2%80%A2+Pixhawk+%E2%80%A2+DroneKit;%F0%9F%93%A6+AI-Powered+Smart+Parcel+Dropping+Mission" alt="Animated Title" />
</a>

<br/><br/>

<!-- ═══════════════════ ANIMATED BADGES ═══════════════════ -->
<a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white&labelColor=0f2027"/></a>
<a href="https://www.raspberrypi.com/"><img src="https://img.shields.io/badge/Raspberry%20Pi%205-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white&labelColor=0f2027"/></a>
<a href="https://dronekit-python.readthedocs.io/"><img src="https://img.shields.io/badge/DroneKit-Autonomous-FF6F00?style=for-the-badge&logoColor=white&labelColor=0f2027"/></a>
<a href="https://ardupilot.org/dev/docs/copter-commands-in-mission-planner.html"><img src="https://img.shields.io/badge/Pixhawk-Flight%20Controller-00C6FF?style=for-the-badge&logoColor=white&labelColor=0f2027"/></a>
<a href="https://mavlink.io/en/"><img src="https://img.shields.io/badge/MAVLink-Communication-4CAF50?style=for-the-badge&logoColor=white&labelColor=0f2027"/></a>
<a href="https://www.ardupilot.org/"><img src="https://img.shields.io/badge/ArduPilot-Autopilot-00E676?style=for-the-badge&logoColor=white&labelColor=0f2027"/></a>

<br/>

<a href="https://github.com/"><img src="https://img.shields.io/badge/GPS-Navigation-blue?style=for-the-badge&logo=googlemaps&logoColor=white&labelColor=0f2027"/></a>
<a href="https://github.com/ageitgey/face_recognition"><img src="https://img.shields.io/badge/Face%20Recognition-AI-FF4081?style=for-the-badge&logo=openai&logoColor=white&labelColor=0f2027"/></a>
<a href="https://opencv.org/"><img src="https://img.shields.io/badge/Computer%20Vision-CV-00BCD4?style=for-the-badge&logoColor=white&labelColor=0f2027"/></a>
<a href="https://geopy.readthedocs.io/"><img src="https://img.shields.io/badge/GeoPy-Distance-9C27B0?style=for-the-badge&logoColor=white&labelColor=0f2027"/></a>

<br/><br/>

<!-- ═══════════════════ ANIMATED DRONE (EMOJI + GIF) ═══════════════════ -->
<img src="https://media.giphy.com/media/Ll22OhMLAlVDb8UQWe/giphy.gif" width="140" alt="Drone" />
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=2000&pause=100&color=00E676&center=true&vCenter=true&width=220&lines=%F0%9F%9F%A2+MISSION+READY;%F0%9F%94%8B+SYSTEMS+ONLINE;%F0%9F%9B%B0%EF%B8%8F+GPS+LOCKED;%F0%9F%A4%96+AI+LOADED;%F0%9F%93%A6+PAYLOAD+SECURED" alt="Status" />

</div>

<br/>

<!-- ═══════════════════════════ ABOUT ═══════════════════════════ -->
## 🚀 About The Project

> **"Making drones smarter through autonomous navigation, computer vision and intelligent robotics."**

An intelligent drone delivery system built with **Python, DroneKit, Raspberry Pi 5, Pixhawk & Computer Vision**. The drone **takes off**, **navigates by GPS**, **recognizes the customer's face**, **drops the parcel**, and **returns home** — completely autonomously.

```
┌────────────────────────────────────────────────────────────────┐
│   🚁  YOUR AI COPILOT IN THE SKY                               │
│                                                                │
│   🛫 Auto Takeoff  →  🛰️ GPS Navigation  →  📷 Camera Capture   │
│   →  🤖 Face Match  →  📦 Parcel Drop  →  🏠 Return Home       │
└────────────────────────────────────────────────────────────────┘
```

<br/>

<!-- ═══════════════════════════ FEATURES ═══════════════════════════ -->
## ✨ Features

| # | Feature | Description | Status |
|:-:|:--------|:------------|:------:|
| 1 | 🛫 **Auto Takeoff** | Automated flight initialization to target altitude | ✅ |
| 2 | 🛰️ **GPS Navigation** | Coordinate-based autonomous waypoint flying | ✅ |
| 3 | 📍 **Live Tracking** | Real-time latitude / longitude position monitoring | ✅ |
| 4 | 📏 **Distance Calc** | Geodesic distance to destination (via **GeoPy**) | ✅ |
| 5 | 📷 **Camera Capture** | Raspberry Pi camera image capture (`640×480`) | ✅ |
| 6 | 🤖 **Face Recognition** | Recipient identity verification with `face_recognition` | ✅ |
| 7 | 📦 **Delivery Mechanism** | 3D-printed servo-controlled parcel releaser | ✅ |
| 8 | 🏠 **Return To Launch** | Automatic safe return to home point (`RTL`) | ✅ |
| 9 | 🐍 **Mission Control** | Complete end-to-end autonomous pipeline | ✅ |

<br/>

<!-- ═══════════════════════════ SYSTEM FLOW ═══════════════════════════ -->
## 🧠 Mission Flow

```mermaid
flowchart TD
    A([🚀 START]) --> B[🔌 Connect Drone]
    B --> C[🔍 System Checks]
    C --> D[🛫 TAKEOFF 3m]
    D --> E[🛰️ GPS NAVIGATION]
    E --> F[📍 DESTINATION<br/>29.01911, 79.48445]
    F --> G[📷 Capture Image<br/>Pi Camera]
    G --> H{🤖 Face Detected?}
    H -- No --> G
    H -- Yes --> I{🔐 Authorized?}
    I -- No --> J[⚠️ Skip / Alert]
    I -- Yes --> K[📦 Drop Parcel<br/>Servo #9]
    K --> L[🏠 Return To Launch]
    L --> M([✅ END])
```

<br/>

<!-- ═══════════════════════════ HARDWARE ═══════════════════════════ -->
## 🛠️ Hardware Required

```
                  🚁 DRONE
                     │
         ┌───────────┼───────────┐
         │           │           │
         ▼           ▼           ▼
    Flight Ctrl     GPS       Telemetry
         │
         ├───────── Raspberry Pi 5
         │                │
         │                └── 📷 Pi Camera
         │
         └───────── 🦾 Servo / 📦 3D Mechanism
```

| # | Component | Purpose |
|:-:|:----------|:--------|
| 1 | 🛩️ **Multirotor Drone Frame** | Flight platform |
| 2 | 🎛️ **Pixhawk Flight Controller** | Autopilot & stabilization |
| 3 | ⚙️ **935KV BLDC Motors (×4)** | Propulsion |
| 4 | 🔋 **30A ESCs (×4)** | Motor speed control |
| 5 | 🦾 **Servo Motor** | Parcel release actuator |
| 6 | 📦 **3D-Printed Parcel Holder & Releaser** | `dropping-mechanism-v1.stl` |
| 7 | ⚡ **Power Module** | Battery monitoring & distribution |
| 8 | 🛰️ **GPS Module** | Position acquisition |
| 9 | 🍓 **Raspberry Pi 5** | Onboard AI brain |
| 10 | 📷 **Raspberry Pi Camera** | Vision capture |

> 🖨️ The 3D-printed dropping mechanism is in [`3d files/`](3d%20files/dropping-mechanism-v1.stl). Print it, attach it to the servo, and you're ready to drop!

<br/>

<!-- ═══════════════════════════ TECH STACK ═══════════════════════════ -->
## 💻 Technology Stack

```mermaid
graph LR
    PY[🐍 Python] --> DK[DroneKit]
    PY --> PM[pymavlink]
    PY --> FR[face_recognition]
    PY --> NP[NumPy]
    PY --> GP[GeoPy]
    PY --> PC[picamera]
    DK --> MAV[MAVLink Protocol]
    PM --> MAV
    MAV --> FC[🎛️ Pixhawk Flight Controller]
    FC --> S[🦾 Servo]
    FR --> CAM[📷 Pi Camera]
    NP --> FR
    S --> DROP[📦 Parcel Release]
```

<br/>

<!-- ═══════════════════════════ PROJECT STRUCTURE ═══════════════════════════ -->
## 📂 Project Structure

```
AI-Drone-Delivery/
│
├── 📄 main.py                   # 🚀 Complete autonomous mission control
│
├── 📁 faces/                    # 📷 Authorized face database
│   └── 🖼️  garvit.jpeg           #    (authorized recipient's face)
│
├── 📁 3d files/                 # 🖨️ 3D-printed hardware
│   └── 🧩 dropping-mechanism-v1.stl
│
├── 📦 requirements.txt          # 📋 Python dependencies
│
└── 📖 README.md                 # 📚 This documentation
```

<br/>

<!-- ═══════════════════════════ INSTALLATION ═══════════════════════════ -->
## 📦 Installation

<details open>
<summary><b>🚀 Quick Start</b> — get flying in 4 steps</summary>

<br/>

### 1️⃣ Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Drone-Delivery.git
cd AI-Drone-Delivery
```

### 2️⃣ Create a virtual environment

```bash
python3 -m venv venv
```

### 3️⃣ Activate it

<details>
<summary><b>🐧 Linux / Raspberry Pi</b></summary>

```bash
source venv/bin/activate
```

</details>

<details>
<summary><b>🪟 Windows</b></summary>

```bash
venv\Scripts\activate
```

</details>

### 4️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

</details>

<br/>

<!-- ═══════════════════════════ FACE RECOGNITION SETUP ═══════════════════════════ -->
## 📷 Face Recognition Setup

Create the `faces/` directory and add the **authorized person's image**:

```bash
mkdir faces
```

```
faces/
└── garvit.jpeg        ← replace with your authorized person's photo
```

Then update `main.py` to load your known face:

```python
garvit_image = face_recognition.load_image_file("faces/garvit.jpeg")
garvit_face_encoding = face_recognition.face_encodings(garvit_image)[0]
```

> 🔐 The drone will **only drop the parcel** when it detects the authorized face!

<br/>

<!-- ═══════════════════════════ USAGE / CONNECTION ═══════════════════════════ -->
## 🔌 Drone Connection

The program accepts the connection string from the command line:

```bash
# USB telemetry (common on laptops)
python3 main.py --connect=/dev/ttyUSB0

# Raspberry Pi UART (Pi → Pixhawk)
python3 main.py --connect=/dev/ttyAMA0
```

| Parameter | Value | Description |
|:----------|:------|:------------|
| `--connect` | `/dev/ttyUSB0` | USB telemetry link |
| `--connect` | `/dev/ttyAMA0` | Pi UART serial link |
| baud rate | `57600` | Must match flight controller in Mission Planner |

> ⚙️ The correct connection depends on your flight-controller and telemetry configuration.

<br/>

<!-- ═══════════════════════════ MISSION WALKTHROUGH ═══════════════════════════ -->
## 🗺️ Mission Walkthrough

### 🛫 1. Takeoff
The drone arms and climbs to a safe altitude:

```python
arm_and_takeoff(3)   # flies to 3 meters
```

### 🛰️ 2. GPS Navigation
The drone flies to the destination coordinates, computing remaining distance with **GeoPy** until within **2 meters**:

```python
goto_location(29.01911, 79.48445)
```

```python
def get_dstance(cord1, cord2):
    return (geopy.distance.geodesic(cord1, cord2).km) * 1000   # meters
```

### 🤖 3. Face Recognition
The Pi camera captures frames in a loop until the authorized person is found:

```python
camera.capture(output, format="rgb")
face_locations = face_recognition.face_locations(output)
face_encodings = face_recognition.face_encodings(output, face_locations)

match = face_recognition.compare_faces([garvit_face_encoding], face_encoding)
if match[0]:
    name = "Garvit"
    found = True   # ✅ proceed to drop
```

### 📦 4. Delivery Mechanism
When verified, a **MAVLink servo command** releases the parcel:

```python
msg = vehicle.message_factory.command_long_encode(
    0, 0,                                 # target_system, target_component
    mavutil.mavlink.MAV_CMD_DO_SET_SERVO, # command
    0,                                    # confirmation
    9,                                    # servo number
    1000,                                 # servo position (1000–2000)
    0, 0, 0, 0, 0)                        # unused params
vehicle.send_mavlink(msg)
```

```
🐍 Python → DroneKit → MAVLink → 🎛️ Pixhawk → 🦾 Servo → 📦 Delivery
```

### 🏠 5. Return To Launch

```python
vehicle.mode = VehicleMode("RTL")
```

The flight controller automatically flies the drone back to its home point.

<br/>

<!-- ═══════════════════════════ SYSTEM DASHBOARD ═══════════════════════════ -->
## 📊 System Dashboard

A live mission dashboard concept:

```
┌───────────────────────────────────────────────┐
│           🚁 DRONE CONTROL CENTER             │
├───────────────────────────────────────────────┤
│                                               │
│  STATUS       🟢 CONNECTED                    │
│  MODE         🛫 GUIDED                       │
│  ALTITUDE     3.0 m                           │
│  GPS          🛰️ ACTIVE                       │
│  HEADING      ⬆️ 042°                          │
│  BATTERY      🔋 82%                          │
│  CAMERA       📷 🟢 ACTIVE                    │
│  AI           🤖 🟢 READY                     │
│  PAYLOAD      📦 SECURED                      │
│                                               │
│     [ 🚨 ABORT ]   [ 🏠 RETURN HOME ]         │
│                                               │
└───────────────────────────────────────────────┘
```

<br/>

<!-- ═══════════════════════════ DEVELOPMENT PATH ═══════════════════════════ -->
## 🧪 Development Path

```
          🖥️ SIMULATION
              │
              ▼
          🛰️ GPS TESTING
              │
              ▼
          📷 CAMERA TESTING
              │
              ▼
          🤖 AI TESTING
              │
              ▼
          ⚙️ SERVO TESTING
              │
              ▼
          🛩️ CONTROLLED TEST
              │
              ▼
             🚀 MISSION
```

> 💡 **Tip:** Test the entire mission with **Mission Planner SITL** before real hardware.

```bash
pip install dronekit-sitl
dronekit-sitl copter-3.3 --home=29.01911,79.48445,0,0
python3 main.py --connect tcp:127.0.0.1:5760
```

<br/>

<!-- ═══════════════════════════ FUTURE IMPROVEMENTS ═══════════════════════════ -->
## 🔮 Future Improvements — v2.0 🚀

| Improvement | Status |
|:------------|:------:|
| 📺 Live video streaming | ⏳ Planned |
| 🗺️ Real-time GPS map | ⏳ Planned |
| 🌐 Web dashboard | ⏳ Planned |
| 🔋 Battery monitoring | ⏳ Planned |
| 📡 Telemetry monitoring | ⏳ Planned |
| 📝 Flight logging | ⏳ Planned |
| 🛡️ Geofence monitoring | ⏳ Planned |
| 🚨 Emergency mission abort | ⏳ Planned |
| 🎮 Ground-control interface | ⏳ Planned |
| 📊 Mission analytics | ⏳ Planned |

<br/>

<!-- ═══════════════════════════ SAFETY ═══════════════════════════ -->
## ⚠️ Safety First

> 🛡️ **This project is intended for educational and authorized testing only.**

- ✅ Test in **simulation** first
- ✅ Use a **controlled testing area**
- ✅ Maintain **manual control** at all times
- ✅ Configure appropriate **failsafes**
- ✅ Use **geofencing** where appropriate
- ✅ **Verify GPS accuracy** before flight
- ✅ Keep **people and property** clear
- ✅ Follow **applicable drone regulations**
- ⛔ Do **not** perform autonomous missions until the entire system is safely validated

<br/>

<!-- ═══════════════════════════ CONTRIBUTING ═══════════════════════════ -->
## 🤝 Contributing

Contributions make the open-source community amazing! Any contributions are **greatly appreciated**.

```
1. 🍴 Fork the Project
2. 🌿 Create your Feature Branch  →  git checkout -b feature/AmazingFeature
3. ✅ Commit your Changes         →  git commit -m 'Add some AmazingFeature'
4. 📤 Push to the Branch          →  git push origin feature/AmazingFeature
5. 🎉 Open a Pull Request
```

<br/>

<!-- ═══════════════════════════ LICENSE ═══════════════════════════ -->
## 📜 License

Distributed under the **MIT License**.

<br/>

<!-- ═══════════════════════════ STATS ═══════════════════════════ -->
## 📈 Project Stats

<div align="center">

<a href="https://github.com/YOUR_USERNAME/AI-Drone-Delivery">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=YOUR_USERNAME&repo=AI-Drone-Delivery&theme=vue-dark&bg_color=0f2027&title_color=00C6FF&icon_color=00E676&text_color=ffffff&border_color=203a43" alt="Repo Card" />
</a>

</div>

<br/>

<!-- ═══════════════════════════ ANIMATED FOOTER ═══════════════════════════ -->
<div align="center">

```
    ╔════════════════════════════════════════════════╗
    ║   🚁 BUILD  •  💻 CODE  •  🧪 TEST  •  🚀 INNOVATE  ║
    ╚════════════════════════════════════════════════╝
```

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=3500&pause=400&color=00C6FF&center=true&vCenter=true&width=750&lines=%F0%9F%92%96+If+you+like+this+project,+give+it+a+star!;%F0%9F%93%AC+Let's+connect+and+build+the+future+of+drones!;%F0%9F%A4%96+Autonomous+Navigation+%E2%80%A2+Computer+Vision+%E2%80%A2+AI+Robotics" alt="Footer" />

<br/>

<a href="https://github.com/YOUR_USERNAME/AI-Drone-Delivery/stargazers">
  <img src="https://img.shields.io/github/stars/YOUR_USERNAME/AI-Drone-Delivery?style=for-the-badge&color=FFD700&logo=github&logoColor=white&labelColor=0f2027" alt="Stars" />
</a>
<a href="https://github.com/YOUR_USERNAME/AI-Drone-Delivery/network">
  <img src="https://img.shields.io/github/forks/YOUR_USERNAME/AI-Drone-Delivery?style=for-the-badge&color=00C6FF&logo=github&logoColor=white&labelColor=0f2027" alt="Forks" />
</a>
<a href="https://github.com/YOUR_USERNAME/AI-Drone-Delivery">
  <img src="https://img.shields.io/github/watchers/YOUR_USERNAME/AI-Drone-Delivery?style=for-the-badge&color=00E676&logo=github&logoColor=white&labelColor=0f2027" alt="Watchers" />
</a>
<a href="https://github.com/YOUR_USERNAME/AI-Drone-Delivery/issues">
  <img src="https://img.shields.io/github/issues/YOUR_USERNAME/AI-Drone-Delivery?style=for-the-badge&color=FF4081&logo=github&logoColor=white&labelColor=0f2027" alt="Issues" />
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00C6FF,50:203a43,100:0f2027&height=160&section=footer&text=%F0%9F%9A%81%20AI%20Drone%20Delivery&fontSize=24&fontColor=ffffff&animation=fadeIn" width="100%" />

<br/>

**⭐ If you like this project, give it a star! ⭐**

</div>

