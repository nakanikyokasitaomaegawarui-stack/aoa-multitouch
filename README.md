# aoa_touch v2.5 - AOA 2.0 Multi-Touch HID Sender

Sends touch events defined in a CSV file to an Android device over USB using the AOA 2.0 HID protocol. Supports up to 10 simultaneous fingers, loops the CSV indefinitely, and achieves 1 ms timing precision.

---

## Repository structure

```
aoa_touch/
├── aoa_touch.c          <- Main source (v2.5)
├── getevent2csv.c       <- Touch recorder / CSV converter
├── input.csv            <- Sample touch input (edit freely)
├── record.bat           <- One-click Wi-Fi ADB recorder for Windows
├── README.md            <- This file
├── .vscode/
│   ├── tasks.json       <- VSCode build tasks (Ctrl+Shift+B)
│   └── c_cpp_properties.json  <- IntelliSense configuration
└── libusb/              <- Must be placed manually (see setup below)
    ├── include/
    │   └── libusb-1.0/
    │       └── libusb.h
    └── MinGW64/
        └── static/
            └── libusb-1.0.a
```

---

## One-time setup (3 steps)

### Step 1: Place the libusb static library

1. Open https://github.com/libusb/libusb/releases
2. Download the latest `libusb-1.0.xx-binaries.7z` and extract it
3. Copy these two files into the project folder:

   | Source (inside extracted archive) | Destination |
   |---|---|
   | `include/libusb-1.0/libusb.h` | `libusb/include/libusb-1.0/libusb.h` |
   | `MinGW64/static/libusb-1.0.a` | `libusb/MinGW64/static/libusb-1.0.a` |

### Step 2: Switch the driver with Zadig (once only)

1. Download and launch Zadig from https://zadig.akeo.ie/
2. Connect your Android device via USB
3. In Zadig: **Options → List All Devices** (check this)
4. Select your device from the dropdown
5. Set the driver to **WinUSB** and click **Replace Driver**

> **Note:** To use ADB again afterwards, re-run Zadig and switch back to **Android ADB Interface**.

### Step 3: Verify the compiler path in c_cpp_properties.json

Open `.vscode/c_cpp_properties.json` and confirm that `compilerPath` points to your actual `gcc.exe`.

- MSYS2 default: `C:/msys64/mingw64/bin/gcc.exe`
- To find yours: run `where gcc` in a command prompt

---

## Build

### VSCode

Press `Ctrl+Shift+B` and select **Build aoa_touch (static, no DLL)**.

Output: `aoa_touch.exe` (no DLL required, fully self-contained)

For a debug build, run the **Build aoa_touch (Debug)** task.

### Command line

```sh
# aoa_touch
gcc -O2 -Wall -Wextra -o aoa_touch.exe aoa_touch.c \
    -I./libusb/include/libusb-1.0 \
    -L./libusb/MinGW64/static \
    -lusb-1.0 -lwinmm -lsetupapi -lole32 -luuid \
    -static-libgcc

# getevent2csv
gcc -O2 -Wall -o getevent2csv.exe getevent2csv.c -lm
```

---

## Usage

### Replay a CSV

```sh
aoa_touch.exe input.csv
```

Press **Ctrl+C** to stop. The HID device is cleanly unregistered on exit.

### Record touch input from a phone and replay it

```sh
# 1. Connect via Wi-Fi ADB
adb connect 192.168.x.x:port

# 2. Find the touch input device
adb shell getevent -pl | grep -B5 ABS_MT_POSITION

# 3. Record (operate the phone, then Ctrl+C)
adb shell getevent -lt /dev/input/eventX > raw.txt

# 4. Convert
getevent2csv.exe raw.txt output.csv

# 5. Replay
aoa_touch.exe output.csv
```

Or use **record.bat** for a guided one-click recording workflow:

```sh
record.bat 192.168.x.x
```

---

## CSV format

```
finger_id, state, X, Y, wait_ms
```

| Field | Range | Description |
|---|---|---|
| finger_id | 0-9 | Finger index (0 = first finger, 9 = tenth) |
| state | 0 or 1 | 1 = touch / move, 0 = release |
| X | 0-1440 | Horizontal position (left=0, right=1440) |
| Y | 0-3200 | Vertical position (top=0, bottom=3200) |
| wait_ms | >= 0 | 0 = buffer only (do not send yet); >= 1 = send all buffered data then wait |

Lines starting with `#` are comments and are ignored. UTF-8 BOM is handled automatically.

### How buffering works

- `wait_ms = 0` — Store this finger's state in memory. Do **not** send yet.
- `wait_ms >= 1` — Pack all buffered finger states into a single 62-byte HID report, send it, then wait the specified number of milliseconds.

This lets you move multiple fingers in perfect sync: buffer each finger with `wait_ms=0`, then trigger the send on the last one.

### Examples

**Single tap**
```csv
0, 1, 720, 1600, 100    # finger 0 down at (720, 1600), wait 100 ms
0, 0, 720, 1600, 50     # finger 0 up, wait 50 ms
```

**Two-finger simultaneous touch**
```csv
0, 1, 400, 1600, 0      # buffer finger 0 (not sent yet)
1, 1, 1000, 1600, 200   # buffer finger 1, then send both -> wait 200 ms
```

**Swipe left to right**
```csv
0, 1, 200, 1600, 16
0, 1, 350, 1600, 16
0, 1, 500, 1600, 16
0, 1, 650, 1600, 16
0, 1, 800, 1600, 16
0, 0, 800, 1600, 50
```

---
---

## Adapting for other devices

The default coordinate range (X: 0-1440, Y: 0-3200) is configured for the POCO F6 Pro in portrait orientation. To use this with a different Android phone or tablet, you need to adjust three values.

### Step 1: Find your device's touch panel range
```sh
adb shell getevent -pl | grep -A5 ABS_MT_POSITION
```

Look for the `max` values of `ABS_MT_POSITION_X` and `ABS_MT_POSITION_Y`.

Example output:
```
ABS_MT_POSITION_X : value 0, min 0, max 143999, ...
ABS_MT_POSITION_Y : value 0, min 0, max 319999, ...
```

### Step 2: Find your device's screen resolution

Check Settings → About phone → Display resolution, or search your device model online.
For example, a 1440×3200 display means X max = 1440, Y max = 3200.

### Step 3: Update the source files

**`getevent2csv.c`** — change the default touch panel range:
```c
#define DEFAULT_TP_X    143999.0   // <- your ABS_MT_POSITION_X max
#define DEFAULT_TP_Y    319999.0   // <- your ABS_MT_POSITION_Y max
```

**`aoa_touch.c`** — change the HID descriptor and clamp to match your screen resolution:
```c
// X axis max (change 0x05A0 = 1440 to your screen width)
0x26,0xA0,0x05,    /*   Logical Max (1440 = 0x05A0)     */
0x46,0xA0,0x05,    /*   Physical Max (1440)             */

// Y axis max (change 0x0C80 = 3200 to your screen height)
0x26,0x80,0x0C,    /*   Logical Max (3200 = 0x0C80)     */
0x46,0x80,0x0C,    /*   Physical Max (3200)             */
```

Also update the clamp values in `csv_load()`:
```c
if (r.x > 1440) r.x = 1440;   // <- your screen width
if (r.y > 3200) r.y = 3200;   // <- your screen height
```

> **Tip:** To convert a decimal screen size to the two hex bytes used in the descriptor,
> for example 2400: `2400 = 0x0960`, so the bytes are `0x60, 0x09`.
> You can calculate this with: `python3 -c "v=2400; print(hex(v&0xFF), hex(v>>8))"`

---

## Intended use

This project was created for **personal automation and learning purposes**, such as:

- Automating repetitive taps in apps for testing or personal productivity
- Learning how AOA 2.0, USB HID, and the Linux Multi-Touch Protocol work
- Experimenting with input simulation as a base for your own projects

**Please use this responsibly.** Do not use this tool to automate actions that violate the terms of service of any app or service, to harm others, or for any illegal purpose. The author takes no responsibility for misuse.

---
## Specifications

| Item | Value |
|---|---|
| AOA protocol | AOA 2.0 (HID mode, no ACCESSORY_START) |
| HID device type | Digitizer / Touch Screen |
| Max simultaneous touches | 10 |
| Coordinate range | X: 0-1440 / Y: 0-3200 |
| Input Report ID | 1 |
| Input Report size | 62 bytes fixed |
| Feature Report ID | 2 (Contact Count Maximum = 10) |
| Per-finger data | 6 bytes (TipSwitch + InRange + Pad + ContactID + X + Y) |
| Timer precision | 1 ms (QueryPerformanceCounter + timeBeginPeriod(1)) |
| Sleep strategy | Hybrid: Sleep(1) + busy-spin for last 2 ms |
| USB library | libusb-1.0 (statically linked, no DLL) |
| USB send timeout | 1000 ms |
| Send retries | Up to 3 (retry interval: 5 ms) |
| Consecutive error limit | 50 (auto-stop on exceed) |
| CSV row limit | 100,000 |
| Loop behavior | Restarts from the beginning after reaching the end of the CSV |
| Safe exit | Ctrl+C -> HID unregister -> clean exit |

---

## Changelog

### v2.5

**Bug fixes**
- **HID report size mismatch (critical):** Was 52 bytes; corrected to 62 bytes. The old value was 10 bytes short, causing all touch reports to be malformed.
- **Missing Contact Count Maximum Feature Report:** Required by the HID multitouch spec. Without it, Android may treat all touches as single-touch.
- **Missing In Range bit:** Added for Android InputReader compatibility.
- **Last CSV row not sent when wait_ms=0:** End-of-CSV flush now always fires.
- **Ctrl+C left HID registered:** Signal handler now ensures HID unregistration.
- **Buffer overrun on two-pass CSV mismatch:** Fixed boundary check.
- **UTF-8 BOM not handled:** CSV files saved from Excel now load correctly.
- **X coordinate max was 1400 in HID descriptor but 1440 in CSV:** Corrected to 1440 in both the descriptor and the clamp, matching the actual screen width.
- **Finger state cleared at start of each loop iteration:** This caused taps to be dropped because finger state set in one iteration was wiped before being sent. State is now cleared only once before the loop begins, and a full-release report is sent at the end of each iteration instead.

**Improvements**
- USB send retry (up to 3 attempts) on transient errors
- Physical Min/Max and Unit added to HID descriptor (spec compliance)
- Auto-stop after 50 consecutive send failures
- CSV line numbers included in warning messages
- Loop and send statistics printed every 10 iterations
- ---

## Acknowledgements

This project was developed with the assistance of [Claude](https://claude.ai), an AI assistant made by Anthropic.
