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

* ```modbus```: MODBUS commandline interface.
* ```modbus_gui```: MODBUS GUI.
* ```relay```: Relay commandline interface.
* ```relay_gui```: Relay GUI.