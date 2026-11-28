mhz19b: MH-Z19B NDIR CO₂ sensor
===============================

ESP-IDF driver for the MH-Z19B NDIR CO₂ sensor connected to UART.

The sensor owns a plain UART line: it is configured for 9600 baud, 8 data bits,
no parity and one stop bit, and every exchange is a fixed nine-byte frame that
starts with ``0xFF 0x01``, carries the command and ends with a checksum. The
driver builds the requests, verifies the header, the echoed command and the
checksum of the answer, and converts the two data bytes into a CO₂ concentration
in ppm.

Features
--------

- CO₂ concentration in ppm, read with the standard "read CO₂" command.
- Detection range of 2000 or 5000 ppm: selecting it and reading it back.
- Automatic baseline correction: switching it on and off, and reading its state.
- Manual zero-point calibration at 400 ppm.
- Firmware version read, which is what distinguishes the variants of the family.
- Warm-up handling: the datasheet requires three minutes of warm-up after
  power-on, and the driver also offers a "smart" check for the case where the
  sensor stayed powered while the MCU was reset.
- A minimum interval between two readings, the same rate at which the sensor
  blinks its LED.
- Rejection of corrupted frames: a wrong header, a wrong echoed command or a
  wrong checksum is reported as an error instead of being turned into a
  plausible-looking number.

Hardware
--------

The sensor needs a 5 V supply and talks 3.3 V logic, so its ``TX`` line can be
connected to the ESP32 directly. ``TX`` of the sensor goes to the ``RX`` of the
ESP32 and ``RX`` of the sensor to the ``TX`` of the ESP32.

======== ========== ====================================
MH-Z19B  ESP32      Note
======== ========== ====================================
``VIN``  5 V        the sensor does not run from 3.3 V
``GND``  GND        common ground is required
``TX``   ``RX`` pin  sensor output, ESP32 input
``RX``   ``TX`` pin  sensor input, ESP32 output
======== ========== ====================================

The example defaults are 12 and 13 on ``esp32``, ``esp32s2`` and ``esp32s3``,
and 4 and 5 on ``esp32c2``, ``esp32c3``, ``esp32c5``, ``esp32c6``,
``esp32c61``, ``esp32h2`` and ``esp32p4``.

Notes and limitations
---------------------

- A reading taken during the first three minutes after power-on is not valid.
  ``mhz19b_is_warming_up()`` with the second argument ``false`` waits the full
  three minutes; with ``true`` it reads the sensor and treats a change in the
  value as the end of the warm-up.
- The sensor is read at most once per five seconds, which is the rate at which
  the built-in LED blinks. ``mhz19b_is_ready()`` reports whether the interval
  has passed.
- Automatic baseline correction assumes that the room drops to about 400 ppm of
  fresh air at least once a day. In a closed space that never sees fresh air the
  correction drifts the readings; switch it off and calibrate the zero point by
  hand.
- The manual zero-point calibration sets the current reading to 400 ppm. Leave
  the sensor in fresh air for at least 20 minutes before the call and do it with
  automatic baseline correction off.
- Span calibration (command ``0x88``) is not implemented.
- The range, the state of the automatic baseline correction and the firmware
  version are read with commands that the datasheet does not document. They work
  on the parts they were tested with and may answer nothing on others.
- The driver has no mutex: one descriptor per UART port, calls from one task.

API reference
-------------

 .. doxygenfile:: mhz19b.h
