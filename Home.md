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
8. Disable Interfacing Options > VNC (P3)
9. Enable Interfacing Options > SPI (P4)
10. Enable Interfacing Options > I2C (P5)
11. Interfacing Options > Serial (P6): Disable serial login shell and Enable serial interface hardware
12. Enable Interfacing Options > 1-Wire (P7)
13. Disable Interfacing Options > Remote GPIO (P8)

14. Advanced Options > Expand filesystem (A1)
15. Set audio output to 3.5mm:  Advanced Options > Force 3.5mm headphone jack

Finish and reboot. 

### Environment setup
1. `sudo apt-get update`
2. `sudo apt-get upgrade`
3. Vim: `sudo apt-get install vim`
4. Mpg321: `sudo apt-get install mpg321`
5. Verify that python 3.7 is installed: `ls /usr/bin/python*`
6. Verify that default python points to python 3.7: `python --version`
7. If python 3.7 is not default, set it to default by assigning it the highest priority (largest integer):  
   `sudo update-alternatives --install /usr/bin/python python /usr/bin/python2 1`  
   `sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.7 2`
8. Reverify: Step 6
9. Install pip3: `sudo apt-get install python3-pip`
10. Verify pip version is 18.1 or greater: `pip --version`
11. Install git: `sudo apt-get install git`

### Database installation and setup

1. Install MySQL / MariaDB: `sudo apt-get install mariadb-server`
2. Check version: `mysql --version`  
    `mysql  Ver 15.1 Distrib 10.3.22-MariaDB, for debian-linux-gnueabihf (armv8l) using readline 5.2`
3. Change root password:
   1. `sudo mysql -u root`
   2. `use mysql;`
   3. `update user set password=PASSWORD("password") where User='root';`
   4.  `flush `privileges;`
4. Add new application user:
   1. `create user 'user'@'localhost' identified by 'password';`
   2. `grant all privileges on * . * to 'user'@'localhost';` (Modify to grant appropriate privileges)
   3. `flush `privileges;`

### Application setup
1. Clone git repository in home directory:  
`cd`
`git clone https://github.com/pratikpanchal22/birdbox.git`
2. `cd birdbox`
3. Install all dependencies: `pip3 install -r requirements.txt`
  
**Database setup**  
`mv BirdBox - birdbox_table.csv birdbox/application/setup/.`  
`cd birdbox/.`
`python3 -m application.setup.importCsv`  
`python3 -m application.setup.initializeSettingsTable`

**Clean up birdBoxTable:**  
Log in to MySql from commandline: `mysql -u user -p`  
`use birdbox;`  
`SET SQL_SAFE_UPDATES = 0;`  
`UPDATE birdboxTable SET name = REPLACE(name, '\r', '') WHERE name LIKE '%\r';`  
`SET SQL_SAFE_UPDATES = 1;`  
  
### Manual Run:  
1. Hardware controller:  
`cd birdbox/.`  
`python3 hardwareController.py`  
  
2. Web App:  
`cd birdbox/application/.`  
`sudo python3 app.py`  