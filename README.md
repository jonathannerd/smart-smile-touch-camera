<h1 align="center">Smart Smile &amp; Touch Camera</h1>

<p align="center">
  <strong>Smile to take a photo. Tap the sensor to start or stop a video.</strong><br>
  Watch the live feed and download your latest captures from a browser on the same network.
</p>

<p align="center">
  <a href="#hardware-and-wiring">Wiring</a> &nbsp;·&nbsp;
  <a href="#setup">Setup</a> &nbsp;·&nbsp;
  <a href="#run-the-camera">Run</a> &nbsp;·&nbsp;
  <a href="#troubleshooting">Troubleshooting</a>
</p>

## How it works

On the Raspberry Pi 5, a single [Python capture loop](smileTouchCamera.py) reads 1280 × 720 frames from Picamera2.

- **OpenCV** uses Haar cascades to find faces and check each one for a smile. The camera saves a timestamped JPEG, then waits three seconds before taking another photo.
- A **capacitive touch sensor** on GPIO17 toggles recording. The first tap starts an MJPEG recording. The second saves the AVI file for download.
- **Flask** streams the latest JPEG frames to the browser. The dashboard checks recording status, recent events and filenames once a second.

## Hardware and wiring

<p align="center">
  <a href="docs/raspberry-pi-5.jpg"><img src="docs/raspberry-pi-5.jpg" alt="Raspberry Pi 5 with the camera ribbon cable attached" width="27%"></a>
  &nbsp;
  <a href="docs/ov5647-camera.jpg"><img src="docs/ov5647-camera.jpg" alt="OV5647 camera module and ribbon cable" width="27%"></a>
  <br>
  <sub>Raspberry Pi 5 and OV5647 camera module</sub>
</p>

With the Pi powered off, connect the 5 MP OV5647 camera to `CAM/DISP 0` using a 22-pin to 15-pin CSI ribbon cable. Use three jumper wires to connect the capacitive touch sensor.

![Touch sensor wiring. VCC connects to physical pin 1 for 3.3 V, GND to pin 6, and OUT to pin 11 for GPIO17.](docs/wiring-diagram.png)

Use **3.3 V** for the sensor. Match the labels on your module to the physical pins on the Pi.

| Sensor | Raspberry Pi 5 |
| --- | --- |
| VCC / + | Pin 1 (3.3 V) |
| GND / − | Pin 6 (ground) |
| OUT / SIG | Pin 11 (GPIO17) |

## Setup

### 1. Install the software

On Raspberry Pi OS Lite, clone the repository and install the [required packages](requirements-apt.txt).

```bash
cd ~
sudo apt update
sudo apt install -y git
git clone https://github.com/jonathannerd/smart-smile-touch-camera.git
cd smart-smile-touch-camera
sudo apt install -y $(cat requirements-apt.txt)
```

### 2. Configure the camera

Edit `/boot/firmware/config.txt` so its `[all]` section includes the [camera settings](camera-config.txt) below. Replace any existing `camera_auto_detect` line in that section.

```ini
[all]
camera_auto_detect=0
dtoverlay=ov5647,cam0
```

Run `sudo reboot`. After the Pi restarts, reconnect and run `rpicam-hello --list-cameras`. Look for `ov5647` in the output.

## Run the camera

The default output folders are `/home/pi/smileTouchProject/photos` and `/home/pi/smileTouchProject/videos`. If your account uses another home directory, update `photoFolder` and `videoFolder` in [smileTouchCamera.py](smileTouchCamera.py) before starting.

```bash
cd ~/smart-smile-touch-camera
hostname -I
python3 smileTouchCamera.py
```

Open `http://<pi-address>:5000` on a device on the same trusted network. Use the Pi’s local IP address from `hostname -I`. The address printed by the script, `http://192.168.2.2:5000`, is an example from the original Ethernet setup.

1. Smile at the camera. When the dashboard reports a saved photo, select **Download Latest Photo**.
2. Tap the sensor and check that the dashboard shows **Recording: YES**.
3. Tap again. Once the filename appears, select **Download Latest Video**.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No camera listed | With the Pi off, reseat both ends of the ribbon cable. Check `CAM/DISP 0` and the `ov5647,cam0` overlay. |
| OpenCV cannot load a cascade | Install `opencv-data`. Check for `haarcascade_frontalface_default.xml` and `haarcascade_smile.xml` under `/usr/share/opencv4/haarcascades/`. |
| Touches do not toggle recording | Check the three connections above. The script uses `pull_up=True` and listens for the GPIO Zero button’s `when_released` event by default. |
| The dashboard does not load | Confirm both devices are on the same local network and use the Pi’s current IP address with port `5000`. |
| The video does not play | Open the MJPEG AVI file in VLC or convert it with FFmpeg. |
