### Error: `GTK: cannot reach display` (or something like that)

Solution: `export DISPLAY=:0`

### Running on startup

Add the script to `/etc/rc.local`. Alternatively, do the solution mentioned in [Running on Rasberry Pi Startup](https://github.com/gannonprudhomme/Desktop-Control-Tablet/wiki/Running-on-Raspberry-Pi-Startup)

### Prevent the Pi from sleeping

Stack overflow: https://stackoverflow.com/a/49405686

RasPi Forums: https://www.raspberrypi.org/forums/viewtopic.php?t=255163

1) `sudo nano /etc/xdg/lxsession/LXDE-pi/autostart`
2) add the following lines:
```
@export DISPLAY=:0 # Needed for RasPi touch screen
@xset s off
@xset -dpms
```

## Hide the mouse

`sudo apt-get install unclutter`

`unclutter -idle 0 &`