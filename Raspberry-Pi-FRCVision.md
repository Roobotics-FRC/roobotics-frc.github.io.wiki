# Using the Web Interface
Go to `frcvision.local` in a browser [link here](http://frcvision.local). The web interface has 5 tabs (along the left side) and a switch to switch between read-only and writable (at the top).

## System Status
This tab should only be used when you need to restart the Pi. This can also be done by running `sudo reboot` if SSH'd in.

## Vision Status
This tab allows you to see the console output (be sure to enable it) and restart the camera service. To restart the service, click "Terminate" (the service will automatically restart).

The service is automatically restarted when a new camera configuration is saved from the web interface. If the configuration is modified via SSH, however, the service should manually be restarted here.

## Network Settings
This tab allows you to set the Pi's IP address. We don't do this. (note that this IP is separate from the IP on the local network (eth1) that the Axis camera is on. We have set the Pi's IP address on that network, but this tab configures its IP for Wi-Fi (the robot's network), which we do not do).

## Vision Settings
This tab allows you to configure the cameras connected to the Pi. The Network Tables section should have Client enabled, and Team Number 4373. We do not used Switched Cameras (cameras that are not always streaming). We use the USB cameras section (which, through our modifications, includes the Axis IP camera, and other IP cameras).

The USB Cameras section allows you to open the stream for the given camera. **Be aware, Safari and Shuffleboard do not reliably open streams. Try opening the stream in Chrome or Firefox.** Clicking on the camera name opens a tab (dropdown? section? some UI element) that allows you to configure the camera. When using the Axis camera, all we specify is the URL (and the name, which has no effect, but is required), as everything else is managed dynamically by the Axis camera.

To give the path/URL to the camera (LifeCams are actually USB cameras, with the default path of `/dev/video0`, presumably incrementing if multiple are plugged in), here is our process. For USB cameras, use the "Path" field and leave the "Custom Properties JSON" field blank. For IP cameras/cameras with a URL, use the "Custom Properties JSON" field and put a JSON object into it. Example follows:
```json
{"url": "http://192.168.0.90/mjpg/video.mjpg?resolution=640x480"}
```

Ensure you click "Save" (in the bottom left, after making the filesystem Writable) after modifying the config.

## Application

We use an "Uploaded Java jar" as the option for the "Application", because that was the only way that we could develop and test on our machines. Use the [RooVision2020](https://github.com/Roobotics-FRC/RooVision2020) project (or the current successor) to build the JAR to upload (see the README [here](https://github.com/Roobotics-FRC/RooVision2020/blob/c009d83045034810571dc6f41b714dfca4d123eb/README.md) or on master [here](https://github.com/Roobotics-FRC/RooVision2020/blob/master/README.md) for instructions).

# SSH'ing into the Pi
```sh
ssh pi@frcvision.local
```
Password is `raspberry`. Ignore the warnings about changing the default password. You have superuser access, so you can run commands with `sudo <command>`.

To make the filesystem writeable/switch it back to read-only, use the switch in the web interface.