---
title: "wormhall75"
github: "https://github.com/ericz8/wormhall75"
description: "a 75% mechanical keyboard with 8 kHz polling rate and hall effect switches. i'm building it because i want an ultra-low latency keyboard for gaming that also sounds good. i also want to learn more about magnetic sensing circuits and high speed data."
created_at: "2027-01-01"
total_time: "1h"
---

# January 1, 2027: Initial top-down design and chip selection
<!-- fabricate:entry 8792 -->

First, I started off designing the circuits for the keyboard. Most 75% mechanical keyboards have around 80 keys, so I have decided to go with an 81 key layout along with a rotary encoder knob. The next choice I made was for the microcontroller. After doing some research, I found that some hobbyists and some commercial products use the AT32F405RCT7. This is a good component choice since to support 8 kHz polling, we need a high speed USB port on the chip. This chip is also supported by libhmk, the open source firmware I will be modifying later on. The AT32F405RCT7, which I will refer to as the MCU now has 16 pins that are connected to the 12-bit ADC (analog to digital converter). The ADC is necessary  because the hall effect sensors output continuous voltages rather than discrete 1's and 0's. Since we have far more keys than we do inputs, we will make use of multiplexers. Muxes allow you to use n select bits to select between 2^n inputs to create a singular output. The smallest mux we can use is a 8-to-1 mux, since ceil(81/8) is equal to 11, but ceil(81/4) is 21, which is more than the number of ADC pins that we have. To read all 81 keys, we can use 3 pins from the MCU as common select lines for all 11 muxes, and counting from 0 to 7 in binary across those 3 pins will allow us to go through all the inputs of each mux. We want to use the smallest mux that we can because using bigger muxes means counting to a larger number, so more time during each full read of the keyboard. After looking at the TI website, I will be using the TMUX1208PWR because of its low resistance, which allows for quicker voltage settling and cleaner readings.

![](https://fabricate.hackclub-assets.com/2bf073c481b0e2bb1d0ab9a3f289f8c08490bab896d1cb8a301bfb0eaebf529b/image-png/Screenshot%202027-01-01%20143036.png)

**Total time spent: 1h**
