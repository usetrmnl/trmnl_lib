# trmnl_lib

A small C++ library that connects your own hardware or software to [TRMNL](https://trmnl.com). It asks the server what to show, downloads the image and hands you the bytes. You decide how to draw them.

It runs on ESP32 boards (Arduino) and on Linux and macOS.

<p align="center">
  <img src="docs/which-repo.svg" width="800" alt="Diagram, drawn as a TRMNL screen, of which TRMNL repo to use. The table below says the same thing.">
</p>

## Which repo do I want?

| If you have | Use | What you get |
| --- | --- | --- |
| A TRMNL, or an ESP32 board our firmware runs on | [trmnl-firmware](https://github.com/usetrmnl/trmnl-firmware) | Complete device firmware with WiFi setup, updates, buttons and battery handling. Flash it from your browser at [trmnl.com/flash](https://trmnl.com/flash). |
| A Raspberry Pi with an e-paper HAT or a monitor | [trmnl-display](https://github.com/usetrmnl/trmnl-display) | A ready-made Linux app with an install script. It's built on this library. |
| Your own board, screen or software | **trmnl_lib** (this repo) | Only the part that talks to TRMNL. You write the rest. |

The firmware has its own server code and doesn't use trmnl_lib. All three speak the same device API, so they work with trmnl.com or with a [self-hosted server](https://docs.trmnl.com/go/diy/byos).

## What it does

- **Fetches the current screen.** `getAPI()` calls `/api/display` with your device's API key and gets back the image URL and how long to wait before the next refresh.
- **Downloads the image.** `getImage()` gives you the image file (PNG, BMP or JPEG, whatever the server sends) as a byte buffer.
- **Reports sensor readings** (ESP32). Call `setSensorBus()` and it looks for a supported I²C sensor, then adds its readings to every request. They show up in your private plugins as the `sensor_readings` merge variable.
- **Handles the ESP32 chores.** Joining WiFi, syncing the clock and deep sleeping until the next refresh, with an optional wake button.

It leaves decoding and drawing the image to you, along with WiFi setup screens and firmware updates. The examples draw with [PNGdec](https://github.com/bitbank2/PNGdec), [bb_epaper](https://github.com/bitbank2/bb_epaper) and [bb_spi_lcd](https://github.com/bitbank2/bb_spi_lcd).

## Use cases

- **Put TRMNL on a screen the firmware doesn't support.** Fetch the image with trmnl_lib and draw it with the display library you already use. [`crowpanel_s3_lcd`](examples/crowpanel_s3_lcd) does this on a 5" color LCD.
- **Build a sensor node.** A tiny ESP32 with a temperature, humidity or CO₂ sensor reports readings every 15 minutes, and your plugins show them on your TRMNL. See [`t_dongle_sensor`](examples/t_dongle_sensor).
- **Add a TRMNL mode to a project you already have.** A clock, a weather station or a home controller can show your TRMNL playlist with a dozen extra lines.
- **Write desktop and server tools.** Fetch your current screen from a Mac or a Linux box to archive it, show it in a kiosk or test a self-hosted server. See [`get_image`](linux/examples/get_image).

## Before you start

You need a device API key.

- **On TRMNL's server**, hardware we don't make needs a [BYOD license](https://shop.trmnl.com/products/byod), or a [14-day free trial](https://trmnl.com/byod-trial). Set up the device with the [BYOD guide](https://docs.trmnl.com/go/diy/byod), then copy its Device API Key from [Developer Perks](https://trmnl.com/devices/current/developer/edit).
- **On your own server**, use the key from its settings and pass your server's URL to `getAPI()`.

## Quick start: ESP32 (Arduino)

1. Clone this repo into your Arduino `libraries` folder, or add a ZIP of it with **Sketch → Include Library → Add .ZIP Library**.
2. Install [ArduinoJson](https://arduinojson.org) (v7), [bb_scd41](https://github.com/bitbank2/bb_scd41) and [bb_temperature](https://github.com/bitbank2/bb_temperature).
3. Open an example from **File → Examples → trmnl_lib**, or start from this:

```cpp
#include <trmnl_lib.h>

TRMNL trmnl;

void drawImage(uint8_t *image, int size) {
  // decode the PNG and draw it with your display library
}

void setup() {
  trmnl.setDisplaySize(800, 480);
  if (trmnl.connectWiFi("your_ssid", "your_password") &&
      trmnl.getAPI("your_device_api_key") == TRMNL_SUCCESS) {
    uint8_t *image;
    int size;
    if (trmnl.getImage(&image, &size) == TRMNL_SUCCESS) {
      drawImage(image, size);
      trmnl.freeImage();
    }
  }
  trmnl.disconnectWiFi();
  trmnl.sleep(); // deep sleep until the server says to refresh
}

void loop() {}
```

## Quick start: Linux and macOS

On Debian, Ubuntu or Raspberry Pi OS:

```bash
git clone https://github.com/usetrmnl/trmnl_lib
cd trmnl_lib/linux
./linux_setup.sh
```

This installs libcurl and the sensor libraries, builds `libtrmnl.a`, and copies it and `trmnl_lib.h` into `/usr/local`, so it asks for your password.

On macOS, with the Xcode command line tools installed:

```bash
git clone https://github.com/usetrmnl/trmnl_lib
cd trmnl_lib/linux
make
```

Then, on a Mac, fetch your current screen. It saves the image to the folder you name and opens it:

```bash
cd examples/get_image
make
./trmnl_demo your_device_api_key ~/Downloads
```

To use the library in your own program, compile with `-D__LINUX__` (on macOS too) and link with `-ltrmnl -lcurl`. On Linux, also link the sensor libraries: `-ltrmnl -lbb_scd41 -lbb_temperature -lcurl`.

## API

| Call | What it does |
| --- | --- |
| `setDisplaySize(w, h)` | Tells the server your screen size. Defaults to 800×480. |
| `connectWiFi(ssid, password)` | Joins WiFi (ESP32). On Linux and macOS it assumes you're online and returns `true`. |
| `getAPI(apiKey, url, voltage)` | Asks the server what to show. `url` defaults to `https://trmnl.app/api/display`; pass your own server's for BYOS. `voltage` is the battery voltage to report (ESP32). Returns `TRMNL_SUCCESS` or `TRMNL_ERROR`. |
| `getImage(&buffer, &size)` | Downloads the image from the last `getAPI()` call. Release it with `freeImage()`. |
| `getSleepTime()` | Seconds until the next refresh, as set by the server. |
| `getAPIStatus()` | The `status` from the server's last answer, for troubleshooting. |
| `getHTTPCode()` | The HTTP code of the last request (ESP32). |
| `setSensorBus(sda, scl)` | Looks for a supported sensor on those I²C pins (ESP32). Readings go out with each `getAPI()` call. |
| `getTemperature()`, `getHumidity()`, `getPressure()`, `getCo2()` | The latest readings. |
| `setTimeSync(on)` | Syncs the clock over NTP before each request. `setSensorBus()` turns it on, because readings carry a timestamp. |
| `setWakeButton(gpio)` | A button that wakes the board early from `sleep()`. |
| `disconnectWiFi()` | Turns WiFi off before sleeping. |
| `sleep()` | Deep sleeps the ESP32 until the next refresh. |

Supported sensors are the Sensirion SCD41 (CO₂, temperature and humidity) and everything [bb_temperature](https://github.com/bitbank2/bb_temperature) reads: AHT20, BMP180, BME280, BMP388, BME68x, SHT3x, SHTC3, HDC1080, HTS221 and MCP9808.

## Examples

| Example | Hardware | What it shows |
| --- | --- | --- |
| [`hello_trmnl`](examples/hello_trmnl) | ESP32 with an e-paper panel | The whole loop: fetch, decode, draw with bb_epaper, deep sleep. Set up for an Xteink X3; change the panel and pins for your board. |
| [`crowpanel_s3_lcd`](examples/crowpanel_s3_lcd) | Elecrow CrowPanel 5" 800×480 LCD (ESP32-S3) | Drawing a TRMNL screen on a color LCD. |
| [`t_dongle_sensor`](examples/t_dongle_sensor) | LilyGo T-Dongle C5 and an I²C sensor | A sensor node that reports every 15 minutes and shows its readings on the dongle's screen. |
| [`get_image`](linux/examples/get_image) | Mac | Fetching your current screen from the command line. |

## Related

- [trmnl-firmware](https://github.com/usetrmnl/trmnl-firmware): firmware for TRMNL devices and supported ESP32 boards
- [trmnl-display](https://github.com/usetrmnl/trmnl-display): the Raspberry Pi app built on this library
- [BYOS servers](https://docs.trmnl.com/go/diy/byos): self-hosted alternatives to trmnl.com, such as Terminus and LaraPaper
- [TRMNL docs](https://docs.trmnl.com): plugins, the device API and DIY guides

## License

Apache 2.0. See [LICENSE](LICENSE). Written by [Larry Bank](https://github.com/bitbank2).
