# evdev-input-logger

## Overview
A lightweight, low-level C++ utility designed to capture and log keystrokes directly from the Linux kernel. By interfacing with the Linux `evdev` (event device) subsystem, this tool reads raw hardware input signals and translates them into human-readable characters in real-time.

This project serves as an excellent Proof of Concept (PoC) for understanding low-level system interactions, file I/O operations, and Linux device management.

## How It Works

1. **Device Interfacing:** 
   The Linux kernel treats all input devices (keyboards, mice, etc.) as character devices located in `/dev/input/`. This program targets a specific event file (e.g., `event3`), opening it in read-only mode to capture raw input streams.

2. **Event Parsing Loop:** 
   The core of the application relies on an infinite loop that reads `input_event` structures directly from the file descriptor. It filters out non-key events and focuses solely on `EV_KEY` events with a value of `1` (indicating a key press).

3. **Key Mapping:** 
   Raw Linux kernel keycodes (e.g., `KEY_A`, `KEY_ENTER`) are mapped to their corresponding string representations using a standard `std::map`.

4. **Persistent Logging:** 
   Translated keystrokes are immediately written and flushed to an output file (`file.txt`), ensuring that no data is lost in the memory buffer during execution.

## Prerequisites

- **Operating System:** Linux
- **Compiler:** `g++` or any standard C++11 compiler
- **Privileges:** `root` access (Execution requires `sudo` as standard users do not have read permissions for `/dev/input/*` devices).

## Usage

1. **Identify the Keyboard Device:**
   Before running the program, ensure that `/dev/input/event3` is the correct event file for your keyboard. You can verify your input devices by checking:
   ```bash
   cat /proc/bus/input/devices
   ```
   *(Update the `dev` variable in the source code if your keyboard maps to a different event number).*

2. **Compile the Code:**
   ```bash
   g++ -o keylogger main.cpp
   ```

3. **Run the Executable:**
   ```bash
   sudo ./keylogger
   ```
   *Note: The program runs in an infinite loop and logs continuously. Terminate the process using `Ctrl+C`.*

## Disclaimer
**For Educational and Security Research Purposes Only.** 
This tool is intended for learning about system-level programming and kernel interfaces. Do not deploy this software on systems where you do not have explicit authorization.
