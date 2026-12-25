# Analog Sensor to PWM Output on Arduino UNO

A sensor on an analog pin, a PWM output, and a serial print of what the board sees. The first full loop of a mechatronic system: sense, map, act, log.

## How it works

A sensor, such as a light-dependent resistor or a potentiometer, feeds pin A0. The 10-bit reading (0 to 1023) is rescaled to 8 bits (0 to 255) and written to an LED on a PWM pin, so brightness follows the input. The raw value goes out over serial for checking.

```cpp
int sensor = A0;
int led = 9;

void setup() {
  Serial.begin(9600);
  pinMode(led, OUTPUT);
}

void loop() {
  int val = analogRead(sensor);
  analogWrite(led, map(val, 0, 1023, 0, 255));
  Serial.println(val);
  delay(100);
}
```

## Observed behaviour

| Item | Result |
|------|--------|
| LED brightness | Proportional to the sensor input |
| Serial output | Live sensor values |
| Refresh | About 100 ms |
| Transition | Smooth from low to high, no visible stepping |

## What it covers

- Analog-to-digital conversion and PWM output
- Basic sensor calibration
- Using the serial monitor to verify behaviour

## Demonstration

[Experiment video](https://drive.google.com/file/d/1m2b9uwH9p0ARl3sH76f5n2ISCHBe-spB/view?usp=sharing) · [Project folder](https://drive.google.com/drive/folders/1roCnDtecXYxeIJ5wn6GeE-0MhIWF7WEI?usp=drive_link)

## Author

Vamshikrishna Gadde, Arizona State University. [GitHub](https://github.com/GVK-Engine)
