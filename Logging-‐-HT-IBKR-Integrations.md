# LoggerManager  
A class used to implement a singleton pattern for logging consistency throughout the project.  
  
## Usage  

## Defaults

## Parameters
Use ```config.json``` to personalize where log files will saved and which logging level is required.
Make a first level key named logging is created with the following 3 settings:  
```
"logging": {
  "logpath": "LOG",
  "loglevel": "DEBUG",
  "consolelevel": "DEBUG"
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