Download the 64-bit Linux binary from the [release page](https://github.com/Erriez/R421A08-rs485-8ch-relay-board/releases):

## AppImage
This is a single executable which runs on most Linux machines.
Right mouse click | Properties | Execute
or from the commandline: 
```chmod +x <file>.AppImage```
Double click on the AppImage to start the Relay GUI.

## deb
Debian installer (Requires sudo)
Start the application via ```R4201A08 Relay Control``` shortcut in the launcher.

## tar.bz2
Contains binary executables which can be extracted anywhere on the disk.

* ```./modbus```: MODBUS commandline interface.
* ```./modbus_gui```: Start MODBUS GUI.
* ```./relay```: Relay commandline interface.
* ```./relay_gui```: Start Relay GUI.

## Relay GUI

```./relay_gui```

![Screenshot R421A08 Relay Control GUI](https://raw.githubusercontent.com/Erriez/R421A08-rs485-8ch-relay-board/master/images/screenshot_R421A08_relay_control_gui.png)

Click in the toolbar ```Connection | Monitor (Ctrl+M)``` to start the MODBUS monitor on another serial port.

![Screenshot R421A08 Relay Control GUI](https://raw.githubusercontent.com/Erriez/R421A08-rs485-8ch-relay-board/master/images/screenshot_modbus_gui.png)