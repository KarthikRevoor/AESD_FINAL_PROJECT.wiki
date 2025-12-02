# Kaif Shaikh – Final Project Video

## Overview

This page provides an overview of **Kaif Shaikh’s contributions** to the AESD Final Project.

Our project implements a **custom Ethernet driver (MNET)** that transmits **BME280 temperature data** from Raspberry Pi-A to Raspberry Pi-B using a fully custom kernel-space pipeline, along with an LCD display on the receiver side.

### My Contributions
- Developing and debugging the **BME280 I²C kernel driver**
- Integrating the driver into **Buildroot** as a custom package
- Designing the complete **S98 init script** to:
  - Initialize the I²C bus  
  - Mount debugfs  
  - Load MNET + BME280 kernel modules  
  - Start the LCD program on Pi-B  
- Ensuring end-to-end communication flow:  
  **Sensor → Pi-A → MNET → Ethernet → Pi-B → LCD**

---

## Video Outline

**Video Link:** https://drive.google.com/file/d/127f-4LxbNV2-elIdA8K2QFg2t7tIgwcH/view?usp=sharing

The video demonstrates:

### System Setup & Working
- Raspberry Pi-A with **BME280** on I²C  
- Raspberry Pi-B with **I²C LCD**  
- Both Pis running our **custom Buildroot image**  
- Automatic module loading through the **S98 startup script**

### BME280 Driver & S98 Script Explanation
- How the BME280 probe sequence works  
- Why the driver needs the I²C bus to be ready  
- How the S98 script loads all modules in the correct order  
- How debugfs is mounted and used by the MNET driver  

---

## Challenges

### **1. BME280 Probe Failing During Boot**
- Driver loaded fine manually (`modprobe bme280_driver`)
- But failed during S98 auto-load because the **I²C bus was not initialized yet**

**Fix:**  
- Load `i2c-dev` and `i2c_bcm2835` first  
- Add a delay + bus-ready check before probing the BME280 driver  
- Add retry logic inside the S98 script  

---

### **2. debugfs Not Mounted → MNET Temp File Missing**
- MNET exposes temperature at:  
  `/sys/kernel/debug/mnet/temp_mdegc`
- LCD program could not read the value because **debugfs was not mounted**

**Fix:**  
- Mount debugfs in S98 early during boot  
- Validate mount using `/proc/mounts`

---

## Lessons Learned

### **Driver Initialization Order Matters**
The BME280 driver worked manually but failed at boot.  
I learned that **kernel drivers must load only after the hardware bus is ready**, and the S98 script must enforce that order.

### **Kernel Debugging Tools Are Critical**
Using:
- `dmesg`
- `dev_info()` logs
- debugfs entries

helped trace probe failures, I²C issues, and MNET RX handler events.  
This taught me how important kernel-space debugging tools are in real embedded Linux development.

