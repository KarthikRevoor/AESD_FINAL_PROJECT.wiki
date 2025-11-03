# mnet — Two-Raspberry-Pi Ethernet Driver Demo (Sensor → SPI LCD)

**Status:** Proposal / Pre-implementation (Sprint 0) • **Goal:** Build a minimal Linux **Ethernet driver** (`mnet0`) on two Raspberry Pis. Send **real sensor** data from **Pi-A** to **Pi-B** **over `mnet0` only**, and show it on an **SPI LCD** (plus optional actuator).

## 1. Project Overview
- Two RPis connected via **Ethernet** run a custom kernel driver that registers **`mnet0`**.
- Driver implements **net_device**, **TX/RX with NAPI**, and basic **ethtool** stats.
- **Pi-A** reads a real sensor (e.g., **BME280**) and sends packets bound to `mnet0`.
- **Pi-B** receives via NAPI, parses payload, updates **SPI LCD**, and can toggle an **LED/buzzer** on thresholds.

### Diagram
<img width="490" height="865" alt="image" src="https://github.com/user-attachments/assets/2d73ca04-9119-4d62-99ff-e910af82a5c9" />

2 . Target Build System

Buildroot (headless)

External tree with board configuration, rootfs overlay, and post-build/image scripts.

Reproducible image for Raspberry Pi 3B⁺ / 4B targets.
