# DoorPi FAQ

#### DoorPi stops with error [sipphone.by_pjsua] dialtone is missing or not readable - create it now
delete the sound file and restart DoorPi
***
#### How do I start DoorPi as an application?
You can start DoorPi with the following command in your shell as an application:
`sudo /home/DoorPI/doorpi/main.py --configfile /home/DoorPI/conf/doorpi.cfg --trace`
No log-file will be written, you can read the log directly in the shell
***
#### Is there an status-file?
You can config a status-file in the droopy.cfg like:

[EVENT_OnTimeSecond]
10 = statusfile:/home/pi/doorpi/startup.log,last status: %Y-%m-%d %H-%M-%S

this will write a status-file every second containing the time of the last update.
syntax for the action status-file:
Action = statusfile
[file-name] = /home/pi/doorpi/startup.log
[message] = last status: %Y-%m-%d %H-%M-%S
***
#### Exception NameError: list index out of range
Die Pins wurden falsch definiert.
Bei PiFace lautet diese 0,1,2 und bei GPIO könnt ihr diese [HIER](http://www.element14.com/community/servlet/JiveServlet/previewBody/68203-102-6-294412/GPIO.png) nachlesen. Beachtet dass bei GPIO die Pin Nummer angegeben wird und nicht der GPIO Port!
***
#### [action.handler] error while fire action PjsipHandleEventsAction with args () and kwargs {'timeout': 50} for event_name OnTimeTick
Kommt vor wenn man DoorPi beenden will aber mit dem KeyboardInterrupt den handler von pjsua erwischt.
Ist nicht schlimm, der wird kurz darauf wieder aufgerufen!