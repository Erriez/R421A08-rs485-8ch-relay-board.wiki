```
sudo apt-get install virtualenv
virtualenv --python=python3 venv
source venv/bin/activate

sudo apt-get install python3-dev libgtk2.0-dev libgtk-3-dev freeglut3 freeglut3-dev libgstreamer-plugins-base0.10-dev libwebkitgtk-dev libwebkitgtk-3.0-dev libjpeg-dev libtiff-dev libsdl1.2-dev libnotify-dev

python -m pip install -r requirements.txt

sudo apt-get install git
git clone https://github.com/Erriez/R421A08-rs485-8ch-relay-board.git

python ./modbus.py --help
python ./relay.py --help
python ./relay_gui.py
```

Note: wxPython must be build from source which may take up to >20 minutes.