# Ubuntu
## Install
Add respository and install glimpse
```
echo "deb http://distributor.measure-it.net/packages/ ubuntu-trusty/" | sudo tee /etc/apt/sources.list.d/glimpse.list
sudo apt-get update
sudo apt-get install glimpse-console
```
Long story short:
```
echo "deb http://distributor.measure-it.net/packages/ ubuntu-trusty/" | sudo tee /etc/apt/sources.list.d/glimpse.list && sudo apt-get update && sudo apt-get -y --force-yes install glimpse-console
```
This installs glimpse and its dependencies (QT).

Update glimpse regularly
```
sudo apt-get install cron-apt
echo "install glimpse -y --force-yes --allow-unauthenticated" | sudo tee /etc/cron-apt/action.d/2-glimpse
``` 
## Setup
The first start after installation will fail due to no login data, therefore:

```
sudo -H -u glimpse /opt/glimpse/mplane --register <mail>
sudo service glimpse-probe start
```


# Rasbian, Ubuntu ARM (for Beagle Bone / Raspberry Pi)
## Beagle Bone Ubuntu Installation
http://elinux.org/Beagleboard:Ubuntu_On_BeagleBone_Black

## Install
If not already installed:
```
sudo apt-get install upstart
reboot
```

Add respository and install glimpse
```
echo "deb http://debmirror.informatik.hs-augsburg.de/ubuntu/ raspberrypi/"  | sudo tee /etc/apt/sources.list.d/glimpse.list
sudo apt-get update
sudo apt-get install glimpse-console
```
Long story short:
```
echo "deb http://debmirror.informatik.hs-augsburg.de/ubuntu/ raspberrypi/"  | sudo tee /etc/apt/sources.list.d/glimpse.list && sudo apt-get update && sudo apt-get -y --force-yes install glimpse-console
```
This installs glimpse and its dependencies (QT).

Update glimpse regularly
```
sudo apt-get install cron-apt
echo "install glimpse-console -y --force-yes --allow-unauthenticated" | sudo tee /etc/cron-apt/action.d/2-glimpse
```
## Setup
The first start after installation will fail due to no login data, therefore:

```
sudo -H -u glimpse /opt/glimpse/mplane --register <mail>
sudo service glimpse-probe start
```

## BeagleBone with TP-Link WLAN (TL-WN725N V2)
TODO write here how it really works, hint: http://forum.ubuntuusers.de/topic/problem-mit-usb-adapter-tp-link-tl-wn725n-v2/#post-5536902


