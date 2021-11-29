## Setup
First, you'll need to initialize the FrogAlarms. Add the following code to the `Create` event of an object.
<br>**Note:** _The `fa` struct created here can hold many alarms_.
```js
// Create
fa = new FrogAlarms();
```
To count down all frog alarms that are running within the `fa` struct, call the `run()` function within the Step event.
```js
// Step
fa.run();
```
