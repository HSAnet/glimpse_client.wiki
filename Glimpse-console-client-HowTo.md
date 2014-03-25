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