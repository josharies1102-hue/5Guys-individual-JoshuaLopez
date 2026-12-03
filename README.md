# Raspberry Pi AI Camera Project

A Raspberry Pi 5 camera dashboard that brings together a USB camera, a browser-based live stream, snapshot-based waste analysis, and speaker output.

This repository documents the team project, system architecture, my personal contributions, and the setup and testing process.

## What the project does

- Streams the USB camera feed to a browser dashboard.
- Supports multiple viewers, with up to six simultaneous connections.
- Provides fullscreen, pause/resume, reconnect, and data-saver controls.
- Captures snapshots and provides a gallery for viewing or downloading them.
- Displays camera and system status, including capture FPS, viewer count, and Raspberry Pi temperature.
- Lets a user request an image analysis of a snapshot and view the predicted object, waste category, and brief explanation.
- Can send typed text to a connected speaker using text-to-speech.

## My part of the project

My main contributions were setting up remote access, configuring the USB camera, and building the website that made the system usable. I also helped to connect the dashboard to the camera, model service, and speaker features so the parts could work together.

What I worked on 
-Remote access to the Pi and its dashboard.
-Designed and built (alongside Jeridin) the dashboard layout and user interface with HTML, CSS, and JavaScript, organizing the live camera view, controls, status details (such as viewer count and Pi temperature), snapshot gallery, and analysis results into one page. 
-Connected dashboard actions to camera snapshots, the local model service, and the speaker queue.


## Technology and attribution

| Component | 
|---|---|---|
| Raspberry Pi 5 | Main device | Runs the camera, website, and local services. |
| Tailscale | Remote connection | Lets authorized devices connect to the Pi. |
| FFmpeg / V4L2 | Camera capture | Reads video from the USB camera. |
| Python / Flask | Backend | Runs the website and connects its features. |
| HTML / CSS / JavaScript | Frontend | Builds the dashboard and its controls. |
| LiquidAI vision model | AI model | Analyzes snapshots and suggests a waste category. |
| llama.cpp | Model runtime | Runs the AI model locally. |
| Piper / eSpeak NG | Text-to-speech | Reads text aloud through the speaker. |

## Running the project

The project is designed to run on a Raspberry Pi with a compatible USB camera.

The AI service and website run in separate terminals:

**Terminal 1 — AI service**

```bash
cd ~/pi-camera-studio
bash setup-trash-ai.sh
bash start-trash-ai.sh
```

**Terminal 2 — Website**

```bash
cd ~/pi-camera-studio
python3 app.py
```

Then Raspberry Pi's address and port 8080:

```text
http://YOUR_PI_IP:8080
```

## Project notes
- The AI analyzes a snapshot when a user requests it. It does not continuously analyze the live video.
- The AI's waste-sorting suggestions weren't always correct, modifications had to be made to get the right suggestions.
- The dashboard does not have its own login, so access had to be limited to authorized devices with the website IP on the isunet network.

## Testing

The project includes automated tests for parts of the application. The documented commands are:

```bash
python3 -m pip install -r requirements.txt
python3 -m unittest discover -s tests -v
```

*Note - Testing was done by mostly other group members, but I was present to witness accuracy. First day of testing was 90% accurate, second day accuracy needed to be greatly improved, then it was.

## Team

- **AI model: Alex/Ameah** Set up and test the model used to identify objects and suggest waste categories.
- **Website: Josh/Jeridin** Create the dashboard, camera controls, snapshot gallery, and results display.
- **Hardware and backend: Nate/Brandon** Connect the camera and speaker to the Raspberry Pi and make the different parts work together.

