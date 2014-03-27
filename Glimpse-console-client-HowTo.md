# Ubuntu
Add respository and install glimpse
```
deb http://debmirror.informatik.hs-augsburg.de/ubuntu/ binary/
sudo apt-get update
sudo apt-get install glimpse
```
This installs glimpse and its dependencies (QT)

First start (add --passive 1 to get passive probe, this is saved in the config)
```
sudo -H -u glimpse /opt/glimpse/mplane --register <mail>
```

Update glimpse regularly
* install cron-apt
* add `install glimpse -y --force-yes --allow-unauthenticated` to `/etc/cron-apt/action.d/2-glimpse`

# Rasbian, Ubuntu ARM (for Beagle Bone / Raspberry Pi)

If not already installed:
```
sudo apt-get install upstart
reboot
```

Add respository and install glimpse
```
deb http://debmirror.informatik.hs-augsburg.de/ubuntu/ raspberrypi/
sudo apt-get update
sudo apt-get install glimpse-console
```
This installs glimpse and its dependencies (QT)

First start (add --passive 1 to get passive probe, this is saved in the config)
```
sudo -H -u glimpse /opt/glimpse/mplane --register <mail>
```
Update glimpse regularly
```
sudo apt-get install cron-apt
echo "install glimpse-console -y --force-yes --allow-unauthenticated" | sudo tee /etc/cron-apt/action.d/2-glimpse
```