## Testing

Testing with [Mocha](https://mochajs.org/) and [Chai](http://chaijs.com/). Both should have been installed by npm in the dev dependencies.

### Test Structure
Testable files will be accompanied by a `tests` directory in the same directory.

The `tests` directory contains unittests for the mentioned files. Test files are appended with `_test`, followed by the name of the tested file. For example, tests for `models/user.js` will be in `models/tests/user_test.js`.

Integration tests are located in the directory `tests` in the root directory. 

### Running Tests ###
An npm script for running tests has been defined in package.json. The task simply runs `mocha tests.js`. `tests.js` includes helpful wrappers for certain types of tests, as well as all the tests that need to be run. For example, logic mocking a mongo database is defined in `tests.js` as a function wrapper. It creates a '/test' collection and drops the table and closes the collection after every test. 

Additionally, with all the tests required in `tests.js`, it also serves as a nice overview of the tests to be run. 
