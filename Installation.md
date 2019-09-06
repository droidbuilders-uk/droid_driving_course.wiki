<!-- WIKIDOC CONFIG
--filename documentation.pdf
--page-size A4
--margin-top 2cm
--margin-left 2cm
--margin-bottom 2cm
--margin-right 2cm
--footer-font-name Verdana
--footer-font-size 6
--footer-spacing 10
--footer-right [page]
WIKIDOC CONFIG -->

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
