# JARVIS Mobile (Kivy Project)

This folder contains a simple JARVIS-style mobile prototype built with Python and Kivy. It is meant to show the structure of an Android app written in Python, even though the final APK build is not included.

## What this app does

- Shows a clean mobile UI with:
  - Title: “J.A.R.V.I.S.”
  - Text area for JARVIS’s reply
  - One-line text box where the user types a command
  - “Ask JARVIS” button
- Uses a small, offline “brain” inside `main.py` that:
  - Greets the user in a formal JARVIS tone
  - Can answer simple questions like the current time
  - Responds to a few simple commands (for example, “open youtube”, “open spotify”) with short text replies

This project is designed as a starting point for a full Android JARVIS assistant.

## Files in this project

- `main.py` – Kivy app with the UI and basic JARVIS logic.
- `buildozer.spec` – Configuration file used by Buildozer to build an Android APK.
- No virtual environment, build files, or caches are included here, only the clean source.

## How to run on a computer (Linux / WSL)

1. Install Python 3 and pip.
2. Install Kivy in a virtual environment, for example:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install "kivy[base]" "kivy[full]" --extra-index-url https://kivy.org/downloads/simple/

Run the app:
python main.py



A window will open where you can type into the box and press “Ask JARVIS” to see the reply.

Intended future work
Connect this mobile UI to the main desktop JARVIS “brain” over a local network API.

Add real voice input/output on Android.

Complete a stable APK build on a supported Python version.

This project is shared as a clean, minimal example of my attempt to bring my JARVIS assistant to mobile using Python and Kivy.