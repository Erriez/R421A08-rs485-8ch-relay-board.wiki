The commandline interface is the same for Windows and Linux.


## Modbus

### Usage
```
(venv) > python modbus.py --help
usage: modbus.py [-h] [-b <BAUDRATE>] <SERIAL_PORT> {monitor,send} ...

Python script to monitor/send RS485 MODBUS commands v1.0.0.

positional arguments:
  <SERIAL_PORT>         Serial port (such as COM1 or /dev/ttyUSB0)
  {monitor,send}        MODBUS command
    monitor             Monitor and print receiving frames
    send                Send MODBUS frame

optional arguments:
  -h, --help            show this help message and exit
  -b <BAUDRATE>, --baudrate <BAUDRATE>
                        Serial baudrate (Default: 9600)
```

### Send MODBUS command

```
(venv) > python modbus.py COM3 send ":010600010100"
TX  8 Bytes:  01 06 00 01 01 00 D9 9A
RX  8 Bytes:  01 06 00 01 01 00 D9 9A
Done
```

### MODBUS Monitor command

```
python modbus.py COM3 monitor --help
usage: modbus.py <SERIAL_PORT> monitor [-h] [-a <ADDRESS>]

optional arguments:
  -h, --help            show this help message and exit
  -a <ADDRESS>, --address <ADDRESS>
                        Address of the board [0..63] (Set DIP switches)
```

```
(venv) > python modbus.py COM3 monitor
Monitor receiving frames from all addresses.
Press CTRL+C to abort.
RX 16 Bytes:  02 06 00 02 01 00 29 9A 01 06 00 02 01 00 29 9A
RX 16 Bytes:  01 06 00 01 01 00 D9 9A 01 06 00 01 01 00 D9 9A
RX 16 Bytes:  01 06 00 01 02 00 D9 6A 01 06 00 01 02 00 D9 6A
RX 16 Bytes:  01 06 00 01 03 00 D8 FA 01 06 00 01 03 00 D8 FA
...

python modbus.py COM3 monitor --address 1
Monitor receiving frames from address 1 only.
Press CTRL+C to abort.
RX 16 Bytes:  01 06 00 01 02 00 D9 6A 01 06 00 01 02 00 D9 6A
...
```

## Relay

### Usage

```
(venv) > python relay.py --help
usage: relay.py [-h]
                <SERIAL_PORT> <ADDRESS>
                {status,on,off,toggle,latch,momentary,delay} ...

Python script to control a 8 Channel RS485 MODBUS RTU relay board type
R421A08.

positional arguments:
  <SERIAL_PORT>         Serial port (such as COM1 or /dev/ttyUSB0)
  <ADDRESS>             Address of the board [0..63] (Set DIP switches)
  {status,on,off,toggle,latch,momentary,delay}
                        Relay command
    status              Read status
    on                  On
    off                 Off
    toggle              Toggle
    latch               Latch
    momentary           Momentary
    delay               Delay

optional arguments:
  -h, --help            show this help message and exit
```

### Status all relay's

```
(venv) > python relay.py COM3 1 status
Status relays:
  Relay 1: ON
  Relay 2: ON
  Relay 3: OFF
  Relay 4: OFF
  Relay 5: OFF
  Relay 6: OFF
  Relay 7: OFF
  Relay 8: OFF
Done
```

### Relay 2 on

```
(venv) > python relay.py COM3 1 on 2
Relay 2 on...
Done
```

### Relay 2 off

```
(venv) > python relay.py COM3 1 off 2
Relay 2 off...
Done
```

### Relay 2 toggle

```
(venv) > python relay.py COM3 1 toggle 2
Relay 2 toggle...
Done
```

### Relay 3 delay 5 seconds

```
python relay.py COM3 1 delay 3 -d 5
Relay 3 delay...
Done
```

### All relays on/off/toggle

Replace ```<CMD>``` with on, off or toggle.
```
python relay.py COM3 1 <CMD> *
All relays <CMD>...
Done
```

### Multiple relays on/off/toggle

Replace ```<CMD>``` with on, off or toggle.
Use multiple relay numbers separated with spaces.
```
python relay.py COM3 1 <CMD> 1 2 3
Relays 1, 2, 3 <CMD>...
Done
```