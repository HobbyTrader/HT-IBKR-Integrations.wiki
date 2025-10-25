### Basic core tests
ht_tools is a package that is installed using ``` pip install -e .[dev]```   
The pytest package has been chosen to test the package during development phase. It can also be used to test your basic installation ```ht_tools```  

#### Version attribute exists  
run:  
```pytest ht_tools\tests -v -x -s -k test_version_attribute_exists```  
   
This line will launch pytest and locate a specific simple test to check if the package can be loaded and the version attribute exists.  
The test is located in the ```tests/tests/test_core/test_setup.py```  
