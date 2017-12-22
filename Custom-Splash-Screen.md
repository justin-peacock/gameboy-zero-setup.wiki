[AJRedfern](http://www.sudomod.com/forum/viewtopic.php?f=42&t=1440) did an awesome job creating a splashscreen. I've included his latest (43v2-1) in this repo but be sure to check his thread for any updates.

First, connect to the pi and download the mp4 to the splashscreens directory/

```bash
cd ~/RetroPie/splashscreens
wget https://github.com/mrdink/gameboy-zero-setup/raw/master/splashscreens/GBZ-Splash-Screen.mp4
```

Next, load the Retropie Setup script.

```bash
sudo bash ~/RetroPie-Setup/retropie_setup.sh
```

Next, go to:

* Configurations / tools
* splashscreen
* Choose splashscreen
* Own/Extra splashscreens (from /home/pi/RetroPie/splashscreens)

Finally, select GBZ-Splash-Screen.mp4 and perform a reboot.