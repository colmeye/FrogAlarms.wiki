## .create(function, time, index `optional`)

| Argument | Type | Description |
| --- | --- | --- |
| function | Function | A function that will run when the alarm is finished. |
| time | Integer | How long the alarm should run in frames |
| index | any | Optional. Adding an index to an alarm allows it to be referenced after it has started. Alarms with the same index will not be restarted or recreated. |

A FrogAlarm can be created using the `create()` function. FrogAlarms start running when created.

```js
// Create
fa.create(
    function() {
        show_debug_message("Ribbit");
    },
    60
);

// Outputs `Ribbit` after 60 frames.
```

Adding an index prevents starting duplicate alarms

```js
// Step
fa.create(
    function() {
        show_debug_message("Ribbit");
    },
    room_speed,
    "my_frog_alarm"
);

// Outputs `Ribbit` ONCE every second.
```

## .pause(index)
## .remove(index) `FrogAlarms are auto-removed once they finish`
## .restart(index)
## .resume(index)
## .get_time(index)
## .set_time(index, time)
## .get_duration(index)
## .set_duration(index, duration)
## .is_running(index)

These functions can be used to alter an alarm that was started with an index


