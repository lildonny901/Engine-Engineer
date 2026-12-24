# Engine Engineer

Engine Engineer 1.0.0 is a standalone desktop app for building engines. Mix and match every major engine part, watch the motor come together Sims-style on the engine stand, dyno it, and test it head-to-head against other cars' motors. It runs fully offline and is separate from the Automotive Engineer app.

## Download

Get the program from the [Releases](https://github.com/lildonny901/Engine-Engineer/releases) page:

- [EngineEngineer.zip](https://github.com/lildonny901/Engine-Engineer/releases/latest/download/EngineEngineer.zip)

## Install and run

**Requirements:** Python 3.8 or newer with Tkinter. Nothing else to install (standard library only).
If Tkinter is missing: Kali/Debian/Ubuntu `sudo apt install python3-tk`, Fedora `sudo dnf install python3-tkinter`, macOS `brew install python-tk`.

**Kali / Linux / macOS**
```bash
unzip EngineEngineer.zip
cd EngineEngineer
./run.sh            # or: python3 start.py
```

**Windows**
1. Install Python from https://www.python.org/downloads/ and tick "Add python.exe to PATH".
2. Unzip the download and open the EngineEngineer folder.
3. Double-click `run.bat` (or run `py -3 start.py`).

Self-test: `python3 start.py --check`

The full instructions are also inside the download (README file).
