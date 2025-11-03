# Two-Raspberry-Pi Ethernet Driver Demo (Sensor → SPI LCD) using mnet

**Status:** Proposal / Pre-implementation (Sprint 0)  
**Goal:** Build a minimal Linux **Ethernet driver** (`mnet0`) on two Raspberry Pis.  
Transmit **real sensor** data from **Pi-A** to **Pi-B** **over `mnet0` only**, and display it on an **SPI LCD** (plus optional actuator).

---

## 1. Project Overview
- Two RPis connected via **Ethernet** run a custom kernel driver that registers **`mnet0`**.  
- Driver implements **net_device**, **TX/RX with NAPI**, and basic **ethtool** stats.  
- **Pi-A** reads a real sensor (e.g., **BME280**) and sends packets bound to `mnet0`.  
- **Pi-B** receives via NAPI, parses payload, updates **SPI LCD**, and can toggle an **LED/buzzer** on thresholds.

### Diagram
<img width="490" height="865" alt="block diagram" src="https://github.com/user-attachments/assets/2d73ca04-9119-4d62-99ff-e910af82a5c9" />

---

## 2. Target Build System
**Buildroot (headless)**  
- External tree with board configuration, rootfs overlay, and post-build/image scripts.  
- Reproducible image for Raspberry Pi 3B⁺ / 4B targets.

---

## 3. Hardware Platform
| Component | Description |
|------------|-------------|
| **Raspberry Pi** | 2 units – Pi-A (sender) & Pi-B (receiver) |
| **Sensor** | BME280 (I²C or SPI) on Pi-A |
| **Display** | SPI LCD (uses `/dev/spidev*`) on Pi-B |
| **Actuator** | LED / Buzzer on GPIO (Pi-B, optional) |
| **Network** | Cat5e/6 Ethernet cable (direct or via switch) |

---

## 4. Open-Source Projects Used (planned)
- **libgpiod** – user-space GPIO handling  
- **bme280** user-space library (or direct I²C/SPI access)  
- **SPI LCD helper** – framebuffer or spidev interface  
- **busybox**, **iproute2**, optional **dropbear** (SSH)  
- *(Custom kernel module `mnet0` implemented from scratch.)*

---

## 5. Previously Discussed Course Content
- Linux kernel modules, `net_device`, **NAPI**, SKB management  
- Buildroot external tree setup, rootfs overlays, init/system services  

---

## 6. New Content
| Category | Item |
|-----------|------|
| **Topics extended** | Implementing `mnet0` with NAPI RX, ethtool stats, checksum / sequence tracking |
| **Brand-new topics** | SPI LCD rendering via spidev, custom EtherType payload format, two-Pi network demo using only `mnet0` |

---

## 7. Shared Material
No code reused from previous semesters.

---

## 8. Source Code Organization
| Repo | URL | Contents |
|------|-----|-----------|
| OS / Build | https://github.com/KarthikRevoor/br-mnet | Buildroot + external tree (`configs/`, `board/`, `overlay/`) |
| Kernel Driver | https://github.com/KarthikRevoor/mnet-driver | `mnet0` out-of-tree module (`net_device`, NAPI, ethtool) |
| Applications | https://github.com/KarthikRevoor/mnet-apps | Sender (BME280) + Receiver (SPI LCD + actuator) |

---

## 9. Group Overview
| Team Member | Role |
|--------------|------|
| **Karthik Revoor** | Kernel driver, NAPI, SPI LCD integration |
| **Kaif Shahid Shaikh** | Buildroot integration, device-tree overlays, application layer (sensor + actuator) |

---

## 10. Schedule Page
Project timeline and sprint boards:  
**[Project Schedule — GitHub Projects](https://github.com/users/KarthikRevoor/projects/3)**

- **Sprint 1:** Buildroot repo + bootable image (headless)  
- **Sprint 2:** Driver skeleton + Buildroot packaging / autoload  
- **Sprint 3:** Apps + NAPI RX + end-to-end demo over `mnet0`

---

## 11. Demo Video (Planned)
- **End-to-end demo:** Pi-A sensor change → Ethernet → Pi-B SPI LCD update (+ actuator) — *To be added*  
- **Driver stats & capture:** `ethtool -S mnet0` and `tcpdump -i mnet0` PCAP logs — *To be added*

---

**Prepared by:**  
**Karthik Revoor** & **Kaif Shahid Shaikh** — November 2025
