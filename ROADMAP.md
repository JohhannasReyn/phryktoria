# ROADMAP

╔═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════╗
║                                         Curriculum Overview                                                       ║
╠════════════════════════════════╦═══════╦═══════════════════════════════════════════════════╦══════════════════════╣
║ Phase                          ║Weeks  ║Focus                                              ║Hardware              ║
╠════════════════════════════════╬═══════╬═══════════════════════════════════════════════════╬══════════════════════╣
║ 0. Setup                       ║1      ║Windows toolchain, PlatformIO, first serial output ║Arduino               ║
╟────────────────────────────────╫───────╫───────────────────────────────────────────────────╫──────────────────────╢
║ 1. C++ foundations + Tinkercad ║2-5    ║Language core, GPIO logic in simulation            ║Tinkercad, HackerRank ║
╟────────────────────────────────╫───────╫───────────────────────────────────────────────────╫──────────────────────╢
║ 2. Real hardware + sensors     ║6-9    ║UART, interrupts, I2C, sensor driver               ║Arduino, magnetometer ║
╟────────────────────────────────╫───────╫───────────────────────────────────────────────────╫──────────────────────╢
║ 3. GPS + digital compass       ║10-12  ║NMEA parsing, tilt-compensated heading             ║RAK base board + GNSS ║
╟────────────────────────────────╫───────╫───────────────────────────────────────────────────╫──────────────────────╢
║ 4. LoRa messenger              ║13-17  ║Meshtastic as user, then custom firmware           ║RAK4631               ║
╟────────────────────────────────╫───────╫───────────────────────────────────────────────────╫──────────────────────╢
║ 5. Integration                 ║18-20  ║Single handheld, power, enclosure                  ║Full build            ║
╚════════════════════════════════╩═══════╩═══════════════════════════════════════════════════╩══════════════════════╝

## Next Steps

╭──────────────────────────────────────────────────────────────────────────────┬────────┬───────────────────────────────────╮
│ Item                                                                         │ Owner  │ Due                               │
├──────────────────────────────────────────────────────────────────────────────┼────────┼───────────────────────────────────┤
│ Create the GitHub repository and share access                                │ John   │ Before next session               │
│ Set up a HackerRank account and complete the first C++ basics track          │ Connor │ Before next session               │
│ Watch the first assigned Bucky video segment on variables and control flow   │ Connor │ Before next session               │
│ Build a PlatformIO project that prints over USB serial                       │ Connor │ Next session                      │
│ Decide the board to buy, starting with a Pico-class board or equivalent      │ Connor │ Next session, before any purchase │
╰──────────────────────────────────────────────────────────────────────────────┴────────┴───────────────────────────────────╯

Each session includes a 10-15 minute lesson and a 15-minute hands-on exercise. The remaining time covers review, debugging, and the next assignment.

Phase 0: Setup

Week 1: Windows toolchain and first build (60 min)

 - Lesson: Compile, link, and flash. PlatformIO project structure and platformio.ini.
 - Setup: Check Device Manager for the COM port. Some Arduino clones need a CH340 driver.
 - Assignment: Build and upload a program that prints a message over serial.
 - Outcome: Explain what each file does and read the output from the serial monitor.
 - Phase 1: C++ Foundations and Tinkercad

Week 2: Types, control flow, and bit operations (60 min)

 - Lesson: Fixed-width integers, const, if/switch, loops, and bit masks.
 - Tinkercad: Blink an LED at a set rate, then control the rate with a potentiometer.
 - HackerRank: Basic types and control flow.
 - Outcome: The potentiometer changes the rate without changing the program structure.

Week 3: Functions and register-style logic (60 min)

 - Lesson: Pass by value vs. reference, set_bit, clear_bit, and toggle_bit. Hardware registers are bitfields.
 - Tinkercad: A 4-LED binary counter with each bit set through a helper function.
 - HackerRank: Functions and arrays.
 - Outcome: Write the bit helpers from scratch and explain each one.

Week 4: Classes and resource ownership (60 min)

 - Lesson: Classes, constructors, encapsulation, and RAII. A Led class that owns its pin.
 - Tinkercad: Three LEDs controlled by Led objects, plus a button that cycles patterns.
 - Bucky: Classes video, paired with the exercise.
 - Outcome: Explain why the pin is private and what the class should do on destruction.

Week 5: State machines and non-blocking timing (60 min)

 - Lesson: Enums, enum class, finite state machines, and timing with millis() instead of delay().
 - Tinkercad: A traffic-light simulator with a pedestrian button.
 - Outcome: The program stays responsive while waiting, with no blocking delay() calls.
 - Phase 2: Real Hardware and Sensors

Week 6: Moving to the Arduino (60 min)

 - Lesson: Reading a pinout and schematic, current limits, pull-ups, and breadboard wiring.
 - Assignment: Port the Week 5 traffic light to the real Arduino without changing the logic, only the pin-level code.
 - Outcome: The logic code is identical and only the hardware layer changed.

Week 7: UART and interrupts (60 min)

 - Lesson: UART frames, baud rate, polling vs. interrupts, and writing short interrupt service routines (ISRs).
 - Assignment: Echo serial input back, then add a button-triggered interrupt that sets a flag.
 - Outcome: The ISR only sets a flag and the main loop does the work.

Week 8: I2C and datasheets (60 min)

 - Lesson: I2C addressing, start and stop conditions, ACK and NACK, and reading a register map.
 - Assignment: Read a magnetometer's chip ID register with raw I2C calls, before using any library.
 - Outcome: Explain every byte on the bus during the read.

Week 9: Sensor driver with host tests (60 min)

 - Lesson: Scaling raw sensor values, calibration, and unit tests that run on the PC.
 - Assignment: Write a magnetometer driver class and test its scaling math with doctest on the PC before running it on hardware.
 - Outcome: The host tests pass before the code runs on the Arduino.
 - Phase 3: GNSS and Digital Compass

Week 10: GNSS over serial (60 min)

 - Lesson: NMEA sentences, checksums, and parsing without dynamic allocation.
 - Setup: Connect the RAK base board and GNSS module. Solder the GNSS antenna connector if needed.
 - Assignment: Parse $GNRMC and print latitude, longitude, and fix status.
 - Outcome: The parser rejects a bad checksum and reports a no-fix state.

Week 11: Heading and tilt compensation (60 min)

 - Lesson: Heading from magnetometer X and Y, why tilt compensation needs an accelerometer, and magnetic declination.
 - Assignment: Print compass heading, then add a tilt correction.
 - Outcome: Heading stays stable when the board is tilted, and explain why.

Week 12: Bearing to home (60 min)

 - Lesson: Great-circle bearing between two coordinates, and how GPS bearing differs from compass heading.
 - Assignment: Store a home point and show the direction to it alongside the compass heading.
 - Outcome: The arrow points the right way on a walk outside.
 - Phase 4: LoRa Messenger

Week 13: Meshtastic as a user (60 min)

 - Lesson: What LoRa is at the physical layer and what Meshtastic adds on top.
 - Assignment: Flash stock Meshtastic onto the RAK4631 and send a message to a second device. Write up what happens between send and receive.
 - Outcome: A message arrives on a second node. This is the motivation milestone.

Week 14: SX1262 over SPI (60 min)

 - Lesson: SPI basics, the SX1262 command model, and the radio state machine.
 - Assignment: Read the chip's status register over SPI without a library.
 - Outcome: Name each command byte sent.

Week 15: Raw packets (60 min)

 - Lesson: Frequency, spreading factor, and bandwidth trade-offs. Duty-cycle rules per region.
 - Assignment: Send a fixed test packet and receive it on a second board using RadioLib. Explain what the library handles.
 - Outcome: A packet with a known payload arrives intact.

Week 16: Packet format and reliability (60 min)

 - Lesson: Framing, a header with sender ID and sequence number, CRC, and acknowledgments.
 - Assignment: Design and test a small text-message format between two boards.
 - Outcome: Dropped packets are detected and reported.

Week 17: Power budget (60 min)

 - Lesson: Sleep modes and current measurement.
 - Assignment: Measure idle, receive, and transmit current with a multimeter and estimate battery life from those numbers.
 - Outcome: Estimate from measured current, not the spec sheet.
 - Phase 5: Integration

Week 18: One device, several jobs (60 min)

 - Lesson: Scheduling GNSS, sensor, and radio work in one loop. Shared state and avoiding race conditions with ISRs.
 - Assignment: Run compass, GNSS, and radio together while sending a location message.
 - Outcome: No subsystem blocks another.

Week 19: Display and inputs (60 min)

 - Lesson: Button handling and a menu state machine.
 - Setup: Add the 240x320 touch display once the core is stable.
 - Assignment: Show heading, bearing, and distance to home.
 - Outcome: The screen updates without visible lag.

Week 20: Packaging and capstone (60 min)

 - Lesson: Enclosure, antenna placement, battery and charging, and writing a design summary.
 - Assignment: Build the handheld, test it on a field walk, and write a one-page design summary.
 - Outcome: Explain every subsystem and trade-off in the summary.

## Items to Confirm
 - Which board the starter kit is for. Phases 1 and 2 assume the Arduino. If the kit is for the Raspberry Pi, Phase 2 needs adjusting because the Pi runs Linux and isn't suited to real-time firmware.
 - Whether the RAK kit includes the RAK4631 core. The cart listing doesn't show it explicitly.
 - Timing of the RAK purchase. The GNSS module is needed by Week 10, and the RAK4631 by Week 13.
 - Magnetometer part. Will need to confirm the exact part before Week 8.