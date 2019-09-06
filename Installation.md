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

<!-- WIKIDOC HTMLHEAD
<html>
 <head>
  <STYLE type='text/css'>
	html { font-family: Verdana, Geneva, sans-serif; font-size: 13px; }
	.covertitle { padding-top: 40%; text-align: right; font-size: 40px; }
	.generated { font-size: 12px; }

	table { border-collapse: collapse;  margin: 1em auto 1em auto; width: 90%; border: 1px solid #ccc; }
	tr td:first-child { border-right: 1px solid #ccc; width: 2.5cm !important;  }
	table tr:first-child { background-color: #ddd; }
	table td { font-family: Verdana,Geneva,sans-serif; font-size: 8pt; vertical-align: top; padding: 5px; }

	h1 { page-break-before: always; font-size: 26.6px; }
	h2 { margin-top: 3ex; font-size: 20px; }
	h3 { margin-top: 3ex; 13.3px}

	.breakbefore { page-break-before: always; }
	.wiki_only { display: none; }
  </STYLE>
 </head>
 <body>
WIKIDOC HTMLHEAD -->

<!-- WIKIDOC HTMLFOOT
 </body>
</html>
WIKIDOC HTMLFOOT -->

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
