Overview
This page provide's an overview of Karthik R contribution to the AESD Final Project

Video Outline
See [video](https://drive.google.com/file/d/1UihBrXmEBcdWekl43LL0ZBSmB-mYePd8/view?usp=sharing)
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

### MNET and LCD Driver
- The implementation of the virtual network driver mnet0 over the NIC. 
- Linking the eth0 and mnet0.  
- Building and receiving packets with custom ethernet headers.
- Using NAPI protocol which uses interrupt based techniques instead of polling.
- User space LCD program calling ioctl to display the temp values from the kernel space.

---

## Challenges

### **1. BME280 Probe Failing During Boot**
- Packet building. Struggled a bit when developing the tx packets inducing thee headers and payload, source and dest mac.
- Implementation of e-ink display with SPI. Running a python script for an LCD with multiple dependencies in the buildroot image and debugging it.
- Implementing the driver and the verification, using wire shark, manual pinging etc. Easy stuff but lot of commands to type.

**Fix:**  
- First thought was removing the header, but then realized. The skb was overwriting the buffer without the sent values. So just rearranged the statements. 
- Tried probing the SPI lines and all the reset lines to see whether they were working. Finally changed to a simple I2C based display.  
- Building a skeleton driver, then try loopback without the LAN cable then start using LAN and looking at Wireshark. Then comes PiA and Pi B

---

## Lessons Learned

### **Starting to write a driver**
Quickly realized reaching for the moon is impossible. Should start building the stairs.
If a driver is being built. Start from the very basic and then build on top of it. Which makes it interesting and easier.

### **SPI dev tools**
helped trace probe failures, SPI issues.  
This taught me how important kernel-space debugging tools are in real embedded Linux development.

### **Clean repo and buildroot management**
Realized the importance of having multiple repos for multiple functionalities and the way to combine them. This entire environment makes the developers hop in change and contribute to the project in a very seamless manner.