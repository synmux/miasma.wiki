Miasma's open work sits in one list, grouped by kind under the headings that follow. Each item says where it came from and where it stands. The other pages keep the detail, so follow the links before you act on an item.

The list was collected on 2026-12-19 from every page of this wiki, the repository's README.md, AGENTS.md and `frontend/README.md`, and syn's research notes in Basic Memory, then checked against the code and git history at commit `90569ea`. The research notes are private, so [Research notes](#research-notes) lists each one by its title, and the items cite them as R1, R2, and so on. syn's roadmap, `_human/TODO.md`, is theirs alone, and nothing here repeats it.

Each item carries one status:

- **undecided**: a choice that is syn's, which nobody may make for them.
- **open**: work, a measurement or a fix that nobody has done yet. "Open (accepted)" marks a limitation that the design accepts as it stands.
- **unclear**: the sources disagree, or nothing records the outcome.
- **done**: an item that an older source still lists as open, which the code or history shows is finished. Closed items appear only under "Closed since the notes".

## Decisions that wait on syn

### Hardware

- **Where a new board goes.** All eight PCA9548 channels are taken, and no Qw/ST connector is free. A GPIO expander or a sound board therefore needs a shared channel, the PCA9548's breadboard pins, or the passive hub back ahead of the multiplexer. If the hub returns, `Route.__str__`, its test and the routes that `sensor_checks()` and `live_readout_rows()` build all need changes, and the old docs come back by hand, not by a revert. Status: **undecided**; sources: [I2C addresses](Hardware#i2c-addresses), R3, R4.
- **Sleep for the PMSA003I.** An I2C GPIO expander on the SET pin can put the sensor to sleep between readings. The page recommends the PCF8574 and waits for the power measurement below. Two details are unchecked: whether the SET diode's drop turns off the charge pump that makes the sensor's 5 V, and how the seesaw board's pins start. The SCD-41's single shot, which `Scd41.start_single_shot()` already sends, could keep the two sensors' current peaks apart. Status: **undecided**; sources: [PMSA003I sleep mode](Hardware#pmsa003i-sleep-mode), R25.
- **Sound and the speaker.** Three routes reach a sound level over I2C: an analogue meter through an ADC, a self-contained I2C decibel meter, or a co-processor that reads the SPH0645LM4H. The speaker needs more hardware too. The microSD pins can carry I2S only at the cost of the card, and the source suggests that GPIO 32 and above need a firmware change, which nobody has tested. Miasma has no I2S code. Status: **undecided**; sources: [Microphone and speaker](Hardware#microphone-and-speaker), R25.
- **A hardware cure for a stuck bus.** A pulse on the PCA9548's RESET, from a wire on GPIO 0's test pad or from a co-processor that watches the wires, ends a hold that the clock pulses cannot free. The co-processor is designed and unbuilt, and its decision matrix rests on weights that the author chose. The next stuck bus decides it, by showing which wire is held. Status: **undecided**; sources: [A stuck bus](The-I2C-bus#a-stuck-bus), [A co-processor that resets the bus](The-I2C-bus#a-co-processor-that-resets-the-bus), R1, R2.
- **A cure for the PMSA003I's torn frames.** Stronger pull-ups on channel 4 might shorten a slow rising edge, and a resistor and capacitor filter on SCL might make it worse. Retries cover the failures today: all 72 of the soak test of 2026-12-19 recovered. Status: **undecided**; sources: [PMSA003I](PMSA003I), R7, R9.
- **The bus speed.** syn chose 50 kHz on 2026-12-15. The soak test of 2026-12-16 showed no gain over 100 kHz, and the data manual turned out to allow 100 kHz, so that note asked syn to confirm 50 kHz. No later note or commit records an answer, while AGENTS.md treats 50 kHz as chosen. Status: **unclear**; sources: [Bus](The-I2C-bus#bus), R6, R7.
- **The PMSA003I's read interval.** It stays at 10 s unless a soak test says otherwise. One idea is an interval such as 10,250 ms, in a soak test of its own, to see whether the failures follow the SCD-41's measurements. Status: **undecided**; sources: [Live readout](The-application#live-readout), R7.

### The lightning sensor

- **False strikes.** The AS3935 has counted strikes with no storm: 7 on 2026-12-16, 15 in the soak test of 2026-12-17, and 6 in the soak test of 2026-12-19. The settings for minimum strikes, spike rejection, and the watchdog threshold trade sensitivity for fewer false strikes, and syn has chosen none. The plan of 2026-12-16 was to read a night of raw events first, and those logs now exist. Status: **undecided**; sources: [Strikes with no storm](AS3935#strikes-with-no-storm), R8, R9, R10.
- **Options for a noisy room.** A factory-tuned board, a differential I2C link, an outdoor weather-station sensor, a check against Xweather and the rest are researched, and none is chosen or fitted. Each has unchecked details: the factory-tuned board's addresses, the differential buffer's low level against the PCA9548 and the bus guard, and Xweather's limits and fetch time. Powering the AS3935 down by humidity and pressure is a further idea. Status: **undecided**; sources: [Options for a noisy room](AS3935#options-for-a-noisy-room), R11.
- **A lightning display.** syn agreed a plan for a lightning card on Home and a full-screen takeover after a near strike on 2026-12-17, then asked for it not to be built yet. As planned, the takeover fires on each of the false strikes above. Status: **undecided**; sources: R8, R19.

### Verdicts, light and the screens

- **Gas boundaries.** Gas has a level only when the config file gives `verdicts.gas_kohm`, and syn sets those numbers from the logs of their own Presto. The live file has no `verdicts` yet, so nobody has seen a gas tile with a level on the glass. Status: **undecided**; sources: [Gas](Verdicts#gas), [The config file](Network#the-config-file), R17.
- **The Light page's dark limit.** It sits at 35 mW/m², about 5 lux, and Home's verdict uses 70 mW/m², about 10 lux. In ordinary room light the AS7343 saw about 1 lux at its default gain, so the app may need a higher gain or a longer integration time in dim light. Status: **undecided**; sources: `frontend/README.md` under "Open decisions", R19, R20.
- **The Latte theme.** `miasma.theme` defines Latte, but nothing selects it: Auto means Mocha until syn picks the light levels where Auto switches. A Latte splash needs a wordmark source because only the PNG exists. Status: **undecided**; sources: [Screens and navigation](Screens-and-navigation), `frontend/README.md` under "Open decisions".
- **The touch target.** `touch-min` is 48 px, and 64 px is kinder to a finger at a cost in space. Status: **undecided**; source: `frontend/README.md` under "Open decisions".
- **The ambient LEDs.** `Presto(ambient_light=True)` turns them on, and nothing decides what they show. The proposal is the verdict colour, dim and steady. Status: **undecided**; sources: `frontend/README.md` under "Open decisions", [Power](Hardware#power).
- **PM1 and PM10 on the particles tile.** The tile shows PM2.5 only, although the PMSA003I measures all three. The request is still logged as open. Status: **undecided**; source: R20.
- **Config keys and commands held back.** The retrospective check of 2026-12-18 left five ideas for syn. Three are keys: a theme, the ambient LEDs, and the AS7343's gain and integration time. The other two, a `sync_time` command and a key for the NTP servers, end in a DS3231 write. Status: **undecided**; sources: R15, R16.

### Over-the-air updates

- **The design's open decisions.** Nine have a recommendation that waits for syn. They cover where releases live, a second Presto on the desk, HTTPS or HTTP, and a shared key or a signature. They also cover how often the monitor checks, how the service setting is stored, where the boot stage's source lives, what Mog can do on site, and `.py` or `.mpy` files. Three have no recommendation: how the Presto learns new Wi-Fi details, whether the update key may sit in the encrypted backups, and how the boot stage records a confirmed trial without writing to the flash while the display runs. Status: **undecided**; sources: [Open decisions](Over-the-air-updates#open-decisions), R14.

### Clean-ups that need syn's approval

- **Stale files on the development Presto.** `images/bg.png` and `miasma/live_readout_screen.py` stay on the flash because mpremote never deletes. Removing them needs syn's approval. Status: **open**; source: [Device workflow](Development#device-workflow).
- **A stale Dependabot branch.** `origin/dependabot/pip/all-dependencies-03a54d7fce` still exists with no open pull request, from the `pip` updater that `.github/dependabot.yml` no longer has. Deleting it is a push. Status: **open**; source: R24.
- **Upstream bug reports.** Nobody has reported the defects in Pimoroni's `breakout_icp10125` and `breakout_as7343` to pimoroni-pico, according to a search on 2026-12-14. Status: **open**; sources: [ICP-10125](ICP10125), [AS7343](AS7343), R5.
- **Old paths in syn's roadmap.** `_human/TODO.md` still points at the README's old layout and at AGENTS.md bullets that have moved. Only syn edits that file. Status: **open**; sources: R22, R23.

## Measurements and tests not yet done

- **The 3.3 V rail.** The PMSA003I and the SCD-41 can together pass the NCP115's 300 mA rating, and nobody has measured the assembled build. A USB-C meter gives the total, and a meter on its amp range in the Qw/ST cable's 3.3 V wire gives the boards' share. An oscilloscope at the PMSA003I's connector, triggered while the SCD-41 measures with Wi-Fi on, shows any dip. The PMSA003I's sleep mode, the co-processor, and the differential link all wait on it. Status: **open**; sources: [Power](Hardware#power), README's [Where it stands](https://github.com/synmux/miasma#where-it-stands), [Untested](Over-the-air-updates#untested), R1, R12, R13.
- **Soak tests without an oscilloscope.** Two comparisons could point at the rail: the PMSA003I board on a 3.3 V supply of its own, and the SCD-41 in low-power periodic mode. Nobody has run either, nor tried a second supply on the Presto's battery connector. Status: **open**; sources: [Power](Hardware#power), R1.
- **The cause of the stuck bus of 2026-12-15.** The log cannot show which wire was held or which board held it. Nobody has checked whether the RP2350's I2C controller refuses to start a transfer while SDA is low, and the guard has freed 32 short holds but never met one that lasts. The next stuck bus can show which wire is held. Status: **open**; sources: [A stuck bus](The-I2C-bus#a-stuck-bus), R1, R7.
- **Why the PMSA003I tears frames.** The torn bytes fit an extra clock edge, which an oscilloscope on SCL at the sensor's connector could confirm. Nobody has checked whether the data manual's 2.7 V is an input threshold, which pull-ups channel 4 has, or whether the other boards filter 50 ns spikes. Nobody has measured how long the sensor takes to boot or found why it takes SDA during the PCA9548's read-back. Status: **open**; sources: [PMSA003I](PMSA003I), [Multiplexer](The-I2C-bus#multiplexer), R7.
- **The AS3935's antenna tuning.** The wrapper uses 96 pF from DFRobot's examples, and nobody has measured this board. It needs an oscilloscope on the IRQ pin. Status: **open**; sources: [AS3935](AS3935), R10, R11.
- **The AS3935's register.** Three things are still unknown: whether a read clears a lightning event, as it does a disturber; how long an unread event stays; and whether a disturber replaces an unread strike. No real strike has reached Miasma. A lightning tester might settle the first, but nobody has checked that it works with the SEN0290. A `TODO` in `miasma/sensors/as3935.py` marks the first. Status: **open**; sources: [AS3935](AS3935), [Live readout](The-application#live-readout), R5, R12.
- **The AS7343's undocumented behaviour.** The datasheet does not say whether turning SP_EN off and on restarts at the first cycle of SMUX, the chip's sensor multiplexer, how sticky AVALID is, or what the registers keep. Status: **open**; source: R5.
- **The DS3231's drift.** Its drift over weeks is unmeasured, and it was 2 s slow both times that network time checked it on 2026-12-17. Network time now corrects it every day. Status: **unclear**; sources: [DS3231](DS3231), R5, R13.
- **The `ticks_ms()` wrap.** The tick counter wraps after about 12.4 days, and no soak test has run that long. Status: **open**; sources: [Serial console](The-application#serial-console), R12.
- **A real hang and `drain()`.** The 5 ms wait gets lines out before a C driver blocks, but the bus has not stuck since that wait went in. Status: **open**; source: [Serial console](The-application#serial-console).
- **Characters outside ASCII.** `°` draws in bitmap6 at scale 2, `µ` draws blank, and nobody has checked the rest. Status: **open**; source: [Live readout](The-application#live-readout).
- **Telemetry timings.** Nobody has timed a telemetry build on the Presto. A card log flush took 68 ms to 126 ms on 2026-12-20, as [How a page is drawn](Screens-and-navigation#how-a-page-is-drawn) records. Status: **open**; sources: [The config file](Network#the-config-file), R8.
- **The over-the-air design's untested items.** Seven facts need testing on the Presto before code relies on them, among them whether the watchdog survives mpremote's interrupt and whether `WifiLink` rejoins after the access point restarts. Status: **open**; source: [Untested](Over-the-air-updates#untested).
- **The co-processor's unknowns.** Nobody has checked how a QT Py RP2040 takes 3.3 V with its USB port plugged in. Nobody has checked the pull-up on the PCA9548 board's RST or the level at the PMSA003I's reset input, through its diode, either. Nobody knows either whether freeing the bus lets a hung C driver finish, or whether the bus pull-ups feed boards whose power is cut. They matter only if the co-processor is built. Status: **open**; sources: [A co-processor that resets the bus](The-I2C-bus#a-co-processor-that-resets-the-bus), R2.
- **Alerts and footnotes in this wiki.** Nobody has tried them here. Status: **open**; source: [Formatting](Editing-the-wiki#formatting).

## Designed or planned, not built

- **Over-the-air updates.** The boot stage, the release directories, the updater, `just release`, the hosting, the fire drills and a soak test of the boot stage are all designed and unbuilt, and AGENTS.md forbids update code until syn asks. Status: **open**; sources: [Over-the-air updates](Over-the-air-updates), README's [Where it stands](https://github.com/synmux/miasma#where-it-stands), R14.
- **A watchdog.** `src/` arms no `machine.WDT`, so a crash freezes the screen, and a C driver that hangs on a stuck bus, or the touch driver's `OSError`, stops Miasma until someone unplugs it. The designed boot stage starts the watchdog. Status: **open**; sources: [The watchdog](Over-the-air-updates#the-watchdog), [Device workflow](Development#device-workflow), [A stuck bus](The-I2C-bus#a-stuck-bus).
- **Colour temperature.** The Light page and the light tile show `--` until Miasma has a matrix from the AS7343's bands to CIE XYZ. On 2026-12-16 syn chose to fit Miasma's own MIT matrix and to prefer ESPHome's GPL table as data when its JSON is present, with a calibrated matrix taking precedence later. Both `src/miasma/data/` and `src/miasma/data/esphome/` are still to be created. The config file's `light_kelvin` boundaries are parsed and kept but judge nothing. Within the plan, real-light validation waits for reference lights, and syn has yet to say whether the readout names its matrix or how accurate it must be. Once the GPL folder lands, run `licensee detect` at a depth that reaches it, then check that GitHub still reports MIT. Status: **open**; sources: README's [Where it stands](https://github.com/synmux/miasma#where-it-stands) and [Data under other licences](https://github.com/synmux/miasma#data-under-other-licences), [Light](Verdicts#light), [The config file](Network#the-config-file), R20.
- **Light calibration on the device.** syn plans a calibration from the engineering screen, with the curves stored on the microSD card. Status: **open**; sources: [Light](Verdicts#light), R19.
- **A gas baseline.** A baseline that learns the room's clean air could replace fixed gas boundaries. The idea on record tracks the logarithm of the resistance from 30 minutes after start-up and catches excursions in both directions. The plan promotes it only once four weeks of logs show that it catches real events and stays quiet through showers and cooking. Status: **open**; sources: [Gas](Verdicts#gas), R12, R18.
- **A readout that stops reopening a sticky channel.** After a PCA9548 reset, a board that keeps holding its wire sticks the bus again at its row's next retry. Nobody has written a readout that stops reopening such a channel. Status: **open**; source: [A co-processor that resets the bus](The-I2C-bus#a-co-processor-that-resets-the-bus).
- **A touch interrupt.** A tap or swipe that falls wholly inside a blocking sensor read is lost, about 6% of short taps by estimate. The FT6236's INT pin, GPIO 32, and the driver's interrupt mode could catch them, and nobody has tried it. Status: **open**; sources: [Navigation](Screens-and-navigation#navigation), R19.
- **A compass heading.** The LIS3MDL reports the field with the board's offsets in it, 65.3 µT against about 49 µT expected on 2026-12-14. A heading needs offset calibration and tilt correction from the LSM6DSOX, and the wrapper leaves both to an application that does not exist yet. Status: **open**; sources: [LIS3MDL](LIS3MDL), R5.

## Tech debt in the code and tools

- **History lost on a commanded restart.** The `restart` command flushes the log and the card log, then resets without saving the history, so up to 15 minutes of minute means go. A save goes to the card, which is safe while the display runs. Status: **open**; sources: `restart()` in [`src/miasma/app.py`](https://github.com/synmux/miasma/blob/main/src/miasma/app.py), R15.
- **The boot count misses the card log and MQTT.** `count_boot()` logs the count before `run()` adds the console sinks, so that line reaches only the serial console. The engineering screen's system tab still shows the count. Status: **open**; sources: [`src/main.py`](https://github.com/synmux/miasma/blob/main/src/main.py), [Boot count](Storage#boot-count), R8, R15.
- **The card log's flush grows with its file.** Each flush opens the day's file again, and the file system walks its clusters to the end. Opening a 9.7 MB day file took 44 ms on 2026-12-20, and a 19.5 MB one 66 ms. An append of 2.6 KB took 44 ms to a new file and about 72 ms to one of 8 MB, about 3 ms more for each MB. A flush has an idle call to itself, but a busy day's file reached 19.5 MB on 2026-12-17. Hourly files, or a file kept open between flushes, would hold the cost flat. Status: **open**; source: [How a page is drawn](Screens-and-navigation#how-a-page-is-drawn).
- **The card log starts late.** Lines wait in RAM until the clock is set, so a boot that hangs during the splash screen or the sensor check leaves nothing on the card. Status: **open (accepted)**; sources: [The card log](Storage#the-card-log), R8.
- **An uncaught touch error.** After 10 failed reads the FT6236 driver raises `OSError` from `touch_poll()`, `update()` and `partial_update()`, and nothing in Miasma catches it, so Miasma stops. Status: **open**; source: [The application](The-application).
- **A timed call announced as untimed.** In `Scd41.wake()`, the wake-up command goes through `machine.I2C`, which has a timeout, but `_run()` defaults to `untimed=True`. The console then logs a no-timeout call that is not one, and the guard waits 5 ms more. Status: **open**; sources: `Scd41.wake()` and `_run()` in [`src/miasma/sensors/scd41.py`](https://github.com/synmux/miasma/blob/main/src/miasma/sensors/scd41.py), [SCD-41](SCD41), R21.
- **The AS3935's settings are never rechecked.** A chip that resets on its own loses its tuning and calibration, and `poll()` never reads its settings back. Status: **open**; sources: [`src/miasma/sensors/as3935.py`](https://github.com/synmux/miasma/blob/main/src/miasma/sensors/as3935.py), R10.
- **Home's interference notice ignores noise.** The notice counts disturbers only, so a run of "noise too high" events leaves Home silent. Status: **open**; sources: `home_notice()` in [`src/miasma/views.py`](https://github.com/synmux/miasma/blob/main/src/miasma/views.py), R8.
- **The DS3231's 32 kHz output.** The output is on from power-up, and the Presto does not use it. Nothing calls `set_32khz_output(False)`, which saves a little current. Status: **open**; source: [DS3231](DS3231).
- **Repeated failure announcements.** A row whose build succeeds and whose read then fails the same way announces the failure at every retry, as [Live readout](The-application#live-readout) records. The audit of 2026-12-15 left that to syn. Status: **unclear**; source: R21.
- **The LIS3MDL driver is archived.** jposada202020 has archived the repository and marked the driver deprecated, so it gets no fixes. If it disappears, its files move into `src/micropython_lis3mdl/`, and ruff's complaints about them need fixing or excluding. Status: **open**; source: [Drivers for the bill of materials](The-Presto#drivers-for-the-bill-of-materials).
- **The LSM6DSOX driver has no pin of its own.** It follows `micropython_lib_ref`, so it moves only with the firmware's micropython-lib unless it gets its own ref. Status: **open**; source: [Drivers for the bill of materials](The-Presto#drivers-for-the-bill-of-materials).
- **Names-only stubs.** The 43 generated stubs in `stubs/device/` carry a `TODO` to replace their placeholder signatures, and real signatures come only from hand-written stubs. `tools/describe_modules.py` also has a `TODO` for unit tests of its rendering functions. Status: **open**; sources: [`tools/describe_modules.py`](https://github.com/synmux/miasma/blob/main/tools/describe_modules.py), [How imports resolve](Development#how-imports-resolve).
- **The sensor check screen has no test.** Its layout is checked only on the Presto. Status: **open**; source: [Screenshots and tests](Screens-and-navigation#screenshots-and-tests).
- **Unused WebSocket ports.** `remote/config.example.json` still lists the `ws` ports, which the TCP-only MQTT client never uses. Status: **open**; sources: [The config file](Network#the-config-file), R13.
- **The allocation rate.** By the soak test of 2026-12-19 Miasma allocated about 2.5 MB a minute. `CollectionSchedule` keeps the collections out of the rows' way, but nothing has reduced the allocation. On 2026-12-20 the screen's refresh worked out Home's regions again every second, in about 55 ms, whether anything had changed, which makes it one place to look. Status: **unclear**; sources: [Live readout](The-application#live-readout), R9.
- **The mpstubs project manager.** The MicroPython project manager was set aside on 2026-12-10 because it fell inside the 7-day cooldown. It may have cleared the cooldown since, and nobody has looked again. Status: **open**; source: [Package managers](Development#package-managers).
- **The DevSkim action's pin.** The workflow pins the action by commit, but the note of 2026-12-17 found that its Dockerfile uses floating tags, so the pin does not fix what runs. Status: **unclear**; source: R24.

## Accepted limitations

- **TLS handshakes block.** mbedtls does each step of a handshake in one call, which took up to about 0.7 s, past `RUN_BUDGET_MS`, and the longest network tick seen was 1.3 s, during a CA fetch or a handshake. syn accepted a stall of about 2 s every 10 minutes on 2026-12-17, and an AS3935 poll can wait behind it. Status: **open (accepted)**; sources: [How it shares the loop](Network#how-it-shares-the-loop), R13.
- **Long runs that delay the AS3935.** An AS7343 read that never gets a result holds the loop for about 1150 ms. After a failure, a rebuild can push an AS3935 poll to about 830 ms after the last one. Status: **open (accepted)**; source: [Live readout](The-application#live-readout).
- **Lost commands.** Commands travel at QoS 0, so one sent while the Presto has no MQTT session is lost. A Presto with no config file loaded takes no command at all, `check_config` included, until a routine check loads the file. Status: **open (accepted)**; sources: [Commands](Network#commands), R16.
- **History in RAM.** When the microSD card is missing, the history lives in RAM and a restart loses it. Status: **open (accepted)**; source: [Storage](Storage).
- **Sensor caveats.** The SCD-41's self-calibration assumes a weekly airing. The PMSA003I reads high outdoors, and Miasma applies no correction. The AS7343's irradiance is rough. Status: **open (accepted)**; sources: [Caveats](Verdicts#caveats), [AS7343](AS7343).
- **Fixed ambient temperature for the BME690's heater.** The binding fixes it at 20 °C, so the plate's real temperature drifts as the room warms or cools. Status: **open (accepted)**; source: [BME690](BME690).
- **Small timing slips.** About 1 in 50 LIS3MDL reads mixes axes from two samples, `save_system_clock()` can leave the DS3231 up to a second behind, and the PMSA003I's settling countdown runs again after a reset of the Presto alone. Status: **open (accepted)**; sources: [LIS3MDL](LIS3MDL), [DS3231](DS3231), [Live readout](The-application#live-readout).

## Documentation that has fallen behind

- **Project layout misses `heap.py`.** The tree on [Project layout](Project-layout) does not list `miasma/heap.py`, which holds `CollectionSchedule`. Status: **open**; sources: [Project layout](Project-layout), [`src/miasma/heap.py`](https://github.com/synmux/miasma/blob/main/src/miasma/heap.py).
- **The Verdicts page's last caveat.** [Caveats](Verdicts#caveats) says that no log yet holds the gas, CO2, temperature, or humidity values over time. The soak logs since 2026-12-17 hold every row's values every 30 s: the card log of that night has 1,105 BME690 value lines. Status: **open**; sources: [Caveats](Verdicts#caveats), [Live readout](The-application#live-readout), `logs/card-20261217.txt` on syn's computer.
- **Wi-Fi on the AS3935 page.** The table under [Options for a noisy room](AS3935#options-for-a-noisy-room) lists Wi-Fi as missing for an outdoor sensor, and the paragraph after it makes the Xweather check wait on Wi-Fi. Miasma has had Wi-Fi since 2026-12-17. Status: **open**; sources: [Options for a noisy room](AS3935#options-for-a-noisy-room), [Network](Network), R11.
- **Network facts on the over-the-air page.** [Over-the-air updates](Over-the-air-updates) still speaks of MQTT as a plan for later, in two places. It also says that nobody knows whether `tls` can verify a certificate on this firmware. Miasma has published over MQTT and verified every TLS connection since 2026-12-17. Status: **open**; sources: [Over-the-air updates](Over-the-air-updates), [HTTPS](Network#https), R14.
- **Old hardware in the research notes.** Several research notes describe wiring and power that have gone: the passive hub, the Qw/ST Pad, the battery, the OLED, and a BME280. Only R4 warns that older notes describe the earlier wiring. Status: **open**; sources: R4, R5, R25, R26, R27.

## Dated reminders

- **WE1 expires on 2029-02-20.** `miasma.trust` trusts syn.horse's issuing intermediate, WE1, to speed up the handshake. Remove it when syn.horse moves to another issuer, and by 2029-02-20 at the latest. Status: **open**; sources: [HTTPS](Network#https), R13.

## Closed since the notes

Older notes list these as open, and the code or history shows them finished:

- Wi-Fi, network time, the config file, MQTT, the private broker, and `allow_commands` are built and running. Sources: [Network](Network), R13, R16.
- The `RemoteConfig` class compares every field, and `run()` passes `Monitor.apply_verdict_limits()` as `on_config`. Sources: [The config file](Network#the-config-file), R16.
- The config keys `mqtt.logs.enabled` and `mqtt.telemetry.interval_s` and the `check_config` command are built. Sources: [The config file](Network#the-config-file), R15.
- The slow history load, 793 to 1054 ms, is down to about 200 ms, and garbage collection runs on a schedule. Sources: [History](Conditions-and-history#history), R8, R9.
- The history and the card log live on the microSD card, and the README and AGENTS.md describe the card log. Sources: [Storage](Storage), R8, R19, R29.
- The PMSA003I has a wrapper, and syn has confirmed touch on the glass. Sources: [PMSA003I](PMSA003I), [Navigation](Screens-and-navigation#navigation), R12, R28.
- The `just backup` recipe cleans up after a failure with a `trap`, and `just --list` describes `deploy` properly. Source: R21.
- Dependabot has no `pip` entry, ignores minor and major releases of the firmware-bound packages, and shares `exclude-newer` through `[tool.uv]`. The DevSkim job has minimal permissions and `persist-credentials: false`. Sources: [Package managers](Development#package-managers), R24.
- The soak backups that R9 left untracked are in the repository now, and every commit that the notes called unpushed is on `origin`, whose `main` is the commit this list was checked against. Sources: R1, R2, R9, R21, R23.
- GitHub reports the repository's licence as MIT. Source: `gh api repos/synmux/miasma/license`, checked on 2026-12-19.

## Research notes

syn's private notes in Basic Memory, by title, with the date each was last updated:

- R1: Miasma stuck I2C bus in the overnight soak test and the bus guard (2026-12-16)
- R2: Miasma co-processor that resets a stuck I2C bus (2026-12-15)
- R3: Miasma passive I2C hub, and how to bring it back for a GPIO expander (2026-12-15)
- R4: Miasma wiring without the Qw-ST Pad and passive hub (2026-12-15)
- R5: Miasma sensor driver audit and datasheet facts for MicroPython wrappers (2026-12-14)
- R6: Miasma PMSA003I driver port and frame measurements (2026-12-16)
- R7: Miasma overnight soak test of 2026-12-16 and PMSA003I torn frames (2026-12-16)
- R8: Miasma overnight soak test of 2026-12-17 from the card log (2026-12-19)
- R9: Miasma overnight soak test of 2026-12-19 and the slow history load (2026-12-19)
- R10: Miasma AS3935 false lightning strikes (2026-12-16)
- R11: Lightning detection options resilient to electrical noise (2026-12-16)
- R12: Miasma live readout design and Presto timing measurements (2026-12-15)
- R13: Miasma Wi-Fi, HTTPS config and MQTT groundwork (2026-12-18)
- R14: Miasma over-the-air update design and MicroPython OTA research (2026-12-15)
- R15: Miasma retrospective config keys and MQTT commands check (2026-12-18)
- R16: Miasma AGENTS rule for config keys and MQTT commands (2026-12-19)
- R17: Miasma configurable verdict thresholds design (2026-12-18)
- R18: Miasma verdict thresholds and their sources (2026-12-17)
- R19: Miasma four-page UX and engineering screen (2026-12-19)
- R20: Miasma design system with Catppuccin Latte, Mocha and lime (2026-12-16)
- R21: Miasma README and AGENTS claim audit against the code (2026-12-15)
- R22: Miasma AGENTS and README split into docs (2026-12-19)
- R23: GitHub wiki format and Miasma's docs move into the wiki (2026-12-19)
- R24: Dependabot for uv projects needs the uv ecosystem only (2026-12-17)
- R25: Pimoroni Presto spare pins, LiPo Amigo Pro charge current, and I2C sound options (2026-12-14)
- R26: Presto BME280 reads -40.0C behind PCA9548 mux - address collision at 0x76 (2026-12-10)
- R27: MicroPython drivers for SSD1306 OLED, LSM6DSOX and LIS3MDL IMU, and MAX17048 on the Presto (2026-12-14)
- R28: Miasma sensor check screen and Presto MicroPython findings (2026-12-14)
- R29: Miasma AGENTS prompt audit against Claude Opus 5.5 (2026-12-19)
