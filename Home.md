## Description
An action is a python script executed every time an event is received by the application.

For now an action must be written in Python2.7. This is mandatory because your action is run within Cleep which is written in Python2.7

> Python2.7 won't be supported passing January 1 2020 (see [PEP-373](https://www.python.org/dev/peps/pep-0373/)) and it is planned to migrate Cleep to Python3.X as soon as possible.

## How it works
Cleep system is based on event. Any installed Cleep application triggers some events to make available some informations. Your action will received all those events.

It's your job to filter useful events (or not) according to your needs and to execute some piece of code to trigger something else.

To help you to create action, you will find some variables and functions (see [Memo](Memo)). You will also find in action editor a debug area that allows you to execute your action and get outputs.

## Use cases
* create your own cron job using [parameters.time.now](https://github.com/tangb/cleepmod-parameters/blob/master/backend/parametersTimeNowEvent.py) event
* send an email when a [sensors.motion.on](https://github.com/tangb/cleepmod-sensors/blob/master/backend/sensorsMotionOnEvent.py) event is triggered
* ... anyway it offers you to create all you can imagine ;-)