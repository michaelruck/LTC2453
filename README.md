# LTC2453 Arduino Library

Arduino driver for the **LTC2453** from Analog Devices – an ultra-tiny,
differential, 16-bit delta-sigma ADC with I²C interface
([datasheet](https://www.analog.com/en/products/ltc2453.html)).

## Features

- Reads the 16-bit conversion result via I²C (`Wire`)
- Returns either the signed raw value or the differential input voltage
- Zero-point correction (offset binary → signed, `-32768 … +32767`)
- Configurable reference voltage (default 3.3 V)
- Built-in rate limiting: a new value is fetched at most every 20 ms;
  calls in between return the last result

## Installation

Copy the folder into your Arduino `libraries` directory
(or *Sketch → Include Library → Add .ZIP Library*), then restart the IDE.

## Usage

```cpp
#include <Wire.h>
#include <LTC2453.h>

LTC2453 adc;

void setup() {
  Serial.begin(115200);
  Wire.begin();          // the library does not call Wire.begin() itself
  adc.Vref = 3.3;        // set to your actual reference voltage
}

void loop() {
  float u = adc.readVoltage();   // differential voltage in V
  int16_t raw = adc.reading;     // raw signed value of the same conversion
  Serial.print(u, 5); Serial.print(" V  raw: "); Serial.println(raw);
  delay(100);
}
```

## API

| Member | Description |
|---|---|
| `int16_t read()` | Fetches a new conversion and returns the signed raw value |
| `float readVoltage()` | Fetches a new conversion and returns the voltage in V |
| `float Vref` | Reference voltage used for the conversion (default `3.3`) |
| `int reading` | Last raw value |
| `float voltage` | Last voltage |

## Examples

- `LTC2453_Demo` – prints readings to the serial monitor
- `LTC2453_LCD_Demo` – shows readings on an LCD

## Limitations

- Fixed I²C address `0x14` (the LTC2453 has a single, fixed address),
  so only one device per I²C bus
- Single instance only

## License

MIT – see `LICENSE`.
