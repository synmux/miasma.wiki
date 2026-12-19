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

## How this wiki is kept

The wiki is its own git repository, checked out as the `docs/` submodule of [synmux/miasma](https://github.com/synmux/miasma). Clone the main repository with `git clone --recurse-submodules`, or run `git submodule update --init` in a checkout that you already have. To change a page, commit in `docs/` and push to the wiki, then commit in the main repository to move the submodule to the new wiki commit. The wiki's branch stays `master` because GitHub serves a wiki only from `master` and has no setting to change it. The main repository's `AGENTS.md` holds the rules for AI coding agents, and each change to it also lands, as prose, in the README or in this wiki.

A page's filename is its title, with hyphens for spaces, so `Screens-and-navigation.md` is the page "Screens and navigation". GitHub shows the title from the filename, so a page starts with its first section and no title of its own. Pages link to each other with relative links such as `[A stuck bus](The-I2C-bus#a-stuck-bus)`. Home, the sidebar in `_Sidebar.md`, and the footer in `_Footer.md` use wiki links such as `[[The I2C bus|The-I2C-bus]]` instead, because GitHub serves Home at two addresses and a relative link breaks at one of them. A link to a file in the main repository uses its full address on github.com.
