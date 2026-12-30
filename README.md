# Xiaomi mi flora

Script to read Xiaomi Flora values and publish it via MQTT to be used in Openhab or other home automation

It will scan for all Xiaomi miflora devices and publish the values to the MQTT server.

Paho (mqtt) and gatt libraries are required.

The script runs on Python 3 and Python 2.7.

to install on a current Debian, Ubuntu or Raspberry Pi OS :
```
sudo apt-get install python3-paho-mqtt python3-gattlib
```

or, to build gattlib with pip:
```
sudo apt-get install python3-pip python3-dev pkg-config libbluetooth-dev libglib2.0-dev libboost-python-dev libboost-thread-dev
pip3 install paho-mqtt gattlib
```

this requires Bluez 5.37 or higher to be installed as well.

To run this as non-root, give a private copy of Python the Bluetooth capability. Do not set it on the system Python, as every script run with it would get the capability too.
```
sudo apt-get install python3-venv libcap2-bin
python3 -m venv --copies --system-site-packages ~/miflora-venv
chmod 700 ~/miflora-venv
sudo setcap cap_net_raw+eip ~/miflora-venv/bin/python3
```
Then run the script with `~/miflora-venv/bin/python3`. If you installed with pip, run `~/miflora-venv/bin/pip install paho-mqtt gattlib` first.

to run this in an automated way every 30 min add to the crontab the script:
```
$ crontab -e
```
add the line:
```
*/30 * * * * /home/ubuntu/miflora-venv/bin/python3 /home/ubuntu/miflower.py >/dev/null 2>&1
```
(replace the last part with your file name & path)

Based on the script created by emeryth https://wiki.hackerspace.pl/projects:xiaomi-flora

