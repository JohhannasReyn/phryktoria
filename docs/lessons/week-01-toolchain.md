# Week 1: Windows toolchain and first build

**Goal:** get a program you wrote running on a real board, and know what happened on the way there.

By the end you should be able to:

- describe what compiling, linking and flashing each do
- say what each file and folder in a PlatformIO project is for
- read your program's output in the serial monitor

## Before the session

- [ ] Clone this repo (steps are in the [README](../../README.md))
- [ ] Install [VS Code](https://code.visualstudio.com/)
- [ ] In VS Code, open Extensions, install **PlatformIO IDE**, and restart when it asks. The first install can take several minutes.
- [ ] Find your Arduino and a USB cable that carries data. Some cables only charge.
- [ ] Check the name printed on the board (Uno, Nano, ...) and send it to me

## 1. From text to a running chip

Your computer can't run the Arduino's program, and the Arduino can't read C++. The toolchain covers the gap:

```text
main.cpp --compile--> main.cpp.o --link--> firmware.elf --convert--> firmware.hex --flash--> board
```

| Step | What happens | A typical failure |
|---|---|---|
| Compile | Each `.cpp` file is translated, on its own, into machine code | `expected ';' before ...` |
| Link | The pieces and the libraries are joined, and every function call is matched to a real function | `undefined reference to ...` |
| Flash | The finished program is copied over USB into the chip's flash memory | `can't open device "COM5"` |

Knowing which step failed tells you where to look. A missing semicolon has nothing to do with your cable, and a COM port error has nothing to do with your code.

Building a program for a different machine than the one you're working on is called **cross-compiling**.

## 2. Find the board

1. Plug the board in.
2. Right-click the Start button and open **Device Manager**.
3. Expand **Ports (COM & LPT)**. You should see something like `USB-SERIAL CH340 (COM5)` or `Arduino Uno (COM3)`.
4. Unplug it and plug it back in. The entry that disappears and returns is your board.

My port: `COM____`

**Nothing there?** Try another cable first, then another USB port. If it shows up under "Other devices" with a warning icon, you probably need the [CH340 driver](https://www.wch-ic.com/downloads/CH341SER_EXE.html), which many Arduino clones use.

## 3. Make the project

In VS Code, open the `phryktoria` folder. Click the PlatformIO icon on the left and, under Quick Access, open **PlatformIO Core CLI**. That gives you a terminal where the `pio` command works. From the repo's root folder:

```bash
git switch -c connor/week-01
mkdir projects\week-01-hello
pio project init --board uno -d projects/week-01-hello
```

If you have a Nano, use `--board nanoatmega328` instead.

Then use **File > Open Folder** to open `projects/week-01-hello` by itself. PlatformIO expects `platformio.ini` at the top of the open folder.

| Item | What it's for |
|---|---|
| `platformio.ini` | Project settings: which board, which framework, which options |
| `src/` | Your program. Every `.cpp` file in here gets compiled. |
| `include/` | Header files shared across your project |
| `lib/` | Libraries that belong only to this project |
| `test/` | Automated tests. We use these in Week 9. |
| `.pio/` | Build output. Safe to delete, and never committed. |

Open `platformio.ini` and add the last line:

```ini
[env:uno]
platform = atmelavr
board = uno
framework = arduino
monitor_speed = 115200
```

## 4. Write it, build it, flash it

Create `src/main.cpp`:

```cpp
#include <Arduino.h>

void setup() {
    Serial.begin(115200);
    Serial.println("Phryktoria is awake.");
}

void loop() {
    Serial.print("Uptime in seconds: ");
    Serial.println(millis() / 1000);
    delay(1000);
}
```

`setup()` runs once when the board powers up or resets. `loop()` then runs over and over until the power goes away. There's no `main()` here because the Arduino framework provides it and calls these two for you.

Now run these one at a time, reading the output of each:

| Command | Does |
|---|---|
| `pio run` | Compile and link |
| `pio run -t upload` | Compile and link if needed, then flash |
| `pio device monitor` | Show what the board is sending. `Ctrl+C` to quit. |

The checkmark, arrow and plug icons in VS Code's bottom bar do the same three things.

`pio run` also reports how much RAM and flash you've used. An Uno has 2 KB of RAM and 32 KB of flash, so those numbers will matter later.

## 5. Break it on purpose

For each one, **predict which step will fail** before you run it. Put it back afterward.

| Change | My prediction | What happened |
|---|---|---|
| Delete a semicolon | | |
| Rename `loop` to `looop` | | |
| Unplug the board, then upload | | |
| Set `monitor_speed` to `9600`, but leave the code alone | | |

The last one is sneaky: nothing reports an error. Why not?

## Assignment

1. Change the program so it prints your own startup message once, then a line every two seconds with a counter that goes up by one.
2. Add a `notes.md` to the project folder. In your own words, explain:
   - what `platformio.ini`, `src/` and `.pio/` are for
   - the difference between a compile error and a link error
   - why the baud rate appears in two places
3. Commit your work to the `connor/week-01` branch.

Stretch: print the uptime as minutes and seconds, like `2m 05s`.

## You're done when

- [ ] The serial monitor shows your message and a rising counter
- [ ] You can explain each file in the project without looking at the table
- [ ] Your work is committed

## If something goes wrong

| Symptom | Try |
|---|---|
| `pio` is not recognized | Use the PlatformIO Core CLI terminal, not a regular one |
| Access denied on the COM port | Something else has the port open. Close other serial monitors. |
| `programmer is not responding` | Check the board name in `platformio.ini`. Some Nano clones need `board = nanoatmega328new`, and others need `nanoatmega328`. |
| Garbage characters in the monitor | The baud rates don't match |
| Blank monitor | Press the reset button on the board |

## Next week

Types, control flow and bit operations, plus your first circuit in Tinkercad. Create a free [Tinkercad](https://www.tinkercad.com/circuits) account before then.
