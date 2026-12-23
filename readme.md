# FreeRTOS LED blink example demo for the Terasic DE10-Nano development board

## Overview

A C standalone program demonstrating FreeRTOS tasks that reads an input key and blink a LED using the GPIO controller of the processor system (HPS) on the DE10-Nano development board.

The program starts with the LED blinking, holding the input key stops the blinking but keeps the LED on, releasing the key resumes the blinking.  Both are wired to the processing side and labelled as HPS_KEY and HPS_LED within the DE10-Nano user manual.

## Guide

You can find the guide on my website:
[https://truhy.co.uk](https://truhy.co.uk)

## License

This project contains various open source licences.  My original code is mostly at the root level which is licensed under the terms of the MIT license, but this project includes Third-party components (e.g. CMSIS, FreeRTOS, etc) which I try to keep them within their own folder to separate their license.
