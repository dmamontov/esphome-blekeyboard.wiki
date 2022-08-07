### Requirements
* **Board**: esp32, esp32s2, esp32s3, esp32c3 and esp32h2;
* **Framework**: arduino.

### Adding a component

```yaml
external_components:
  - source: github://dmamontov/esphome-blekeyboard
```

### Configuration

```yaml
ble_keyboard:
  id: mamontech_keyboard
  name: "MamonTechKeyboard"
  manufacturer_id: "MamonTech"
  battery_level: 50
  reconnect: true
  buttons: true
  use_default_libs: true
```

* **id** (Optional, string): Component ID. Needed for action;
* **name** (Optional, string): Keyboard name (default: Esp32BleKeyboard);
* **manufacturer_id** (Optional, string): Keyboard manufacturer (default: Esp32BleKeyboard);
* **battery_level** (Optional, int): Keyboard battery level (default: 100);
* **reconnect** (Optional, bool): Automatic reconnect service after disconnecting the device. (default: true);
* **buttons** (Optional, bool): Whether to add separate buttons for [keys](Keys) (default: true);
* **use_default_libs** (Optional, bool): Whether to use the arduino standard library. In recent versions of frameworks, they come by default. Actual for _esp32s2_, _esp32s3_, _esp32c3_ and _esp32h2_. (default: true).

### Actions

#### ble_keyboard.print

Print arbitrary text.

```yaml
ble_keyboard.print:
  id: my_ble_keyboard 
  text: "hello"
```

* **id** (Required, string): Component ID;
* **text** (Required, string): The text to be printed. Supports lambda.

#### ble_keyboard.press

Press a key.

```yaml
ble_keyboard.press:
  id: my_ble_keyboard 
  code: 0x80
```

For media keys:
```yaml
ble_keyboard.press:
  id: my_ble_keyboard 
  code:
    - 0
    - 1
```

* **id** (Required, string): Component ID;
* **code** (Required, int|list[int]): [Key code](Keys). Supports lambda for int only.

#### ble_keyboard.release

Release keys.

```yaml
ble_keyboard.release: my_ble_keyboard
```

* **id** (Required, string): Component ID;

#### ble_keyboard.combination

Press a key combination.

```yaml
ble_keyboard.combination:
  id: my_ble_keyboard
  delay: 8
  keys:
    - 0x80 # Left CTRL
    - "a"
```

* **id** (Required, string): Component ID;
* **delay** (Required, int): Delay between clicks;
* **keys** (Required, list[int, string]): [Key list](Keys). Doesn't support lambda.

#### ble_keyboard.start

Start advertising.

```yaml
ble_keyboard.start: my_ble_keyboard
```

#### ble_keyboard.stop

Stop advertising and disable customers.

```yaml
ble_keyboard.stop: my_ble_keyboard
```