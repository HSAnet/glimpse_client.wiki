This will be obsolete once the distributor is working, for now:

- copy packackages from TeamCity (https://mplane.informatik.hs-augsburg.de/viewType.html?buildTypeId=MPlane_UbuntuTrusty -> Artifacts) to debmirror (rack39) /home/repository/repository/binary
- run `sudo -u repository ./update_packages.sh`