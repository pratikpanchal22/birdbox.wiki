Welcome to the birdbox wiki!

[Architecture (limited access)](https://drive.google.com/file/d/1IEZaV9lqjrUC6RJYMnZbJW7_g2BrMf-B/view?usp=sharing)

## Installation and Setup:

### OS:
1. Use Raspbian Lite from https://www.raspberrypi.org/downloads/raspbian/
2. Use the official imager to write the Raspbian Lite to the SD card. 
3. Recommended SD card size for this app: 8GB and higher

### Post OS installation:
1. Change default password for user pi `passwd`

2. Add application user. This will be the user against which the application will be run:
   1. `sudo adduser appuser`
   2. Check groups for default user pi: `groups`
   3. Add appuser to all those groups: `sudo adduser appuser <groupName>`

3. Enable passwordless sudo for appuser:
   1. `sudo visudo`
   2. Add this at the end: `appuser ALL=(ALL:ALL) NOPASSWD:ALL`

4. Reboot and login as appuser: `sudo reboot`

### OS Configuration (Raspberry Pi Software configuration Tool (raspi-config)):
1. `sudo raspi-config`
2. Set Network Options > Hostname (N1)
3. Set Network Options > Wi-fi (N2)
4. Enable Network Options > Network interface names (N3)
5. Set Localisation Options > Change Timezome (I2)
6. Disable Interfacing Options > Camera (P1) 
7. Enable Interfacing Options > SSH (P2) 