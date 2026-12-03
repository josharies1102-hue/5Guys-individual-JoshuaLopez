# Project Files Guide

This guide explains the main files used by the Raspberry Pi AI Camera project.

**Note:** The repository currently contains the README only. The files below are referenced in the project setup notes, but the original application source archive has not been added yet.

## Main application files

- `app.py` - Runs the Flask website and handles the camera stream, snapshots, and dashboard requests.
- `trash_detection.py` - Connects the snapshot analysis feature to the AI model.
- `templates/` - Contains the HTML page or pages that make up the website.
- `static/style.css` - Controls the website's appearance, layout, and styling.
- `static/app.js` - Handles website interactions, such as camera controls, snapshots, and displaying analysis results.

## Setup and support files

- `requirements.txt` - Lists the Python packages needed by the application.
- `install.sh` - Helps install the project's required software and dependencies.
- `setup-trash-ai.sh` - Prepares the local AI model and its runtime.
- `start-trash-ai.sh` - Starts the local AI service used for snapshot analysis.
- `enable-piper.sh` - Sets up or enables Piper text-to-speech for speaker output.

