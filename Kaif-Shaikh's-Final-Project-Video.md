Overview

This page provides an overview of Kaif Shaikh’s contributions to the AESD Final Project.
Our project implements a custom Ethernet driver (MNET) that transmits BME280 temperature data from Raspberry Pi-A to Raspberry Pi-B using a fully custom kernel-space pipeline, along with an LCD display on the receiver side.

My contributions include:

* Developing and debugging the BME280 I²C kernel driver

* Integrating the driver into Buildroot as a custom package

* Designing the full S98 init script to initialize I2C, mount debugfs, load MNET + BME drivers, and run the LCD program

* Ensuring stable end-to-end flow: Sensor → Pi-A → MNET driver → Ethernet → Pi-B → LCD

Video Outline
Video Link: <TODO: Insert Drive or YouTube Link>

The video demonstrates:

1. System Setup & Working

Raspberry Pi-A with BME280 connected on I²C

Raspberry Pi-B with I²C LCD connected

Both Pis booted with our custom Buildroot image

2. BME280 Driver ans S98 Code explaination

Challenges
My most difficult challenge when implementing this project were:

BME280 Probe Failing During Boot

* Driver loaded manually after boot (modprobe bme280_driver) worked

But failed during S98 auto-load because I²C bus was not initialized yet

Fixed by:

Loading i2c-dev and i2c_bcm2835 and waitinf for I2C bus to be ready before probing the custom Bme280 Driver

Adding retry and detection logic in S98

debugfs Not Mounted → MNET Temp File Missing

MNET driver exposes data at /sys/kernel/debug/mnet/temp_mdegc

LCD program couldn’t read it

Root cause: debugfs was not mounted early at boot

Fixed by mounting debugfs in S98 every boot
...
Lessons Learned
The most important topics I learned from this project were:
Driver Initialization Order Matters

The BME280 driver failed to probe during boot even though it worked manually.
This taught me that kernel modules depending on hardware buses must only load after the bus is initialized.
Fixing the order in the S98 script was a key takeaway.

Using dmesg, custom dev_info() logs, and debugfs entries helped trace:

Probe sequence

I²C failures

MNET RX handler events
...