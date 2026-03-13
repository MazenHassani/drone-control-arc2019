# Drone Control - ARC 2019

Python scripts for controlling drones via DroneKit/MAVLink. Built for the Arab Robotics Challenge 2019 competition.

Based on Tiziano Fiorenzani's "How Do Drones Work" tutorial series, adapted for ARC 2019 competition requirements.

**Built:** 2019  
**Competition:** Arab Robotics Challenge (ARC) 2019  
**Requires:** Python 3.6+

---

## Setup

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure connection** (optional — defaults to SITL on `udp:127.0.0.1:14551`):
   Edit `scripts/config.py` to set your drone's connection string and flight parameters:
   ```python
   DRONE_CONNECTION = 'udp:192.168.1.10:14550'  # real drone example
   GROUND_SPEED = 5    # m/s
   TAKEOFF_ALT  = 10   # meters
   ```

3. **Run any script:**
   ```bash
   python scripts/02_control_with_arrow_keys.py
   python scripts/04_mission.py
   python scripts/05_trajectory_tracking.py --connect udp:127.0.0.1:14551
   python scripts/06_precise_landing.py --connect udp:127.0.0.1:14551
   ```

---

## Scripts

| Script | Description |
|--------|-------------|
| `02_control_with_arrow_keys.py` | Connects to the drone, arms and takes off, then lets you control flight direction using keyboard arrow keys via a Tkinter window. Press `r` to trigger RTL (Return to Launch). |
| `03_read_telemetry.py` | Launches a DroneKit SITL simulator, connects, and demonstrates reading telemetry (position, attitude, velocity, parameters) and registering attribute callbacks. |
| `04_mission.py` | Waits for a mission to be uploaded via Mission Planner, then autonomously takes off, runs the mission in AUTO mode, and returns home when complete. |
| `05_trajectory_tracking.py` | Waits for a single waypoint mission. Takes off and flies a circular trajectory around the waypoint using body-frame velocity commands, for a configurable number of turns. |
| `06_precise_landing.py` | Uses an ArUco marker and the Raspberry Pi camera for vision-based precision landing. Detects the marker, commands the drone to fly over it, and initiates a controlled descent. |

---

## Configuration (`scripts/config.py`)

| Variable | Default | Description |
|----------|---------|-------------|
| `DRONE_CONNECTION` | `udp:127.0.0.1:14551` | MAVLink connection string. Use `tcp:` for simulation or the drone's actual IP for real flights. |
| `GROUND_SPEED` | `5` | Default cruise speed in m/s. |
| `TAKEOFF_ALT` | `10` | Default takeoff altitude in meters. |

---

## What's in here
- `scripts/` - Python 3 control scripts for drone
- `opencv/` - OpenCV integration for vision-based flight (ArUco marker detection)
- `libs/` - DroneKit and supporting libraries
- `tests/` - Test scripts

---

## Original Tutorial Credits
Based on Tiziano Fiorenzani's tutorials:
* [YouTube channel](https://www.youtube.com/watch?v=TFDWs_DG2QY&index=2&list=PLuteWQUGtU9BcXXr3jCG00uVXFwQJkLRa)
* [LinkedIn](https://www.linkedin.com/in/tiziano-fiorenzani-0a856415)
* [How Do Drones Work series](https://www.linkedin.com/pulse/how-do-drones-work-part-1-introduction-tiziano-fiorenzani/)
