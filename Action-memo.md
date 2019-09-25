This is a memo to remind you available stuff when you write a Cleep action.

## Language
For now an action must be written in Python2.7. This is mandatory because your action is run within Cleep which is written in Python2.7

> Python2.7 won't be supported passing January 1 2020 (see [PEP-373](https://www.python.org/dev/peps/pep-0373/)) and it is plan to migrate Cleep to Python3.X as soon as possible.

## Imports
You can use python import feature directly in your action to use extra functions (typically it is often useful to import time library to format time)

## Available variables

### logger
This variable must be used to log messages. Using it also allows you to debug your script directly in Actions application

### event
This variable will contain received event that triggers your action.
> For now this variable is available only during action execution but not during debug session

Event is a Python dict:
```
{
    event (str): event name.
    params (dict): event parameters. Can be None.
    startup (bool): True if event is a startup event.
    device_id (str): device identifier if event sent from a virtual device.
    from (str): application that emits event. Can be None.
}
```

### Available functions

### command
Command function will help you interact with other applications to trigger something or simply request data from application.

A command will always return response like this:
```
{
    error (bool): True if command failed for any reason
    message (str): error message if error occured. Can be None
    data (any): response data. Can contains any data type (bool, str, dict, list...). Can be None if command returns nothing
}
```

It is recommand to always check response error flag to avoid errors in rest of your action.

The example below illustrates how to display sunset of the day:
```python
sun_times = command('get_sun', 'parameters')
if not sun_times['error']:
    logger.info('Sunset @ %s' % time.ctime(sun_times['data']['sunset']))
```