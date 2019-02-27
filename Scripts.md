## Getting the Raspberry Pi set up

Create a script called `start.sh` in your main `/home/pi/` folder(the current folder when you first ssh into it). In it, paste the script below.

```bash
cd PathToRepo/
export DISPLAY=:0
xhost 

```