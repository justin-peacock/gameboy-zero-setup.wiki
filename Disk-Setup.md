* Install [Retropie](https://retropie.org.uk/download/) using [Etcher](https://etcher.io/)
* Add blank ssh file to root of disk
* Add wpa_supplicant.conf with wifi credentials to root of disk

## Example wpa_supplicant.conf

```
country=US
update_config=1
ctrl_interface=/var/run/wpa_supplicant

network={
	ssid="YOUR SSID"
	psk="YOUR PASSWORD"
	scan_ssid=1
}
```