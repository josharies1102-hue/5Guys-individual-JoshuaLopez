# Raspberry Pi AI Camera Project

A Raspberry Pi 5 camera dashboard that brings together a USB camera, a browser-based live stream, snapshot-based waste analysis, and speaker output.

This repository documents the team project, the system architecture, my contributions, and the setup and testing process.

## What the project does

- Streams the USB camera feed to a browser dashboard.
- Supports multiple viewers, with up to six simultaneous connections.
- Provides fullscreen, pause/resume, reconnect, and data-saver controls.
- Captures snapshots and provides a gallery for viewing or downloading them.
- Displays camera and system status, including capture FPS, viewer count, and Raspberry Pi temperature.
- Lets a user request an image analysis of a snapshot and view the predicted object, waste category, and brief explanation.
- Can send typed text to a connected speaker using text-to-speech.
- The camera stream and AI analysis are separate features.

## My part of the project

My main contributions were setting up remote access, configuring the USB camera, and building the website that made the system usable. I also connected the dashboard to the camera, model service, and speaker features so the parts could work together.

What I worked on 
-Remote access to the Pi and its dashboard.
-Designed and built (alongside Jeridin) the dashboard layout and user interface with HTML, CSS, and JavaScript, organizing the live camera view, controls, status details (such as viewer count and Pi temperature), snapshot gallery, and analysis results into one page. 
-Connected dashboard actions to camera snapshots, the local model service, and the speaker queue.

The pretrained vision model was a team component. I did not create or train the model, so I do not claim authorship of its model weights.

## Technology and attribution

| Component | Technology | What it does |
|---|---|---|
| Raspberry Pi 5 | Main device | Runs the camera, website, and local services. |
| Tailscale | Remote connection | Lets authorized devices connect to the Pi. |
| FFmpeg / V4L2 | Camera capture | Reads video from the USB camera. |
| Python / Flask | Backend | Runs the website and connects its features. |
| HTML / CSS / JavaScript | Frontend | Builds the dashboard and its controls. |
| LiquidAI vision model | AI model | Analyzes snapshots and suggests a waste category. |
| llama.cpp | Model runtime | Runs the AI model locally. |
| Piper / eSpeak NG | Text-to-speech | Reads text aloud through the speaker. |

The project uses third-party software and a pretrained AI model. Their original licenses and credits still apply.

## Running the project

The project is designed to run on a Raspberry Pi with a compatible USB camera.

The AI service and website run in separate terminals:

**Terminal 1 — Start the AI service**

```bash
cd ~/pi-camera-studio
bash setup-trash-ai.sh
bash start-trash-ai.sh
```

**Terminal 2 — Start the website**

```bash
cd ~/pi-camera-studio
python3 app.py
```

Then open the dashboard in a browser using the Raspberry Pi's address and port 8080:

```text
http://YOUR_PI_IP:8080
```

> **Note:** The repository currently contains documentation, not the complete application. The original `pi-camera-studio.zip` source files still need to be added before these commands can be run from this repository.

## Project status and limitations

This was a student project that brought together a camera, website, AI model, and speaker.

- The AI analyzes a snapshot when a user requests it. It does not continuously analyze the live video.
- The AI's waste-sorting suggestions may not always be correct.
- Some tests used simulated camera frames, model responses, or audio. The complete system still needs to be tested on the Raspberry Pi.
- The dashboard does not have its own login, so access should be limited to authorized devices.

## Testing

The project includes automated tests for parts of the application. The documented commands are:

```bash
python3 -m pip install -r requirements.txt
python3 -m unittest discover -s tests -v
```

These tests check parts of the camera, model, and dashboard workflow. They do not prove the camera's real-world performance or the AI's accuracy.

## Team responsibilities

- **AI model:** Set up and test the model used to identify objects and suggest waste categories.
- **Website:** Create the dashboard, camera controls, snapshot gallery, and results display.
- **Hardware and backend:** Connect the camera and speaker to the Raspberry Pi and make the different parts work together.

## Work log

- **Work day 1:** Formed the 5 Guys group and set up Tailscale for remote work on the Raspberry Pi.
- **Work day 2:** Worked on the website, tested text-to-speech and camera filters, added the model to the Pi, and explored the Pi's limits.
- **Work day 3:** Added improvements to the website and code.
- **Work day 4:** Finished the website improvements and worked on final model bugs before the demo.

## Related project experience

My earlier **IndividualPR — Emotion Music** project also used a webcam and a model to trigger an output through an Arduino buzzer. This gave me experience connecting an input, processing, and output.

---

For more technical details, see [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md).
