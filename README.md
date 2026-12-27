# ADS1115-I2C-ADC-PGA

[Legacy / Archived]

## Overview

ADS1115 16-bit ADC readout over I2C using the Adafruit ADS1015 library and Wire.

## Source-Derived Parameters

Pin assignments and constants are defined in the sketch source
(e.g. analog input on A0 where specified). Supply voltage, reference
components, and physical wiring are
`[Not specified in source; verify against physical hardware]`.

## System Flow

```mermaid
flowchart LR
  N0["Sensor"] --> N1["MCU"] --> N2["Serial"]
```

## Dependencies

I2C (Wire.h), Adafruit_ADS1015.h

## License

MIT License. Copyright (c) 2026 Yi-Xuan (Starke) Wang.
