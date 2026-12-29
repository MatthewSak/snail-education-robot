# SN.AI.l educational robot engineering report

Matthew Sakhno · Robotics engineering internship at ISIR, 2025

## Engineering objective

SN.AI.l is a robot for teaching students how a program can use live sensor data to change a physical behavior. The student works from a browser and can drive the robot, inspect its sensors, and try a program on the same platform. I developed the browser interface, integrated mapping and vision on the Jetson, and designed the board that drives the wheels. This report covers my integration work within the ISIR team project.

## System architecture

| Layer | Responsibility |
|---|---|
| Browser | Live camera, directional controls, three.js map visualization, a Blockly editor, and a text editor for Python. |
| Jetson Orin Nano | Linux, FastAPI, ROS 2 navigation, Dockerized RTAB-Map, and object recognition. |
| ESP32 board | Four stepper motor channels, wheel encoder capture, battery sensing, and startup and shutdown control. |
| Sensors | A depth camera and 360° LiDAR provide visual and range observations. Encoder feedback adds a separate measurement of wheel motion. |

The browser sends a movement request to FastAPI. The Jetson sends the resulting command over serial to the ESP32, which moves the wheels and reports wheel motion back. The camera returns a visual check to the student. Keeping mapping and inference on the robot meant the browser only had to present results and interaction controls.

## Integration results

### Browser control

The first working browser version showed a live camera view and a direction pad after two days of development. That baseline exercised the complete path from a control on the browser page to wheel movement and the visible response from the camera. The same browser-to-Jetson boundary was reused as mapping, vision, and student programming features were added.

### Mapping

RTAB-Map runs on the Jetson in Docker. The mapping system can use LiDAR scans together with wheel odometry to relate observations taken at different positions. A request to FastAPI starts a map session. The browser polls for its state every five seconds and shows the resulting point cloud in a three.js viewer. The browser controls and map view are part of the same interface.

### Vision and student programming

The vision integration uses YOLOv8 with ONNX Runtime for predefined classes and includes custom recognition work using NanoOWL and MobileNetV2 embeddings. In the published depth demo, the software uses aligned OAK-D depth readings and estimates the object’s range by averaging depth values in its detection box. The process gives a Blockly or Python exercise a useful input for a stop condition. Background pixels inside the box can bias that distance, especially if the object only occupies a small part of the detected area.

## Demonstrated behavior and follow-up checks

| System check | Public evidence | Follow-up check |
|---|---|---|
| Browser-to-wheel control | The browser can issue movements while showing the live camera response. | Compare requested movement with direction and encoder feedback over the complete serial path. |
| Map session | A student can start RTAB-Map and view its point cloud from the same page used for control. | Repeat one route and compare map consistency across runs. |
| Detection-to-action | The public walkthrough shows a detection and the visual programming interface. | Try the same stop condition with different backgrounds and compare the distance estimate to a known reference distance. |

The public demonstrations show the integration in operation. A controlled evaluation would be needed to quantify mapping accuracy, recognition performance, or control latency.

## Published demos and documentation

- [Object recognition demo](https://www.youtube.com/watch?v=cZcFlaRdrOE)
- [Visual programming demo](https://www.youtube.com/watch?v=qjsBGq3vpX0)
- [Public SN.AI.l case study and project photographs](https://matthewsakhno.com/sn-ai-l-building-an-ai-robot-at-isir/)
- [Motion-control board report and electrical architecture](https://github.com/MatthewSak/snail-motion-control)
