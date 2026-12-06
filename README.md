# Morse Code Communicator

Embedded C project for the Computer Systems course at the University of Oulu (autumn 2025), made as a pair project. It runs on a Raspberry Pi Pico with the course's sensor board and uses FreeRTOS. The idea is to send and receive Morse code between the device and a computer.

## What it does

**Input from the device**
- The ICM-42670 motion sensor reads the board's movement: up is a dot (`.`), down is a dash (`-`).
- Each symbol is saved in a buffer, so you can build up a message.

**Receiving from the computer**
- The computer sends a Morse message over a USB serial connection (TinyUSB CDC).
- The device replies `OK`, shows "message from workstation" on the display, and blinks the message on the LED.

The logic is split into two simple state machines: one for reading input (waiting / writing to memory) and one for receiving messages (idle / processing).

## Built with

- C
- FreeRTOS (tasks and `vTaskDelay` timing)
- Raspberry Pi Pico SDK
- TinyUSB for the USB serial connection
- The course's hat SDK (`tkjhat`) for the display, LED and sensor

## Status

This repo has an unfinished version of the code, and it doesn't compile. The actual project code is fully working.
Issues with this version:

- There are two `main()` functions that still need to be merged into one.
- The display/LED task is written but not started with `xTaskCreate`.
- Dots, dashes and gaps all use the same 100 ms timing, so they can't be told apart yet.

## Authors

- Arda Önal
- Iivari Oikarinen
