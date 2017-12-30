# Running the tests

The tests can be found in the tests subfolder, they can be ran using the command `./jake.bat loose=true capture=Firefox`. This requires Firefox to be installed on your local machine and the code to have been built as it tests against the generated CSS.

# Creating a new test

Using tests/colors.js as an example, the test can be found at the bottom of the file. Each of the it functions are separate tests, each it function contains a description about what the test is testing and a function that contains the test code.

The tests use assertion framework [chai](http://chaijs.com/). Chai is used to asset the different elements that are being tested, the chai documentation can be found [here](http://chaijs.com/api/assert/).

# Creating a new test fixture

To create a new test fixture, a new file should be added to the tests subfolder, named similar to the component it is testing.

The structure of the test fixture should be
1. Add references to quixote and assert
1. Add a new describe function call, with a descriptive name and a function containing all the tests and setup for the fixture
1. Add a new before function call, this function will setup to testing frame linking in the generated css
1. Add a new after function call, this function will clear down the frame that has been setup during testing
1. Add a new beforeEach function call, this function will generate all the required html that the css needs to be tested against. The function should also reset the previous frame
1. Add the required unit tests