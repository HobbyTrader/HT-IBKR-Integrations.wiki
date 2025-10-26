# LoggerManager  
A class used to implement a singleton pattern for logging consistency throughout the project.  
## Imports required
```
from ht_tools.utils import load_config
from ht_tools.utils.logger import LoggerManager
```  
  
## Usage  

| Step | Command| Description |  
|:-- | :------- | :------ |  
| 1 | config_json = load_config() | Load your config.json values into a python dict. This will contain a key called ```logging``` see parameters below. |  
| 2 | LoggerManager.initialize(config_json.get("logging")) | Call the logger class (singleton) and pass the comfig key and values to setup the LOG Folder and preferred log levels  |    
| 3 | logger = LoggerManager.get_logger() |  Grab the name of the global logger to use for logging messages|  
| 4 | logger.info("This is a log message") | Issue a log command to be sved to file and/or displayed on the console output |  

### Exmamples for logging at different levels  
```
logger.critical("Critical message")
logger.error("Error message")
logger.warning("Warning message")
logger.info("Info message")
logger.debug("Debug message")
```
## Log outputs (file version)
```
2025-10-25_20:47:13.442 | (MainThread) | INFO | logger.py:118 | Logger initialized. Log file: LOG\IBKRIntegration.2025-10-25_20.log  
2025-10-25_20:47:13.443 | (MainThread) | INFO | logger_demo.py:30 | Logging initialized successfully.  
2025-10-25_20:47:13.443 | (MainThread) | ERROR | logger_demo.py:36 | Caught Basic RuntimeError  
2025-10-25_20:47:13.444 | (MainThread) | ERROR | logger_demo.py:41 | Caught Full trace RuntimeError  
Traceback (most recent call last):  
  File "C:\Workspace\HobbyTrader\HT-IBKR-Integrations\ht_tools\examples\logger_demo.py", line 39, in <module>  
    raise RuntimeError('Testing full logger with exception')  
RuntimeError: Testing full logger with exception  
```

## Parameters
Use ```config.json``` to personalize where log files will saved and which logging level is required.
Make a first level key named logging is created with the following 3 settings:  
```
"logging": {
  "logpath": "LOG",
  "loglevel": "DEBUG",
  "consolelevel": "WARNING"
}
```

- **logpath** : subfolder name where all log files will saved. It should be relative to the project root folder where the ```pyproject.toml``` file is located  
- **loglevel** : logging level that will saved to the file log.
- **consolelevel** : simpler logging for console output to reduce clutter.   

| Values | Description |  
| :------- | :------ |  
| CRITICAL | Critical errors, such as a program crash or data loss.  |  
| ERROR | Errors that prevent normal program execution, but don't necessarily cause a crash.   |  
| WARNING | Potential problems or unexpected events that don't prevent normal program execution.   |  
| INFO | Informational messages that might be useful for debugging or monitoring.   |  
| DEBUG | Detailed information for debugging purposes.   |  