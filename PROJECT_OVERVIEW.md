# Raspberry Pi AI Camera Project

## Project summary

This project documents a Raspberry Pi 5 camera dashboard that combines a USB webcam, a browser-based live stream, image-based waste classification, and text-to-speech through a speaker.

The setup notes describe a system built around Python and Flask, FFmpeg camera capture, a separate local vision-model server, and Piper text-to-speech.

> **Repository status:** The source material available for this update was the 35-page setup transcript, not the `pi-camera-studio.zip` application archive. This repository update adds documentation based on that transcript; it does not include or claim to include the runnable application source files.

## Main features described in the setup notes

- Live USB camera feed in a browser.
- Target camera mode of 1920×1080 at 30 FPS, using MJPEG where supported by the webcam.
- Up to six simultaneous viewers.
- Dashboard controls including fullscreen, pause/resume, automatic reconnect, and a data-saver mode.
- Snapshot capture and a downloadable gallery.
- Status information such as camera state, capture FPS, viewer count, and Raspberry Pi temperature.
- An image-analysis action that sends a camera snapshot to a vision model and displays an object name, a waste category, and an explanation.
- A text box that sends typed messages to the Raspberry Pi speaker.
- Optional offline neural text-to-speech using Piper.

The 75° field of view is a specification stated on the webcam packaging in the setup transcript. The software does not create or independently verify that field of view.

## Architecture

1. **Camera and capture:** The USB webcam supplies frames. The documented later implementation uses FFmpeg for capture.
2. **Web dashboard:** A Python/Flask server provides the webpage, static assets, stream endpoint, status endpoint, snapshots, and user actions.
3. **Waste analysis:** When a user requests analysis, the backend captures a frame and sends it to a separate local model server. The notes identify Liquid AI LFM2.5-VL-450M running through llama.cpp.
4. **Speech:** Typed messages, or an analysis result requested aloud, are converted to speech using Piper when configured and played through the USB speaker.

Video streaming and image analysis are separate operations: the notes describe analysis as user-triggered snapshot analysis, not continuous real-time object tracking.

## Running the documented setup on the Raspberry Pi

The transcript describes two terminal sessions on the Pi.

**Terminal 1 — start the waste-analysis model server:**

```bash
cd ~/pi-camera-studio
bash start-trash-ai.sh
```

Leave this process running.

**Terminal 2 — start the web dashboard:**

```bash
cd ~/pi-camera-studio
python3 app.py
```

Then open the dashboard in a browser using the Raspberry Pi's reachable address and port 8080:

```text
http://YOUR_PI_IP:8080
```

If Piper is configured, the transcript also describes selecting a voice with the `PIPER_MODEL` environment variable. See the original setup notes for the exact model-download and installation steps.

## Project responsibilities

| Area | Responsibilities | Outcome |
|---|---|---|
| AI model | Set up the pretrained vision model, run the model server, define waste-sorting instructions, and test sample objects. | Produces an object name, a category (TRASH, RECYCLE, or UNSURE), and a short explanation. |
| Website and user interface | Build the dashboard, camera player, controls, snapshot/gallery interface, analysis panel, and speech text box. | Gives users a browser interface for viewing the camera, requesting analysis, and sending speech messages. |
| Hardware and backend integration | Connect the camera and speaker, capture and distribute video, and connect the website to the model and audio services. | Connects the Raspberry Pi hardware, live stream, model server, and speech playback. |

## Important testing notes

The setup transcript records that some checks used simulated camera frames, mocked model responses, or simulated audio processes. It explicitly leaves real-device performance, actual speech playback, and waste-classification accuracy for testing on the Raspberry Pi.

Waste-sorting recommendations should be checked against local recycling rules. A label-reversal switch described in the transcript changes the model's output mapping; it does not retrain the model or improve recognition.

## Files still needed for a runnable repository

The setup transcript refers to a `pi-camera-studio.zip` archive containing the application. That archive was not included with the material available for this repository update. To make this repository installable, add the actual project files, including (where present):

- `app.py`
- `trash_detection.py`
- HTML templates
- `static/style.css` and `static/app.js`
- `requirements.txt`
- `install.sh`
- `setup-trash-ai.sh` and `start-trash-ai.sh`
- `enable-piper.sh`
- Any additional configuration or model setup files (do not commit large model weights or secrets)

