# The reflow oven

The boards are hicart's, and so is the oven that builds them: this whole
project is how electronics got learned, and the oven is part of it.
These notes keep what was learned the first time, so the next oven
starts from it.

## What reflow has to achieve

Whatever the oven, the job is the same: every joint above the solder's
melting point, and no part above its own limit.

- Lead-free SAC305 melts at about 217°C; joints want about 230-245°C for
  a short while to wet. Most parts are rated to about 250-260°C peak. So
  the coldest joint must be above about 230 while the hottest part stays
  under about 250.
- That makes the real target one number: **the spread across the board
  at peak, under about 15-20°C.** Everything else serves it. Ramp limits
  (1-3°C/s) keep parts from cracking and flux from burning off early;
  the soak lets slow parts (the BGA) catch up with fast ones before the
  peak.
- **How heat arrives decides the spread.** In air, nothing can get
  hotter than the air: it is a ceiling. A lamp has no ceiling: a part
  stops rising only when it loses heat as fast as it gains it, so a
  dark, absorbing part under a lamp runs hot (the Samtec connector on
  the dev board nearly melted). Still air carries heat poorly, though:
  a rough estimate for a 100 × 64 mm board gives ~0.1°C/s in still air
  30°C hotter, too slow for a ramp. Large, moderately hot surfaces facing
  the board (top and bottom) heat it fast *and* evenly, by long-wave
  radiation and by warming the air. That is what a preheated T962A's
  walls became, and what a Controleo-style oven's elements are.
- **The test for any oven:** one thermocouple at the coldest place
  (under the BGA), one on the hottest part (a dark connector), and the
  spread between them at peak. Each mod is judged by whether it shrinks
  that number.

The first time, profiles were designed from these parameters, not as
lists of points: `profiling.py` in https://github.com/nelgau/reflow_remote
builds one from the soak's range and slope, the peak and its time, and
the ramp slopes, and the slopes were tuned to what the oven could
deliver ("can the oven deliver this slope?" was the recurring question).
Its later profile peaks at a setpoint of 220°C, just above liquidus; the
setpoint is the oven's probes, not the board, so the board may well have
run hotter. That repo (March 2021) is the remote that went with the
firmware's last commit, with logs of real runs: a baseline for the next
oven.

## The first one (2020-21)

A T962A, bought during the pandemic and modified to reflow the dev board
(the board that later booted Mario 64). It was thrown out in the moves
since. What was done to it:

- **The tape.** The stock tape inside came out; Kapton went in.
- **The chassis ground.** It wasn't grounded out of the box; it was
  grounded.
- **Temperature.** Stock, it reads its thermocouples through an opamp
  into the microcontroller's own ADC, poorly. The Unified Engineering
  "Better thermocouple interface" board replaced that: four MAX31850K
  chips on one 1-wire bus, soldered to the pads the cold-junction sensor
  used. Four channels: two for the oven's own probes, two run outside the
  chassis, free for anything. The chips compensate their own cold
  junction. Four was a choice, not a limit. Its published layout was
  miserable to build: no room between the chips or to the board's edge,
  and joints that couldn't be seen, so no telling whether they were
  good. If the first oven's mods are redone before our own board, this
  board is laid out again, by us, with room to solder and to inspect.
- **Firmware.** The community firmware, then changes of our own (below,
  "The firmware"): telemetry over a serial line, and programming through
  the same lines with a USB-serial adapter. The controller enters
  programming mode by a key held at power-on, which always felt risky:
  could a bad flash leave it unable to take another? (It can't; see "The
  firmware".)
- **The port.** A USB port in the back panel, for the serial line. The
  steel is thick, and with no drill press the hole was drilled out as a
  ring of small holes and filed by hand, until fingers went numb.

## The oven

Bought Dec 18, 2026, on eBay: a Taian Puhui T-962A, produced June 2016
(label "16.06"), AC 110 V / 60 Hz, 1500 W, the flat back with the fan
behind a plain grille (no duct collar). Bought for a makerspace lab
before 2019 and, by the seller's account, never used. The same
generation as the first oven, the one the community firmware was
written for.

## The guides followed

- esden's write-up, short and long:
  https://esden.net/blog/2017-11-27-upgrading-a-t962a-reflow-oven/ and
  https://forum.1bitsquared.com/t/upgrading-a-t962a-reflow-oven/126
- The Unified Engineering firmware's wiki, and its thermocouple board:
  https://github.com/UnifiedEngineering/T-962-improvements/wiki and
  https://github.com/UnifiedEngineering/T-962-improvements/wiki/Better-thermocouple-interface

What they add, worth keeping:

- The masking tape gives off harmful fumes when hot. There is more of it
  hidden behind the "ruler" cover above the drawer.
- The earth wire often doesn't reach bare metal under the powder coat:
  check continuity from the earth pin to the drawer rails, and scrape
  the coat at the screws until there is. Then a GFCI/RCD can trip on a
  fault.
- Disconnect the heater relay's control wire while flashing.
- A reader found a dangerous state after a firmware upgrade: blank
  display, heater on. A 10k pull-up from ~RESET to 3V3 fixed it. Check
  for this on the next oven before trusting it unattended.
- Use the middle third of the tray, put scrap PCB under the board so the
  tray doesn't sink its heat, and preheat to about 40°C.
- The wiki has a convection mod with a hot-air fan, and a page on
  controlling the system fan; read them before designing the baffles.

## The firmware

Nelson's fork, https://github.com/nelgau/T-962-improvements (master), is
built on Helmut Raiger's fork of the Unified Engineering firmware, which
brought the serial shell and logging. Nelson's changes, Oct 2020 to Feb
2021:

- **The thermocouples:** all four channels read from the 1-wire board,
  and the cold junction no longer added twice (the MAX31850K's reading
  already includes it). The control temperature is the plain average of
  the left and right probes.
- **The PID:** the setpoint and temperature had been truncated to whole
  degrees, and the profile interpolated in whole seconds; both became
  floats, so the setpoint moves smoothly and the PID stops chasing steps.
- **A preheat, in the firmware:** a reflow first warms to the profile's
  first setpoint, then holds there for a set time (two minutes at the
  last commit; five for a while) before the profile starts.
- **The fan:** its minimum speed settable from the shell.
- **Telemetry:** tagged lines (`[REFLOW] START`, `BEGIN <phase>`,
  `LOG ...`, `END`) with every probe, the setpoint, heater and fan.
- **`remote.py`:** a live plot of a reflow over serial (matplotlib). It
  reads the older comma-separated log, not the tagged lines the last
  commit made, so it was mid-change. Its `set_profile` sends `select
  profile` and `set setpoint`, commands the shell doesn't have; the
  shell's `save <name> <values>` (up to 48 comma-separated setpoints, one
  per 10 s) is the command that would have done it.
- **Safety and sanity:** fan and heater forced off in the bootloader,
  shorter beeps, flashing with lpc21isp's `-control -verify`.

**Recovery is safe.** The controller is an NXP LPC214x. Holding F1 at
power-on makes the firmware jump to the chip's bootloader, which is in
ROM; lpc21isp's `-control` can also drive reset and the ISP pin from the
serial adapter, and esden did it by hand by grounding n_ISP and pulsing
n_RESET. A bad flash can't take the ROM bootloader with it.

## What made it work

- **Preheat the oven before the board goes in.** Hot walls give heat
  instead of soaking it up, and the controller no longer had to run the
  lamps flat out for most of the ramp: that kept parts, connectors among
  them, from melting.
- **Profile at the board, not the air.** A thermocouple held to the board
  by the smallest square of aluminum tape that would do (more tape is
  more thermal mass, and a slower, wronger reading) and a lot of Kapton
  over it; then run the profile and watch that probe. The method came
  from a presentation found online, NASA's perhaps.
- **The oven's own probes say little about the board.** They hang high,
  near the middle of the chamber in height, front and back, measuring the
  air; plotted side by side they disagree, and more so with the fan.

## The fan, and the heat's shape

The fan pulls cold air in at the back (it can't move hot air without
damage); the hot air leaves underneath. Pulsed slowly, by PWM in the
modified firmware, it gives some convection. But it blows into the middle
of the chamber from the back, and the back runs colder than the front.
The oven is built to heat by infrared from its quartz lamps, not by moving
air; the aim is to make it more of a convection oven.

## Next time

- **Baffles under the lamps**, so they don't shine straight onto the
  board and more of the work is done by moving air. Planned before, never
  tried. Sheet metal made to a drawing: cut and bent by a service
  (SendCutSend, or JLC's own sheet metal).
- **A deflector in front of the fan inlet**, sending the cold air along
  the side walls instead of through the middle; it should set the air
  turning. A rectangle of aluminum, bent at the top, two holes. Two
  probes, front and back, would show whether it evens the heat out.
- **More probes inside**, for the heat's distribution, and how the fan,
  the baffles and the deflector change it. Adding them means taking the
  chamber's insulation apart.
- **Better firmware**, written with Claude: telemetry, and an oven that
  takes commands (below, "The firmware, redone").
- **The port hole**, with a knockout (chassis) punch or a step drill bit
  rather than a ring of holes and a file.
- **Profiles sent over serial**, so none are hard-coded: the shell's
  `save` command already takes one; the program on the computer just
  has to send it.

## The firmware, redone

The 2020 work stays as it is, in Nelson's fork
(https://github.com/nelgau/T-962-improvements, master); the rebuild
starts clean here:

- `firmware/controller/` starts at `00ba609`, Helmut Raiger's last commit
  (his fork brought the serial shell, which we keep), with its history.
  The mods come back one at a time, each tested.
- **A preheat of its own.** The walls reaching equilibrium is a fact
  about the oven, not about the profile: the preheat gets its own
  temperature, and holds until the probes stop changing (for example,
  under half a degree a minute for a few minutes), not for a fixed time.
  Then every profile starts from the same state.
- **Profiles sent over serial**, never hard-coded.

## The controller, kept small

The controller can start a fire, so its program should be small enough
to read in an afternoon.

- **Its job:** drive the heater and fan, close the control loop, run the
  state machine of a reflow (preheat, wait, profile, cool), enforce the
  safety rules, speak one small framed protocol to our board, and show
  its state on the LCD.
- **Everything else moves out:** profile storage, the menus, the text
  shell and its parser, logging formats. Profiles arrive over the link;
  the computer's program does the rest.
- **Two buttons matter:** *abort*, and *acknowledge*. A reflow preheats,
  beeps when the oven is ready, and waits; the board goes in, the drawer
  closes, and only the acknowledge button starts the profile. A person
  at the oven starts every profile.
- **Built by subtraction:** the community firmware's drivers (pin map,
  LCD, keypad, thermocouples, heater and fan, bootloader entry) are
  proven on real ovens. Keep them, prove they behave the same, then
  delete everything above them, one piece at a time.
- **Our own controller board** is an option for later, kept in reserve:
  the mains power supply on the stock board makes it a bigger job than
  it looks, so the stock board is simplified first.

## The board

A board of our own, on standoffs on the side wall of the electronics
compartment (away from the chamber), held by a small sheet-metal
bracket. It replaces the loose USB-serial adapter of the first oven and
the thermocouple board soldered to the controller's pads.

- **A microcontroller** between USB and the oven's controller: an RP2040
  or an STM32, not yet chosen. (The RP2040: a ROM bootloader, and Raspberry
  Pi's debug-probe firmware already bridges USB to serial. An STM32 with
  USB: fewer parts, its flash on the chip.)
- **The thermocouple chips on our board**, read by our microcontroller,
  so any chip will do. Four channels at least: two for the oven's
  probes, two on panel-mount jacks for probes from outside. The
  MAX31850K is sufficient; better chips (MAX31856, MCP9600/9601) are
  options.
- **One connection to the controller: its ISP header.** UART0, reset
  and ISP. Over UART0 the link is framed (packets with a checksum and a
  type), end to end: one USB serial port on the computer, and a program
  there (the remote) that sends commands and receives telemetry and log
  messages. No shell: anything typed by hand goes through the remote.
  Frames are COBS-encoded with a CRC-16, and end with the only zero byte
  on the wire, so a receiver that loses its place drops what it has and
  starts again at the next zero. Telemetry carries a sequence number
  (gaps are marked, not resent); commands carry an ID, are acknowledged
  and resent on a timeout, and are written so doing one twice is
  harmless.
  Our microcontroller passes frames through, and answers the ones meant
  for it, the controller's requests for temperatures among them. No
  soldering onto the controller's parts, and the mod unplugs.
- **Until the framing exists**, the rebuild keeps Helmut's text shell
  for bring-up; the framed link replaces it.
- **Flashing through it.** Our board drives reset and ISP, so it knows
  when the controller is being programmed, and passes the bootloader's
  bytes straight through.
- **Power.** Some versions of the header have a sixth pin with 3.3 V;
  the traced schematic (`firmware/controller/schematic-T962.pdf`) shows five. If there's no power on the header,
  or the controller's regulator (an LM2575 to 5 V, then an AMS1117 to
  3.3 V) can't spare it, one wire to the 5 V rail and our own regulator.
  The oven must work without a computer, so the board is powered by the
  oven, not by USB.
- **Other mods it could carry**, to choose before rev A: the system fan
  control, ...
- **The smarts stay outside the oven.** USB on the back panel; anything
  networked (a Raspberry Pi, the Mac) sits beside it. The protocol is
  the same over any wire.

Considered and set aside: two USB serial ports on the computer, a
text console beside a data port (one framed port and the remote do
both jobs, with less firmware on our board); MAX31850Ks on the controller's 1-wire pad (no
firmware change, but locked to that chip), and our microcontroller on
the controller's I²C bus, where its EEPROM is (its own wire, but
soldered to the pull-ups). The controller's second UART isn't free: its
pins, P0.8 and P0.9, drive the fan and the heater.

## Safety

- **Reflow control stays on the controller.** Our board measures,
  relays and reports; nothing it does can turn the heater on.
- **Losing the thermocouples is a panic.** If readings stop, after a
  very short timeout (no valid reading for one second, four of the
  controller's 250 ms cycles: one corrupted frame is noise, a second of
  silence is a failure): lamps off, fan on, the error on the display, and
  it stays that way. No button clears it, only cutting the power.
- **Check before heating.** At power-on, the controller confirms it can
  reach every thermocouple, or refuses to heat at all.
- **Firmware is not the last line.** A chip can hang, so two safeguards
  that need no code:
  - the heater's drive line defaults to off whenever the chip is in
    reset or has crashed (a pull-down, if the board has none; check the
    schematic, then the real board, and the reset pull-up above, "The
    guides followed");
  - an independent over-temperature cutoff (a thermal fuse or bimetal
    thermostat in series with the lamps), if the oven has none. Before
    the oven is closed up for the last time.
- **Before anything is flashed: `firmware/controller/src/config.h`.**
  As imported (Helmut Raiger's last commit), it enables his own hardware
  mods: `USE_FET_DRIVER` (FETs in place of the 74HC04 that drives the
  opto-triacs, which *inverts* the drive: high means on),
  `USE_SECONDARY_HEATER` and `USE_PRECISION_OPAMP`. On a stock board,
  `USE_FET_DRIVER` would turn the heater on when the firmware means off.
  Nelson turned all three off in 2020 (c8108d4 in the fork, "Disable
  USE_SECONDARY_HEATER, USE_FET_DRIVER, and USE_PRECISION_OPAMP"); the
  rebuild does the same, as its first change, checked against the real
  board.
- **The watchdog.** The LPC214x has a hardware watchdog: if the program
  stops checking in, the chip resets (and, with the heater line
  defaulting to off, the lamps go out). Feed it only from the main loop,
  never from an interrupt, or a stuck main loop with a live timer
  interrupt keeps it happy while the oven heats. As far as Claude knows,
  once enabled in reset mode it can't be turned off until the next
  reset; confirm in the user manual.
- **Test it by making it fire.** A test build (or hidden key combination)
  turns the heater output on, disables interrupts and spins. Check that
  the drive turns off within the timeout, the chip resets, and the
  heater stays off after reset. First with a stand-in load (an LED or
  indicator on the relay's control side, or a meter on the drive line),
  then briefly with the lamps, someone standing there.
- **In order of danger, not a strict sequence:** the chassis ground
  first, the moment the oven arrives; the heater default-off before any
  firmware of ours runs it; the thermal cutoff before it's closed up for
  good. Other work goes on in between.

## Making the parts

Sheet metal from a service (SendCutSend, or JLC's), drawn in Fusion 360
(its sheet-metal tools export the flat pattern): the board's bracket,
the baffles, the fan deflector, a plate for the USB port. Stainless 304,
with stainless screws, so dissimilar metals never come up. A simple
part first, to learn the service before the real ones. The new oven gets
bought when the work is ready for it; it can wait in its box.

## Other ovens

- **Controleo3**, sold assembled: as understood, natural convection only,
  with a servo that opens the door for the cool-down. It might do; hot
  spots are the worry, on a board with a dense BGA beside larger copper.

Whether an oven is needed at all depends on rev A: if JLC's assembly
works, the oven is for the boards built here, and rework wants a hot-air
station.
