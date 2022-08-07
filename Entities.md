Below is a list of all entities that the component creates:

| Entity ID               | Name          | Enabled | Description                                                                             |
|-------------------------|---------------|:-------:|-----------------------------------------------------------------------------------------|
| binary_sensor.connected | Connected     |    +    | Status of device connection to the keyboard                                             |
| number.delay_press      | Delay press   |    +    | Delay between printing characters                                                       |
| number.delay_release    | Delay release |    +    | The delay after which the keys are released (Important when pressing a key combination) |
| number.battery_level    | Battery level |    +    | Battery level                                                                           |
| button.*                | -             |   +/-   | [Keyboard keys](Keys)                                                                   |