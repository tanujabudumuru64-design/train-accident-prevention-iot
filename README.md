# Train Accident Prevention (IoT)

An IoT Train Accident Prevention system using Arduino UNO, an IR sensor and a relay module to detect objects near the track and stop the train about 200m away.

## The problem

Objects near a railway track can cause train accidents. If an object comes near the track and the train cannot stop in time, it can lead to a serious accident.

## The solution

We built a system using an IR sensor and a relay module to automate hardware control. The IR sensor detects an object near the track, the Arduino UNO processes the signal, and the relay module automates the hardware control so that the train senses the object and stops about 200m away from it.

## Components used

- Arduino UNO
- IR sensor
- Relay module

## How it works

1. The IR sensor monitors the area near the railway track.
2. If any object comes near the track, the IR sensor detects it and sends a signal.
3. The Arduino UNO receives and processes the signal from the IR sensor.
4. The Arduino UNO triggers the relay module, which automates the hardware control.
5. The train stops about 200m away from the object, helping to prevent an accident.

## Note

This repository is a project overview/README for the Train Accident Prevention project described above.
