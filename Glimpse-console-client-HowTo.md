Add respository and install glimpse
```
deb http://debmirror.informatik.hs-augsburg.de/ubuntu/ binary/
sudo apt-get update
sudo apt-get install glimpse
```
This installs glimpse and its dependencies (QT)

Add glimpse user
```
sudo adduser --system glimpse
``` 

Change startup script
```
sudo vi /etc/init/glimpse-probe.conf
```

First start
```
sudo -H -u glimpse /opt/glimpse/mplane
```