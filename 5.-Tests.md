## Individual Flask Unit Tests

Unit tests for our models can be found in tests.py. They are built using the typical unittest module provided by python.unittest provides us with the TestCase class that needs to be subclassed. We first implement its setup and teardown method so a temporary database is created before every unit test and destroyed after. The unit tests itself make sure that every one of our four entities can be created and have its data modified. 

Lastly, it includes tests to make sure that all our relationships are working. For example, we test to see if we can add two elements to a group, then query that group and inspect its elements. In total we provide 11 test cases that ensure the robustness of our database.

**Test Model**


preq:_ setup the model mentioned above_ 


location: 


`test.py `


Run the following command in the terminal in the root directory:


`$ ./test`
