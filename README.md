# SN.AI.l educational robot

**Matthew Sakhno · Robotics engineering internship · ISIR, Sorbonne Université · 2025**

SN.AI.l gives students a physical robot they can drive, observe, and program through a browser. On the ISIR team, I built the browser interface, integrated navigation and vision on the Jetson, and designed the control board that moves the robot.

[Engineering report](docs/engineering-report.pdf) · [Visual programming demo](https://www.youtube.com/watch?v=qjsBGq3vpX0) · [Object recognition demo](https://www.youtube.com/watch?v=cZcFlaRdrOE)

![SN.AI.l on the lab workbench with its blue shell and forward-facing depth camera](https://matthewsakhno.com/wp-content/uploads/2021/06/snail-doc-image-1.webp)

## What students can do

Students drive the robot, record sensor inputs, and test a change to the robot’s behavior. I built a Blockly editor so beginners could assemble programs visually, plus a Python editor for students ready to write code. An exercise can use camera detections and estimated distance to decide when the robot should stop.

## How I connected the system

| Layer | Contribution |
|---|---|
| Browser | Live camera and controls, 3D point-cloud viewer, Blockly and Python editors |
| Jetson Orin Nano | FastAPI, ROS 2 navigation, Dockerized RTAB-Map, and object recognition |
| Motion controller | Custom ESP32 board that drives the wheels and returns encoder data |

```mermaid
flowchart LR
    Sensors["Depth camera and 360° LiDAR"] --> Jetson["Jetson Orin Nano<br/>FastAPI, ROS 2, RTAB-Map and recognition"]
    Browser["Browser<br/>Drive, map, Blockly and Python"] <-->|"Movement, camera and map"| Jetson
    Jetson <-->|"Serial motion and odometry"| ESP["ESP32 motion-control board"]
    ESP -->|"STEP and DIR"| Motors["Four stepper motors"]
    Encoders["Wheel encoders"] -->|"Wheel feedback"| ESP
```

I deployed RTAB-Map on the Jetson and displayed its point cloud with three.js. The mapper uses wheel odometry alongside LiDAR scans to estimate motion. During the object recognition demo, estimating distance from pixels inside the detection box let a program act on what it saw. That estimate can also pick up background pixels, which gives students a concrete limitation to explore.

## In the demos

| Demo or hardware | What it shows |
|---|---|
| [Object recognition](https://www.youtube.com/watch?v=cZcFlaRdrOE) | The browser displays detections from the robot. |
| [Visual programming](https://www.youtube.com/watch?v=qjsBGq3vpX0) | The Blockly interface for building a student program. |
| [Motion-control PCB](https://github.com/MatthewSak/snail-motion-control) | The four-layer board, power sequencing, and bench bring-up. |

The demos show the integration running on the robot. The [report](docs/engineering-report.md) describes the follow-up checks for mapping consistency, recognition accuracy, and control latency.

[Full SN.AI.l case study](https://matthewsakhno.com/sn-ai-l-building-an-ai-robot-at-isir/)

[All projects](https://github.com/MatthewSak/engineering-portfolio)

## Engineering report and project files

[Engineering report (PDF)](docs/engineering-report.pdf) · [Report source (Markdown)](docs/engineering-report.md)
