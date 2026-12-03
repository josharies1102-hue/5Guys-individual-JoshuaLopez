# Raspberry Pi AI Camera Project

A Raspberry Pi 5 camera dashboard that brings together a USB camera, a browser-based live stream, snapshot-based waste analysis, and speaker output.

This repository documents the team project, the system architecture, my contributions, and the setup and testing process.

## What the project does

- Streams the USB camera feed to a browser dashboard.
- Targets 1920 × 1080 at 30 FPS when the camera supports the selected capture mode.
- Supports multiple viewers, with a documented target of up to six simultaneous connections.
- Provides fullscreen, pause/resume, reconnect, and data-saver controls.
- Captures snapshots and provides a gallery for viewing or downloading them.
- Displays camera and system status, including capture FPS, viewer count, and Raspberry Pi temperature.
- Lets a user request an image analysis of a snapshot and view the predicted object, waste category, and explanation.
- Sends typed text to a connected speaker using text-to-speech.

**Important:** The camera stream and AI analysis are separate features. The model analyzes a snapshot when the user requests it; it does not continuously track or classify every video frame.

## My part of the project

My main contributions were setting up remote access, configuring the USB camera, and building the website that made the system usable. I also connected the dashboard to the camera, model service, and speaker features so the parts could work together.

| Area | What I worked on | What it enabled |
|---|---|---|
| Remote access | Set up Tailscale between the Raspberry Pi and authorized viewing devices. | Remote access to the Pi and its dashboard. |
| Camera setup | Checked the USB webcam's supported V4L2 modes and configured MJPEG capture. | A shared camera stream targeting 1920 × 1080 at 30 FPS. |
| Website design and development | Designed and built the dashboard layout and user interface with HTML, CSS, and JavaScript, organizing the live camera view, controls, status details, snapshot gallery, and analysis results into one page. | A clear, easy-to-use interface with live video, fullscreen and pause/resume controls, snapshot access, visible system status, and a layout that also works on mobile screens. |
| Integration | Connected dashboard actions to camera snapshots, the local model service, and the speaker queue. | An Analyze action with paired image/results, plus typed or spoken feedback. |

The pretrained vision model was a team component. I did not create or train the model, so I do not claim authorship of its model weights.

## Technology and attribution

| Component | Technology | Role |
|---|---|---|
| Device | Raspberry Pi 5 | Hosts camera capture, the dashboard, and local services. |
| Remote network | Tailscale | Connects authorized devices to the Pi. |
| Capture | FFmpeg / Linux V4L2 | Reads compressed webcam frames. |
| Backend | Python / Flask | Serves the page, stream, snapshots, and job endpoints. |
| Frontend | HTML / CSS / JavaScript | Provides the player, controls, status, and results. |
| Team model | LiquidAI LFM2.5-VL-450M, GGUF | Interprets requested snapshots. |
| Model runtime | llama.cpp | Runs the local inference service. |
| Speech | Piper or eSpeak NG; ALSA aplay | Synthesizes and plays typed text or requested feedback. |

Development included AI-assisted code generation and troubleshooting. Hardware observations and on-device testing are distinguished from automated tests. Third-party software and downloaded models retain their own licenses; model weights, voices, credentials, and private device addresses are not included here.

## Run it on a Raspberry Pi

The setup notes describe a 64-bit Raspberry Pi OS installation and a USB camera that supports MJPEG at 1920 × 1080, 30 FPS.

For the complete application, the setup process uses two terminal sessions:

**Terminal 1 — prepare and start the AI service**

```bash
cd ~/pi-camera-studio
bash setup-trash-ai.sh
bash start-trash-ai.sh
```

Leave the AI service running.

**Terminal 2 — start the camera dashboard**

```bash
cd ~/pi-camera-studio
python3 app.py
```

Open the dashboard from an authorized device using the Pi's reachable address and port 8080:

```text
http://YOUR_PI_IP:8080
```

The setup transcript also documents optional Piper voice configuration and installation steps. See [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md) for the expanded architecture and setup notes.

> **Repository contents:** This repository currently contains project documentation, not the complete runnable application. The original `pi-camera-studio.zip` source archive was not included in the materials available for this update. The commands above describe the documented application setup; they will not run from this repository until the application files and setup scripts are added.

## Project status and limitations

This is a student integration project, not a validated waste-sorting product.

- The vision model analyzes requested snapshots; it does not draw tracking boxes or classify all video frames continuously.
- Sorting suggestions may be incorrect and should be checked against local recycling rules.
- An optional `SWAP_TRASH_LABELS=1` setting was documented as a reversible workaround for inverted labels. It changes the output mapping; it does not retrain the model or improve recognition accuracy.
- The dashboard does not have an application login. Access to the Pi's network interfaces and Tailscale devices must be controlled carefully.
- The setup notes record that some tests used simulated frames, mocked model responses, or simulated audio. Actual camera performance, model accuracy, and speaker playback still require testing on the target hardware.

## Verification

The setup notes describe these checks for the complete application:

```bash
python3 -m pip install -r requirements.txt
python3 -m unittest discover -s tests -v
```

Tests use simulated frames and model/audio boundaries. They check viewer admission and release, malformed frame handling, image/result pairing, model response validation, and label-mapping behavior. They do not establish real-device frame rate, Tailscale throughput, model accuracy, or speaker volume.

## Team responsibilities

| Area | Responsibility |
|---|---|
| AI model | Set up and test the pretrained vision model and its waste-sorting instructions. |
| Website and user interface | Build the dashboard, camera player, controls, snapshot/gallery interface, analysis panel, and speech text box. |
| Hardware and backend integration | Connect the camera and speaker, distribute the video stream, and connect the dashboard to the model and audio services. |

## Work log

- **Work day 1:** Formed the 5 Guys group and set up Tailscale for remote work on the Raspberry Pi.
- **Work day 2:** Held the first meeting; worked on the website, explored text-to-speech and camera filters, uploaded the model to the Pi, and tested the Pi's limits.
- **Work day 3:** Worked on website and code quality-of-life features.
- **Work day 4:** Finished quality-of-life features and addressed final model bugs before the demo.

## Related project experience

My earlier **IndividualPR — Emotion Music** project also connected webcam classification to a physical output, using Teachable Machine, Python, and serial messages to an Arduino buzzer. It provided related experience with an input → processing → output workflow.

---

For the longer project description and architecture notes, see [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md).
