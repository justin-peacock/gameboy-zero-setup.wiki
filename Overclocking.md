`sudo nano /boot/config.txt`

Add the following to the end of this file:

```bash
# Overclocking
arm_freq=1000
gpu_freq=500
core_freq=500
sdram_freq=500
sdram_schmoo=0x02000020
over_voltage=2
sdram_over_voltage=2
```

[More info](https://retropie.org.uk/docs/Overclocking/#raspberry-pi-zero)