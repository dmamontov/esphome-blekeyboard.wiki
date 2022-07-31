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
```

* **id** (Optional, string): Component ID. Needed for action;
* **name** (Optional, string): Keyboard name (default: Esp32BleKeyboard);
* **manufacturer_id** (Optional, string): Keyboard manufacturer (default: Esp32BleKeyboard);
* **battery_level** (Optional, int): Keyboard battery level (default: 100).

### Actions

#### ble_keyboard.print

Print arbitrary text.

```yaml
ble_keyboard.print:
  id: my_ble_keyboard 
  text: "hello"
```

* **id** (Required, string): Component ID;
* **text** (Required, string): The text to be printed.

#### ble_keyboard.press

Press a key.

```yaml
ble_keyboard.press:
  id: my_ble_keyboard 
  code: 0x80
```

* **id** (Required, string): Component ID;
* **code** (Required, int): [Key code](wiki/Keys).

#### ble_keyboard.release

Release keys.

```yaml
ble_keyboard.release: my_ble_keyboard
```

* **id** (Required, string): Component ID;