## Run unit tests with coverage on Windows

### Configure hardware
Edit ```tests\run_coverage.bat```
```
rem Serial port relay board for normal control
set RELAY_SERIAL_PORT=COM3

rem Second serial port for MODBUS monitor
set RELAY_SERIAL_PORT_MONITOR=COM4

rem Configure relay board DIP switches
set RELAY_ADDRESS=1
```


### Run coverage
```
> tests\run_coverage.bat
```

A webbrowser is automatically opened at the end of the test.