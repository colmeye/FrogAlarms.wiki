## Add to project

Download the latest release from the [Releases](https://github.com/colmeye/FrogAlarms/releases) tab. Drag the downloaded file into your IDE window. You can also press "Import Local Package" under the Tools Menu, and select the file.

Frog alarms is also available on the [YoYo Marketplace](https://marketplace.yoyogames.com/assets/10483/frog-alarms)!

## Initialize

First, you'll need to initialize the FrogAlarms. Add the following code to the `Create` event of an object.
<br>**Note:** _The `fa` struct created here can hold many alarms_.
```js
// Create
fa = new FrogAlarms();
```
To count down all frog alarms that exist within the `fa` struct, call the `run()` function within the Step event.
```js
// Step
fa.run();
```

***

### [Next: FrogAlarm Functions](https://github.com/colmeye/FrogAlarms/wiki/Using-FrogAlarms)