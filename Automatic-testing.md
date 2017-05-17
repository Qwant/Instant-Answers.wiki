## Unit test with mocka

In order to automatically test modules, the IA project bundles the **Mocha** framework, a complete test suite.

### Running the tests

One command line:

```bash
$ npm test
```

It will run the mocha test suite with these options:

```bash
mocha -R mocha-sinon ./node_modules/.bin/mocha src/modules/**/test/*.js
```

### Implementing the tests

If a module contains a **test/** folder, it will automatically be tested by the mocha runner.

#### Examples

##### Testing for expected result using [assert](https://nodejs.org/api/assert.html)
```node
describe('Calculator', function() {
   it('Respond with matching records (3x2 = 6)', function(done) {
	let resultPromise = Calculator.getData(['3*2']);
	resultPromise.then((result) => {
		assert.equal(result, 6);
		done()
	}).catch((error) => {
		done(error)
	})
});
```

##### Testing for error handling 

Note: the done function without parameter corresponds to a success and with a parameter is an error

```node
it('Handling error', function(done) {
	let resultPromise = Calculator.getData(['3****2']);
	resultPromise.then((result) => {
		done('Error should be handled')
	}).catch((error) => {
		done()
	})
});
```

### How To mock data

**Proxyquire** injects dynamically your mock inside the module to test. You can inject a mock into a module by requiring the module using proxiquire and passing along the mock to use.

```node
const geoSolver = proxyquire('../geocoder/geo_solver', {'elasticsearch':elasticMock});
```

### Links related

* For a complete Mocha feature list, check mocha's website 
    * [https://mochajs.org](https://mochajs.org)
* For a complete documentation, check mocha's wiki
    * [https://github.com/mochajs/mocha/wiki](https://github.com/mochajs/mocha/wiki)
* For a complete documentation, check proxiquire's github 
    * [https://github.com/thlorenz/proxyquire](https://github.com/thlorenz/proxyquire)