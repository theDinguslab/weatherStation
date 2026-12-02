# weatherStation

A small ESP32 weather station that displays Open-Meteo forecast data on an Arduino-compatible 2.8-inch screen.

## Features

- Retrieves current weather and forecast data
- Displays weather conditions on the ESP32 2.8-inch screen
- Configurable location, units, and Wi-Fi credentials
- C++/Arduino implementation

## Hardware

- ESP32 development board
- 2.8-inch TFT display
- USB cable
- Wi-Fi network
- 5 V power supply for permanent operation

## Setup

1. Install [Arduino IDE](https://www.arduino.cc/en/software) or PlatformIO.
2. Install the ESP32 board package.
3. Install the display, Wi-Fi, JSON, and HTTP libraries used by the project.
4. Copy `config.example.h` to `config.h` and enter:
   - Wi-Fi SSID and password
   - Latitude and longitude
   - Preferred temperature and wind units
5. Connect the ESP32 to the display using the pin mapping in `config.h`.
6. Upload the sketch to the ESP32.
7. Open the serial monitor to check the connection and API response.

## Dependencies

This project uses:

- [Open-Meteo](https://open-meteo.com/) for weather data
- Arduino ESP32 framework
- The display library for the 2.8-inch TFT panel
- ArduinoJson

## Building

```sh
pio run
pio run --target upload
```

> Update these commands and library names to match the actual PlatformIO or Arduino configuration.

## API Usage

Weather data is requested from Open-Meteo using the configured coordinates. No API key is required.

## Contributing

Issues and pull requests are welcome. Please describe the hardware and software versions used when reporting a problem.

## License

This project is licensed under the [MIT License](LICENSE).
