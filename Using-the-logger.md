Applicable Releases: `release-0.2.0`, `release-0.3.0`, `release-0.3.1`

# Aim of the function

Simplify logging by using the utility logging class

# Preparing to run the example

What my help is to set the environment variable `DEBUG` to 1: `$ export DEBUG=1`. This will automatically enable debug logging as well.

# Example code

## The basics

By default the logger will emit log message to `STDOUT`, so for most [Docker](https://www.docker.com/) based solutions this will work out of the box.

```
0001 >>> from odc_pycommons import OculusDLogger
0002 >>> LOG = OculusDLogger()
0003 >>> LOG.info('Hello World')
0004 2019-04-24 05:28:20,452 - INFO - Hello World
```

#### Step-by-step 

| Line #        | Discussion                                  |
|:-------------:|---------------------------------------------|
| 0001          | Import the logging class                    |
| 0002          | Initialize the logger                       |
| 0003          | Log a simple message (defaults to `STDOUT`) |
| 0004          | The log message will be send to `STDOUT`    |


## Using another logging handler 

Perhaps the application needs to log to a file or to `syslog` in which case such handler must be defined before the logger class is initialized.

The following example adds file logging and the example was tested on a Windows machine - just to also demonstrate portability:

```
0001 >>> from odc_pycommons import OculusDLogger, logger, HOME, get_logging_level, formatter
0002 >>> from pathlib import Path
0003 >>> import logging
0004 >>> import os
0005 >>> log_path = Path(HOME)
0006 >>> if log_path.is_dir() is False:
0007 ...     log_path.mkdir()
0008 ...
0009 >>> fh = logging.FileHandler('{}{}test.log'.format(str(log_path), os.sep))
0010 >>> fh.setLevel(get_logging_level())
0011 >>> fh.setFormatter(formatter)
0012 >>> logger.addHandler(fh)
0013 >>> LOG = OculusDLogger(logger_impl=logger)
0014 >>> LOG.info('test message')
0015 2019-04-24 06:00:10,239 - INFO - test message
```

To check the log file, open a terminal (or command prompt in Windows). Navigate to the defined log location (the user's `HOME` directory/folder):

```
0016 > cd .oculusd
0017 > mode test.log
0018 2019-04-24 06:00:10,239 - INFO - test message
```

#### Step-by-step 

| Line #        | Discussion |
|:-------------:|------------|
| 0001          | The imports required for this example |
| 0002          | Import of `pathlib.Path` for using an OS independent functions (platform portability) |
| 0003          | Import `logging`, which is required for setting another handler |
| 0004          | Import `os` for getting the OS independent path seperator |
| 0005          | Set the log path to the user `HOME` directory/folder, with `.oculusd` directory apended |
| 0006 to 0008  | If the directory `$HOME\.oculusd` does not exist, create it |
| 0009          | Initialize our file handler |
| 0010          | Set the log level |
| 0011          | Set the format definition, using the same definition in the default logger |
| 0012          | Add this handler (**note**: we have not removed the `STDOUT` handler) |
| 0013          | Initialize our logger with the now modified base logger |
| 0014          | Log a test message |
| 0015          | The message is still echoed to `STDOUT` as well |
| 0016          | Opening a command propmpt window (Windows), we assume the current folder is `$HOME`. Change into the `.oculusd` folder |
| 0017          | Inspect the log file |
| 0018          | The logged line is displayed |

#  Further reading:

* The Python [basic logging tutorial](https://docs.python.org/3/howto/logging.html#logging-basic-tutorial)
