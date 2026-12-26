# Arduino Control Panel

A desktop panel that switches four LEDs and drives a DC motor on an Arduino over USB serial. The interface is in Turkish.

![Control panel with two of four LEDs on and the motor turning right](docs/panel.png)

## Run it

```bash
pip install -r requirements.txt
python panel.py --port COM4
```

Without `--port`, the panel opens with no board attached and prints the commands it would send. This is handy for testing.

## Serial protocol

9600 baud, one command per line:

| Command | Meaning |
|---|---|
| `l,1,0,1,0` | State of LEDs 1 to 4, where 1 is on |
| `m,1,0` | Motor left |
| `m,0,1` | Motor right |
| `m,0,0` | Motor stop |

Pressing the same direction button again stops the motor, and closing the window also sends the stop command.

The Arduino sketch is not in this repository. Any sketch that reads these lines will work with the panel.
