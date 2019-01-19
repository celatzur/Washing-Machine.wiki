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

# node.sleep()

Put NodeMCU in light sleep mode to reduce current consumption.

    NodeMCU can not enter light sleep mode if wifi is suspended.
    All active timers will be suspended and then resumed when NodeMCU wakes from sleep.

### Attention

This is disabled by default. Modify `PMSLEEP_ENABLE` in `app/include/user_config.h` to enable it.
### Syntax

node.sleep({wake_pin[, int_type, resume_cb, preserve_mode]})
### Parameters

    wake_pin 1-12, pin to attach wake interrupt to. Note that pin 0(GPIO 16) does not support interrupts.
        Please refer to the GPIO module for more info on the pin map.
    int_type type of interrupt that you would like to wake on. (Optional, Default: node.INT_LOW)
        valid interrupt modes:
            node.INT_UP Rising edge
            node.INT_DOWN Falling edge
            node.INT_BOTH Both edges
            node.INT_LOW Low level
            node.INT_HIGH High level
    resume_cb Callback to execute when WiFi wakes from suspension. (Optional)
    preserve_mode preserve current WiFi mode through node sleep. (Optional, Default: true)
        If true, Station and StationAP modes will automatically reconnect to previously configured Access Point when NodeMCU resumes.
        If false, discard WiFi mode and leave NodeMCU in wifi.NULL_MODE. WiFi mode will be restored to original mode on restart.

### Returns

    nil

### Example

`--Put NodeMCU in light sleep mode indefinitely with resume callback and wake interrupt`
 `cfg={}`
 `cfg.wake_pin=3`
 `cfg.resume_cb=function() print("WiFi resume") end`

 `node.sleep(cfg)`

`--Put NodeMCU in light sleep mode with interrupt, resume callback and discard WiFi mode`
 `cfg={}`
 `cfg.wake_pin=3 --GPIO0`
 `cfg.resume_cb=function() print("WiFi resume") end`
 `cfg.preserve_mode=false`

 `node.sleep(cfg)`

# node.dsleep()

Enters deep sleep mode, wakes up when timed out.

Theoretical maximum deep sleep duration can be found with node.dsleepMax(). "Max deep sleep for ESP8266" claims the realistic maximum be around 3.5h.

### Caution

This function can only be used in the condition that esp8266 PIN32(RST) and PIN8(XPD_DCDC aka GPIO16) are connected together. Using sleep(0) will set no wake up timer, connect a GPIO to pin RST, the chip will wake up by a falling-edge on pin RST.
### Syntax

node.dsleep(us, option, instant)
### Parameters

    us number (integer) or nil, sleep time in micro second. If us == 0, it will sleep forever. If us == nil, will not set sleep time.

    option number (integer) or nil. If nil, it will use last alive setting as default option.
        0, init data byte 108 is valuable
        > 0, init data byte 108 is valueless
        0, RF_CAL or not after deep-sleep wake up, depends on init data byte 108
        1, RF_CAL after deep-sleep wake up, there will be large current
        2, no RF_CAL after deep-sleep wake up, there will only be small current
        4, disable RF after deep-sleep wake up, just like modem sleep, there will be the smallest current
    instant number (integer) or nil. If present and non-zero, the chip will enter Deep-sleep immediately and will not wait for the Wi-Fi core to be shutdown.

### Returns

nil
### Example

`--do nothing`
`node.dsleep()`
`--sleep μs`
`node.dsleep(1000000)`
`--set sleep option, then sleep μs`
`node.dsleep(1000000, 4)`
`--set sleep option only`
`node.dsleep(nil,4)`
