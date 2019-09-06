# Pi Installation
Standard install (configure wifi, raspi-config, hostname, etc.)

`sudo apt-get install python3-crypto python3-pip python3-gi python3-websocket python3-socketio-client python3-future python3-flask python-simplejson`

`sudo pip3 install flask-socketio`
`sudo pip3 install pygame`

`mkdir .r2_builders`

`git clone git@github.com:uk-r2-builders-club/droid_driving_course.git`

`cd droid_driving_course`

`mkdir db`
`mkdir static/members`
`mkdir static/droids`

`sudo ln -s /home/pi/droid_driving_course/r2course.service /etc/systemd/system/`

`sudo systemctl enable r2course`

`sudo systemctl start r2course`

`sudo apt-get install dnsmasq hostapd`
