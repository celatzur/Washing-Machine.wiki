From: https://nodemcu.readthedocs.io/en/dev/modules/wifi/

# wifi.suspend()

Suspend Wifi to reduce current consumption.

### Attention

This is disabled by default. Modify `PMSLEEP_ENABLE` in `app/include/user_config.h` to enable it.

### Note

Wifi suspension occurs asynchronously, this means that the suspend request will only be processed when control of the processor is passed back to the SDK (after MySuspendFunction() has completed). The suspend callback also executes asynchronously and will only execute after wifi has been successfully been suspended.
### Syntax

`wifi.suspend({duration[, suspend_cb, resume_cb, preserve_mode]})`
### Parameters

    duration Suspend duration in microseconds(μs). If a suspend duration of 0 is specified, suspension will be indefinite (Range: 0 or 50000 - 268435454 μs (0:4:28.000454))
    suspend_cb Callback to execute when WiFi is suspended. (Optional)
    resume_cb Callback to execute when WiFi wakes from suspension. (Optional)
    preserve_mode preserve current WiFi mode through node sleep. (Optional, Default: true)
    If true, Station and StationAP modes will automatically reconnect to previously configured Access Point when NodeMCU resumes.
    If false, discard WiFi mode and leave NodeMCU in wifi.NULL_MODE. WiFi mode will be restored to original mode on restart.

### Returns

    suspend_state if no parameters are provided, current WiFi suspension state will be returned
    States:
    0 WiFi is awake.
    1 WiFi suspension is pending. (Waiting for idle task)
    2 WiFi is suspended.

### Example

`//get current wifi suspension state`
`print(wifi.suspend())`

`//Suspend WiFi for 10 seconds with suspend/resume callbacks`
 `cfg={}`
 `cfg.duration=10*1000*1000`
 `cfg.resume_cb=function() print("WiFi resume") end`
 `cfg.suspend_cb=function() print("WiFi suspended") end`

 `wifi.suspend(cfg)`

`//Suspend WiFi for 10 seconds with suspend/resume callbacks and discard WiFi mode`
 `cfg={}`
 `cfg.duration=10*1000*1000`
 `cfg.resume_cb=function() print("WiFi resume") end`
 `cfg.suspend_cb=function() print("WiFfi suspended") end`
 `cfg.preserve_mode=false`

 `wifi.suspend(cfg)`

# wifi.resume()

Wake up WiFi from suspended state or cancel pending wifi suspension.

### Attention

This is disabled by default. Modify `PMSLEEP_ENABLE` in `app/include/user_config.h` to enable it.

### Note

Wifi resume occurs asynchronously, this means that the resume request will only be processed when control of the processor is passed back to the SDK (after MyResumeFunction() has completed). The resume callback also executes asynchronously and will only execute after wifi has resumed normal operation.
### Syntax

`wifi.resume([resume_cb])`

### Parameters

    resume_cb Callback to execute when WiFi wakes from suspension. !!! note "Note:"

    Any previously provided callbacks will be replaced!

Returns
nil

### Example

`//Resume wifi from timed or indefinite sleep`

`wifi.resume()`

`//Resume wifi from timed or indefinite sleep w/ resume callback`

`wifi.resume(function() print("WiFi resume") en`d)

### See also

    wifi.suspend()
    node.sleep()
    node.dsleep()