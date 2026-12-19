# microscrap

**Adapters that connect the [ScrapyardIO framework](https://github.com/ScrapyardIO/framework) to real hardware.**

ScrapyardIO describes I2C, SPI, UART, digital pins and PWM without knowing what the bus physically is. An adapter from this organization supplies that: install one, name its driver in your configuration, and the same application code talks to a Raspberry Pi's own pins or to a USB board plugged into a laptop.

## The adapters

| Adapter | Driver | Protocols | Runs on | Needs |
|---|---|---|---|---|
| [scrapyard-linux](https://github.com/microscrap/scrapyard-linux) | `native` | I2C, SPI, UART, digital pins, PWM, and memory drivers for displays | A Raspberry Pi or any Linux board that exposes the standard kernel interfaces | `ext-posi`, `ext-chardev`, `ext-gpiod`, `ext-drm` |
| [scrapyard-ftdi](https://github.com/microscrap/scrapyard-ftdi) | `ftdi` | I2C, SPI, digital pins, UART | Any Linux machine or Mac with a USB port and an FTDI board such as the FT232H | `ext-ftdi` |

```shell
composer require microscrap/scrapyard-linux
```

The extensions come from [php-io-extensions](https://github.com/php-io-extensions). [Choosing an adapter](https://venusian.projectsaturnstudios.com/docs/scrapyard-io/getting-started/choosing-an-adapter) and [setting up a machine](https://venusian.projectsaturnstudios.com/docs/scrapyard-io/getting-started/setting-up-a-machine) cover the rest.

## Everything else here is deprecated

The other repositories in this organization are marked `[DEPRECATED]` and kept for history. What replaced them:

- `scrapyard-usb` became [scrapyard-ftdi](https://github.com/microscrap/scrapyard-ftdi), whose README has a section on moving over.
- The PHP wrappers around individual extensions gave way to the extensions themselves, in [php-io-extensions](https://github.com/php-io-extensions), which the adapters above now sit on directly.
- The windowing and graphics work continues in [jovian-packages](https://github.com/jovian-packages).

## Where this sits

```
php-io-extensions             ext-posi, ext-chardev, ext-gpiod, ext-drm, ext-ftdi: 1:1 kernel and library calls
  → microscrap                scrapyard-linux and scrapyard-ftdi: the drivers for real hardware
    → ScrapyardIO             the framework: protocol managers, transports, circuits
      → DeptOfScrapyardRobotics   chip drivers
```

## Part of VenusianScrapyard

VenusianScrapyard is one PHP ecosystem for building software that isn't a website: desktop applications, games, embedded devices and AI tooling. It is spread over several organizations, each holding one layer.

**Framework**

- [VenusianPHP](https://github.com/VenusianPHP): the framework, its visual output, widget, web server and game engine packages, the installer and build tooling, and the docs
- [venusian-voyager](https://github.com/venusian-voyager): the framework's components, one read-only repository each
- [venusian-surface](https://github.com/venusian-surface): the visual output components, one read-only repository each
- [venusian-mariner](https://github.com/venusian-mariner): the web server's components, one read-only repository each
- [jovian-packages](https://github.com/jovian-packages): drivers that plug windowing toolkits, rendering engines, fonts, audio and video into the framework

**Hardware**

- [ScrapyardIO](https://github.com/ScrapyardIO): the GPIO framework: I2C, SPI, UART, digital pins and PWM behind one API
- [general-purpose-io](https://github.com/general-purpose-io): the GPIO framework's components, as `gpio/*` packages
- [microscrap](https://github.com/microscrap): adapters that connect the GPIO framework to real hardware ← you are here
- [DeptOfScrapyardRobotics](https://github.com/DeptOfScrapyardRobotics): chip drivers for displays, sensors, inputs and LEDs

**AI**

- [superconductor-mcp](https://github.com/superconductor-mcp): Model Context Protocol servers and clients for Venusian applications
- [superconductor-fabricate](https://github.com/superconductor-fabricate): Superconductor's components, one read-only repository each

**Native extensions**

- [php-io-extensions](https://github.com/php-io-extensions): PHP extensions that bind C libraries and kernel interfaces 1:1, usable with or without the framework

**Applications**

- [venusian-scrapyard-presents](https://github.com/venusian-scrapyard-presents): applications built with all of the above: Stargazer, Tetriminos and MCP Inspector

Documentation for all of it is at [venusian.projectsaturnstudios.com/docs](https://venusian.projectsaturnstudios.com/docs).
