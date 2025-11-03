# mnet — Two-Raspberry-Pi Ethernet Driver Demo (Sensor → SPI LCD)

**Status:** Proposal / Pre-implementation (Sprint 0) • **Goal:** Build a minimal Linux **Ethernet driver** (`mnet0`) on two Raspberry Pis. Send **real sensor** data from **Pi-A** to **Pi-B** **over `mnet0` only**, and show it on an **SPI LCD** (plus optional actuator).

## 1. Project Overview
- Two RPis connected via **Ethernet** run a custom kernel driver that registers **`mnet0`**.
- Driver implements **net_device**, **TX/RX with NAPI**, and basic **ethtool** stats.
- **Pi-A** reads a real sensor (e.g., **BME280**) and sends packets bound to `mnet0`.
- **Pi-B** receives via NAPI, parses payload, updates **SPI LCD**, and can toggle an **LED/buzzer** on thresholds.

### Diagram
<img width="490" height="865" alt="image" src="https://github.com/user-attachments/assets/2d73ca04-9119-4d62-99ff-e910af82a5c9" />
<html><body>
<!--StartFragment--><h2 data-start="1477" data-end="1503">2 . Target Build System</h2>
<p data-start="1504" data-end="1530"><strong data-start="1504" data-end="1528">Buildroot (headless)</strong></p>
<ul data-start="1531" data-end="1678">
<li data-start="1531" data-end="1620">
<p data-start="1533" data-end="1620">External tree with board configuration, rootfs overlay, and post-build/image scripts.</p>
</li>
<li data-start="1621" data-end="1678">
<p data-start="1623" data-end="1678">Reproducible image for Raspberry Pi 3B⁺ / 4B targets.</p>
</li>
</ul>
<hr data-start="1680" data-end="1683">
<h2 data-start="1685" data-end="1709">3 . Hardware Platform</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Component | Description
-- | --
Raspberry Pi | 2 units – Pi-A (sender) & Pi-B (receiver)
Sensor | BME280 (I²C or SPI) on Pi-A
Display | SPI LCD (uses /dev/spidev*) on Pi-B
Actuator | LED / Buzzer on GPIO (Pi-B, optional)
Network | Cat5e/6 Ethernet cable direct or via switch

<html><body>
<!--StartFragment--><h2 data-start="2038" data-end="2080"> . Open-Source Projects Used (planned)</h2>
<ul data-start="2081" data-end="2362">
<li data-start="2081" data-end="2124">
<p data-start="2083" data-end="2124"><strong data-start="2083" data-end="2095">libgpiod</strong> – user-space GPIO handling</p>
</li>
<li data-start="2125" data-end="2185">
<p data-start="2127" data-end="2185"><strong data-start="2127" data-end="2137">bme280</strong> user-space library (or direct I²C/SPI access)</p>
</li>
<li data-start="2186" data-end="2242">
<p data-start="2188" data-end="2242"><strong data-start="2188" data-end="2206">SPI LCD helper</strong> – framebuffer or spidev interface</p>
</li>
<li data-start="2243" data-end="2301">
<p data-start="2245" data-end="2301"><strong data-start="2245" data-end="2256">busybox</strong>, <strong data-start="2258" data-end="2270">iproute2</strong>, optional <strong data-start="2281" data-end="2293">dropbear</strong> (SSH)</p>
</li>
<li data-start="2302" data-end="2362">
<p data-start="2304" data-end="2362"><em data-start="2304" data-end="2362">(Custom kernel module <code data-start="2327" data-end="2334">mnet0</code> implemented from scratch.)</em></p>
</li>
</ul>
<hr data-start="2364" data-end="2367">
<h2 data-start="2369" data-end="2411">5 . Previously Discussed Course Content</h2>
<ul data-start="2412" data-end="2549">
<li data-start="2412" data-end="2476">
<p data-start="2414" data-end="2476">Linux kernel modules, <code data-start="2436" data-end="2448">net_device</code>, <strong data-start="2450" data-end="2458">NAPI</strong>, SKB management</p>
</li>
<li data-start="2477" data-end="2549">
<p data-start="2479" data-end="2549">Buildroot external tree setup, rootfs overlays, init/system services</p>
</li>
</ul>
<hr data-start="2551" data-end="2554">
<h2 data-start="2556" data-end="2574">6 . New Content</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Category | Item
-- | --
Topics extended | Implementing mnet0 with NAPI RX, ethtool stats, checksum / sequence tracking
Brand-new topics | SPI LCD rendering via spidev, custom EtherType payload format, two-Pi network demo using only mnet0

</div></div><!--EndFragment-->
</body>
</html>

</div></div><!--EndFragment-->
</body>
</html>
