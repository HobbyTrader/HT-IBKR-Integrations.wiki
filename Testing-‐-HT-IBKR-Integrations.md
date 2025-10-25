### Basic core tests
ht_tools is a package that is installed using ``` pip install -e .[dev]```   
The pytest package has been chosen to test the package during development phase. It can also be used to test your basic installation ```ht_tools```  

#### Test: Version attribute exists  
To test if the ht_tools package was installed properly, check if the __version__ attribute exists on import, run:  
```pytest ht_tools\tests -v -x -s -k test_version_attribute_exists```  
   
This line will launch pytest and locate a specific simple test to check if the package can be loaded and the version attribute exists.  
You should see a response ending with a message similar to:  
``` 
ht_tools/tests/test_core/test_setup.py::TestSetup::test_version_attribute_exists PASSED  
====================== 1 passed, x deselected in 0.05s ================================
``` 

The test function is located in the ```tests/tests/test_core/test_setup.py``` and is called ```test_version_attribute_exists```

