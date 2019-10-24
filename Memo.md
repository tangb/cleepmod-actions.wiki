This is a memo to remind you available helpers when you write a Cleep action.

# Language
For now an action must be written in Python2.7. This is mandatory because your action will run within Cleep which is written in Python2.7

# Imports
You can use python import feature directly in your action to use extra functions (typically it is often useful to import time library to format time)

```
import time
print('timestamp: %s' % time.time())
```

# Header
The action header is a comment area you can use to describe or explain something in your action.

This area is also used by system to store useful informations. But you can't read it using this editor.

# Available variables

## logger
This variable must be used to log messages. Using it also allows you to debug your script directly in Actions application
```
# log messages in your application
logger.debug('This is a debug message')
logger.info('This is an info message')
logger.warn('This is a warning message')
logger.error('This is an error message')
logger.fatal('This is a fatal message')
```

Logger variable refers to a Python logger instance which name is your script name.

## event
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

# Available functions

## command()
Command function will help you interact with other applications to trigger something or simply request data from other application.

### Parameters
```
command(command_name, recipient, parameters, timeout)
  - command_name (str): command name. See application API documentation.
  - recipient (str): name of application that holds the command.
  - parameters (dict): dict of parameters to send to command. By default None.
  - timeout (float): max duration of command. Default 3 seconds.
```

### Response
```
{
    error (bool): True if command failed for any reason
    message (str): error message if error occured. Can be None
    data (any): response data. Can contains any data type. Can be None if command returns nothing
}
```

It is recommand to always check response error flag to avoid errors in rest of your action.

### Example
The example below illustrates how to display sunset of the day:
```python
sun_times = command('get_sun', 'parameters')
if not sun_times['error']:
    logger.info('Sunset @ %s' % time.ctime(sun_times['data']['sunset']))
```

## var_defined()
Use this function to check if a variable is defined. It is useful to declare and init variables and to avoid crash during execution.

### Parameters
```
var_defined(variable_name):
  - variable_name (str): name of the variable
```

### Response
Returns True if specified variable name if already defined. Otherwise returns False which means you need to initialize it before using it.

### Example
```python
if not var_defined('name'):
  name = 'tangb'
logger.info('My name is "%s"' % name)
```