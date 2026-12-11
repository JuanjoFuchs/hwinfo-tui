# Install and set up hwinfo-tui

You are a coding agent, and the person you work for pasted a line asking you to read this page and
follow it. By the end, `hwinfo-tui` should chart their computer's sensors in a terminal.

hwinfo-tui charts the sensor log that HWiNFO64 writes. HWiNFO64 runs on Windows only. It is open
source: https://github.com/JuanjoFuchs/hwinfo-tui

## 1. Install it

| They have | Run |
|---|---|
| Windows with WinGet | `winget install hwinfo-tui` |
| Python 3.10 or newer | `pip install hwinfo-tui` |

Check it with `hwinfo-tui --version`.

## 2. Start the sensor log

**Ask** them to do this, because it happens in HWiNFO64's window:

1. Install HWiNFO64 from https://www.hwinfo.com/ if it is missing, and open Sensors.
2. Start logging and save to a CSV file. An interval of 1 to 2 seconds works well.
3. Tell you where the file is.

## 3. Find the sensors

```bash
hwinfo-tui list-sensors <path to the log>
```

Add `--unit "°C"` to see only temperatures, or `--unit W` for power.

## 4. Show them a chart

Give them this to run in their own terminal, with sensors from the list:

```bash
hwinfo-tui monitor <path to the log> "CPU Package" "GPU Temperature"
```

Part of a sensor's name is enough. One chart holds sensors of up to two units.
