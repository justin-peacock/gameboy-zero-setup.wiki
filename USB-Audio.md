`sudo nano /etc/modprobe.d/alsa-base.conf`

```bash
options snd_usb_audio index=0
options snd_bcm2835 index=1
options snd slots=snd-usb-audio,snd-bcm2835
```

## No sound during splash screen fix

`sudo nano /etc/init.d/asplashscreen` 

search for `omxplayer -o both -b --layer 10000 "$line"`

Change "both" to "alsa"

## Use hotkeys for volume

`sudo nano /opt/retropie/configs/all/retroarch.cfg`

update the following:

`input_volume_up` and `input_volume_down` to the keys you prefer