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