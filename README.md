# UF5 MIDI for Windows 10/11

Unofficial driver for CME UF keyboards (USB ID `7104:2202`) on 64-bit Windows. It replaces Central Music Co.'s driver from 2005, which 64-bit Windows cannot load.

> **Status (2026-12-26):** tried with a real UF5 on 64-bit Windows. Notes, controllers and transport buttons are received. MIDI out, 32-bit programs and reconnecting the cable while playing have only been tested against a simulated keyboard. The automatic WinUSB step in installer 2.1 has not yet been run on a real PC.

## Install

1. Switch on the keyboard, connect the USB cable and close all music software.
2. Run `uf5setup.exe` and choose **1 (Install)**. It requires administrator rights.
3. Choose **2 (Test)** and play a few notes.
4. Start your music software and select `UF MIDI IN` and `UF MIDI OUT`.

`uf5midi64.dll` and `uf5midi32.dll` must be in the same folder as `uf5setup.exe`.

### If the WinUSB step fails

Select the driver by hand:

1. Open Device Manager, right-click the keyboard and choose **Update driver**.
2. Choose to browse the computer, then to pick from a list.
3. Select **Universal Serial Bus devices**, then **WinUsb Device**.
4. Run `uf5setup.exe` and choose **1 (Install)** again.

## Menu

| Choice | Function |
|---|---|
| 1 | Install |
| 2 | Test: shows what is played |
| 3 | Diagnostics: shows USB information and raw data for 20 seconds |
| 4 | Change what the transport buttons send |
| 5 | Uninstall |
| 0 | Exit |

The same functions from the command line:

```
uf5setup install
uf5setup test
uf5setup diag [seconds]
uf5setup uninstall
```

Everything printed is also saved to `uf5-log.txt` in the program's folder.

## Transport buttons

By default the keyboard's own MIDI messages are passed on. Menu choice 4 switches to the old driver's conversion:

| Keyboard sends | Old behaviour |
|---|---|
| MMC record (`F0 7F 00 06 06 F7` or `F0 7F 00 06 07 F7`) | CC 114 |
| Song Position 0 | CC 115 |
| Song Position backwards | CC 116 |
| Song Position forwards | CC 117 |
| Stop (`FC`) | CC 118 |
| Start (`FA`) | CC 119 |
| Master volume (SysEx) | CC 39 |

Reopen the MIDI port in your music software after switching.

## Limitations

- Only x64 Windows 10/11 is supported, not ARM.
- One program at a time can use the keyboard.
- The keyboard should be on when the music software starts.
- After changing USB port, run Install again.
- The files are not code signed. Windows may warn, and Smart App Control may block them.
- The ports are only visible to programs that use the classic Windows MIDI interface (WinMM).

## Troubleshooting

| Problem | Try |
|---|---|
| The keyboard is not found | Check the power and USB cable, and try another port |
| `UF MIDI IN` is missing in the music software | Restart the software with the keyboard on |
| The port cannot be opened | Close other programs that use the keyboard |
| Every note arrives on two channels | Check the keyboard's layer (dual) settings |
| No notes arrive | Run Diagnostics, play meanwhile and read `uf5-log.txt` |

## How it works

```
Keyboard --USB--> winusb.sys (part of Windows) --> uf5midi.dll --> music software
```

| Then | Now |
|---|---|
| `mdusb.sys`, 32-bit kernel driver | `winusb.sys`, signed by Microsoft |
| `hxdll.dll`, 32-bit | `uf5midi.dll`, 64-bit and 32-bit |

The installer:

- Binds the keyboard to `winusb.sys`.
- Copies `uf5midi.dll` to `System32` and `SysWOW64`.
- Adds a free value (`midi1` to `midi9`) under `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Drivers32`, for both 64-bit and 32-bit programs.

Menu choice 4 is stored as `TransportAsCC` under `HKLM\SOFTWARE\UF5MIDI`.

### Protocol

Derived by analysing the old driver:

- **In:** pipe 2, 4-byte USB-MIDI events. SysEx is sent in one piece prefixed with `0F`, for example `0F F0 ... F7`.
- **Out:** pipe 3, plain MIDI bytes without a USB-MIDI header, at most 64 bytes per transfer.
- According to a Linux patch for the UF6, the keyboard sends empty packets when idle. The driver therefore limits how often it reads.

## Build from source

The source code is in `source.zip`. It is built with mingw-w64 on Linux:

```sh
sudo apt install mingw-w64
sh build.sh
```

The result ends up in `build/`.

| File | Contents |
|---|---|
| `src/uf5proto.c` | The MIDI protocol, with no Windows dependencies |
| `src/uf5usb.c` | USB through WinUSB |
| `src/uf5midi.c` | The MIDI driver |
| `src/uf5setup.c` | Installation, test and diagnostics |
| `test/` | Simulated keyboard and test program |

## Changes

- **2.1:** English user interface. The installer now also recognises the WinUsb entry when Windows lists it without a hardware ID. The driver DLLs are unchanged.
- **2.0:** first version.

## Uninstall

Run `uf5setup.exe` with the keyboard connected and choose **5**.
