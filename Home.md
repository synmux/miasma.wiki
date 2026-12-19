Miasma is an ambient conditions monitor for Mog, written in MicroPython for a [Pimoroni Presto](https://github.com/pimoroni/presto). It reads eight sensor boards, shows what they find on the Presto's touchscreen, and reports over MQTT. The [repository's README](https://github.com/synmux/miasma#readme) gives the overview and the quick start, and this wiki holds the detail.

## Hardware

- [[Hardware]]: the bill of materials, block diagram, power, I2C addresses, microphone and speaker
- [[The Presto|The-Presto]]: the firmware, the sensor drivers, and how to update the firmware
- [[The I2C bus|The-I2C-bus]]: the bus, a stuck bus and its guard, and the multiplexer

## Sensors

- [[Sensor modules|Sensor-modules]]: the sensor wrappers and their errors
- One page per sensor: [[SCD-41|SCD41]], [[ICP-10125|ICP10125]], [[BME690]], [[AS7343]], [[AS3935]], [[DS3231]], [[LSM6DSOX]], [[LIS3MDL]] and [[PMSA003I]]

## Software

- [[The application|The-application]]: start-up, the serial console, the sensor check, and the live readout
- [[Screens and navigation|Screens-and-navigation]]: the four pages, gestures, the engineering screen, and screenshots
- [[Conditions and history|Conditions-and-history]]: how readings become the values and charts that the pages show
- [[Verdicts]]: the five levels, their limits, and their sources
- [[Storage]]: the flash hang, the microSD card, the card log, and the boot count
- [[Network]]: Wi-Fi, network time, HTTPS, the config file, MQTT, telemetry, and commands
- [[Over-the-air updates|Over-the-air-updates]]: the design for updating a Presto that nobody can reach

## For developers

- [[Development]]: package managers, the device workflow, checks, and editor setup
- [[Project layout|Project-layout]]: every folder and module in the repository
- [[Troubleshooting]]: symptoms and fixes
- [[Editing the wiki|Editing-the-wiki]]: changing these pages, and what GitHub's wiki supports
- [[Deferred work|Deferred-work]]: tech debt, open decisions, untested items and planned work, each with its source and status

## How this wiki is kept

The wiki is the `docs/` submodule of [synmux/miasma](https://github.com/synmux/miasma), served from its `master` branch. [[Editing the wiki|Editing-the-wiki]] covers how to change a page, the file names, the link and image syntax, and what GitHub's wiki can and cannot do. The main repository's `AGENTS.md` holds the rules for AI coding agents, and each change to it also lands, as prose, in the README or in this wiki.
