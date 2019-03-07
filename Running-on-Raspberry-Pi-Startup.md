## Steps
To get it to run on startup on Debian Stretch(version 9), run 

`sudo nano /etc/xdg/lxsession/LXDE-pi/autostart` 

Then add the following line to the end of the script:

`@bash /absolute/path/start.sh`

If you have it in the home folder for the main user, this script will look like

`@bash /home/pi/start.sh`