The suite included in this application is meant to illustrate how you go from your first iteration of writing a test, to the second, and then to the final factoring for reusability and maintainability.

In the description below, I've also highlighted aspects of the `ControlFlow` method of writing "synchronous looking" promise code, a feature unique to `selenium-webdriver` afaik. Take the time to understand `ControlFlow` and profit!

## Generic spec
https://github.com/paypal/nemo-example-app/blob/master/test/functional/spec/generic-spec.js

Uses generic `nemo.view` methods and has locators defined inline. Notice use of "synchronous" syntax until we get [here](https://github.com/paypal/nemo-example-app/blob/master/test/functional/spec/generic-spec.js#L23). We use the resolved promise on this line to select and click the appropriate option. Then in order to tell mocha the commands are done, we again use the promise resolution [here](https://github.com/paypal/nemo-example-app/blob/master/test/functional/spec/generic-spec.js#L35-L39), making sure to define both success and failure handlers to capture any rejected promises.

## View spec
https://github.com/paypal/nemo-example-app/blob/master/test/functional/spec/view-spec.js

Uses the locator files to create dynamic functions. Now we've got the locators in a shared location. Note we are able to use synchronous syntax for every command [except the last one](https://github.com/paypal/nemo-example-app/blob/master/test/functional/spec/view-spec.js#L51-L55), where we want to resolve the promise chain and call either `done()` or `done(err)`

Still, this factoring of the code is unsatisfying because someone could later come along and say "I need this login functionality" and copy/paste the webdriver commands from this spec to another. Now we've got a maintenance problem.

## Flow spec
https://github.com/paypal/nemo-example-app/blob/master/test/functional/spec/flow-spec.js

Finally, the actual webdriver commands are abstracted to shareable classes. It would be much less troublesome if someone copy/pasted from this file to another, since any changes to the application structure will only require changes in one place (the flow classes) as opposed to the multiple places that may be using them.

We use `return` statements in the flow classes to ensure that the `ControlFlow` class can properly queue up the commands and we don't lose any errors. [Here](https://github.com/paypal/nemo-example-app/blob/master/test/functional/flow/navigate.js#L13) and [here](https://github.com/paypal/nemo-example-app/blob/master/test/functional/flow/navigate.js#L17) for example.

Also we have written a `util` class to hold some conveniences like the [doneSuccess/doneError wrappers](https://github.com/paypal/nemo-example-app/blob/master/test/functional/spec/flow-spec.js#L31) which clean up the code a bit.