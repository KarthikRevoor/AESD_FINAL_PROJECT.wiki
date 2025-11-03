# mnet — Two-Raspberry-Pi Ethernet Driver Demo (Sensor → SPI LCD)

**Status:** Proposal / Pre-implementation (Sprint 0) • **Goal:** Build a minimal Linux **Ethernet driver** (`mnet0`) on two Raspberry Pis. Send **real sensor** data from **Pi-A** to **Pi-B** **over `mnet0` only**, and show it on an **SPI LCD** (plus optional actuator).

## 1. Project Overview
- Two RPis connected via **Ethernet** run a custom kernel driver that registers **`mnet0`**.
- Driver implements **net_device**, **TX/RX with NAPI**, and basic **ethtool** stats.
- **Pi-A** reads a real sensor (e.g., **BME280**) and sends packets bound to `mnet0`.
- **Pi-B** receives via NAPI, parses payload, updates **SPI LCD**, and can toggle an **LED/buzzer** on thresholds.

### Diagram
```mermaid
graph LR
  subgraph Pi-A
    SA[Sensor (BME280)]
    UA[Sender App (UDP/raw on mnet0)]
    KA[Kernel Driver mnet0 (NAPI, SKBs)]
    MACA[Ethernet MAC/PHY (RJ45)]
  end
  LINK[Cat5e/6 Ethernet Cable]
  subgraph Pi-B
    MACB[Ethernet MAC/PHY (RJ45)]
    KB[Kernel Driver mnet0 (NAPI, SKBs)]
    UB[Receiver App (parse + logic)]
    LCD[SPI LCD (spidev)]
    ACT[Actuator (LED/Buzzer) - optional]
  end
  SA --> UA --> KA --> MACA --> LINK --> MACB --> KB --> UB --> LCD
  UB --> ACT
