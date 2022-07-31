Below is a list of all entities that the integration creates:

| Entity ID               | Name          | Enabled | Description                                                                             |
|-------------------------|---------------|:-------:|-----------------------------------------------------------------------------------------|
| binary_sensor.connected | Connected     |    +    | Status of device connection to the keyboard                                             |
| number.delay_press      | Delay press   |    +    | Delay between printing characters                                                       |
| number.delay_release    | Delay release |    +    | The delay after which the keys are released (Important when pressing a key combination) |
| button.*                | -             |   +/-   | Keyboard keys                                                                           |