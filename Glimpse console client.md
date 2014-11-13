# Repos
```
http://distributor.measure-it.net/packages/ ubuntu-trusty/ 
http://distributor.measure-it.net/packages/ debian-jessie/
http://distributor.measure-it.net/packages/  rpi-raspbian-jessie/
```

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
echo "install glimpse-console -y --force-yes --allow-unauthenticated" | sudo tee /etc/cron-apt/action.d/2-glimpse
``` 
## Start
The first start after installation will fail due to no login data, therefore:

```
sudo -H -u glimpse /opt/glimpse/mplane --register <mail>
sudo service glimpse-probe start
```

