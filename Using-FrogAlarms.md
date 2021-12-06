## .create(function, time, index)

A FrogAlarm can be created using the `create()` function. FrogAlarms start running when created.

| Argument | Type | Description |
| --- | --- | --- |
| function | Function | A function that will run when the alarm is finished. |
| time | Number | How long the alarm should run in frames |
| index | String/Number | Optional. Adding an index to an alarm allows it to be referenced after it has started. Alarms with the same index will not be restarted or recreated. |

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

## .list(function)

Returns an array of FrogAlarm indices.

| Argument | Type | Description |
| --- | --- | --- |
| function | Function | Optional. A function that can be used to filter each FrogAlarm index before returning them. Each existing FrogAlarm index is passed as an argument to this function. If it returns true, it will be added to the output. |

```js
show_debug_message( fa.list() );
// Outputs an array of all existing FrogAlarm indicies.
```

```js
long_alarms = fa.list(
    function(alarm_idx) {
        return (fa.get_duration(alarm_idx) > room_speed * 30) ? true : false;
    }
);
show_debug_message(long_alarms);
// Outputs an array of all existing FrogAlarms with a duration longer than 30 seconds.
```

## .pause(index)

Pauses the alarm(s).

| Argument | Type | Description |
| --- | --- | --- |
| index | String/Number or Array of String/Numbers |  |

```js
fa.pause("my_frog_alarm");
fa.pause(["my_frog_alarm_2", 23]);
// Pauses FrogAlarms: my_frog_alarm, my_frog_alarm_2, and 23.
```

## .remove(index)

Removes the alarm(s) from the struct. **Note:** *FrogAlarms are auto-removed once they finish*

| Argument | Type | Description |
| --- | --- | --- |
| index | String/Number or Array of String/Numbers |  |

```js
fa.remove("my_frog_alarm");
fa.remove(["my_frog_alarm_2", 23]);
// Removes FrogAlarms: my_frog_alarm, my_frog_alarm_2, and 23.
```

## .restart(index)

Set's a FrogAlarm's time to its duration

| Argument | Type | Description |
| --- | --- | --- |
| index | String/Number or Array of String/Numbers |  |

```js
fa.restart("my_frog_alarm");
fa.restart(["my_frog_alarm_2", 23]);
// Restarts FrogAlarms: my_frog_alarm, my_frog_alarm_2, and 23.
```

## .resume(index)

Resumes a paused FrogAlarm.

| Argument | Type | Description |
| --- | --- | --- |
| index | String/Number or Array of String/Numbers |  |

```js
fa.resume("my_frog_alarm");
fa.resume(["my_frog_alarm_2", 23]);
// Resumes FrogAlarms: my_frog_alarm, my_frog_alarm_2, and 23.
```

## .get_time(index)

Returns the current amount of time remaining in frames.

| Argument | Type | Description |
| --- | --- | --- |
| index | String/Number |  |

## .set_time(index, time)

Sets the time remaining of a FrogAlarm. If this time is greater than the alarm's duration, the duration will also be changed.

| Argument | Type | Description |
| --- | --- | --- |
| index | String/Number |  |

## .get_duration(index)

Returns the duration of the FrogAlarm in frames.

| Argument | Type | Description |
| --- | --- | --- |
| index | String/Number |  |

## .set_duration(index, duration)

Sets the duration of a FrogAlarm. This function will NOT adjust the FrogAlarm's time.

| Argument | Type | Description |
| --- | --- | --- |
| index | String/Number |  |

## .is_running(index)

Returns true if an alarm is running, or false if it is paused.

| Argument | Type | Description |
| --- | --- | --- |
| index | String/Number |  |
