# App Config and Syntax Restrictions:
* Reserved characters in all SWELF Seacrh.txt and whitelist Configuration files are ':' and '~' char's
* Reserved character in the cosnoleappconfig.conf are the '=' char
* For config files all single lines that contain '#' will be treated as comments
* Remember that the event log for the app will need enough space to store logs from all the sources your searching. This will be important if you want to forward logs and the device is often off the network that the destination is on.