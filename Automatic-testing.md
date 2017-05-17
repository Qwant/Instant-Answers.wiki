## Unit test with mocka
In order to automatically test modules, the Ia project is packed with Mocha framework which is a complete test suite.

### How to run test ?
one command line : "npm test"
it will run the mocha test suite with this setup :
"mocha -R mocha-sinon ./node_modules/.bin/mocha src/modules/**/test/*.js"

### How to add test suite to my module ?
If a module contain a _test_ folder it will be automatically be tested by the mocha runner.

A test for checking expected result using assert (https://nodejs.org/api/assert.html)

`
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
`

A test for checking error handling 
note that mocha function done without parameter correspond to a success and with a parameter is an error
`
it('Handling error', function(done) {
	let resultPromise = Calculator.getData(['3****2']);
	resultPromise.then((result) => {
		done('Error should be handled')
	}).catch((error) => {
		done()
	})
});

`

For complete mocha feature list check mocha website 
https://mochajs.org

For complete documentation check mocha wiki : 
https://github.com/mochajs/mocha/wiki

### How To mock data
Proxyquire make dynamic injection of mock inside tested module

You can inject mock module by require them using proxiquire and pass along mock module
`
const geoSolver = proxyquire('../geocoder/geo_solver', {'elasticsearch':elasticMock});
`

For complete documentation check proxiquire github : https://github.com/thlorenz/proxyquire


### global mock
*v1.1*
I18n class is setup by the app, so it's easier to use a mock of our i18n class that manage _() & _n() methods