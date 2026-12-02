# Impact of Packet Size on Network Transmission Efficiency

A practical networking project that studies how different packet sizes affect network transmission performance using **Linux Network Namespaces, iPerf3, and Wireshark**.

**Team Members:** 
2520030019 - V. Navadeep
2520030063 - K. Shankar
2520030522 - Sai Chandu

## 1. Project Overview

When data is transmitted over a computer network, it is divided into smaller units called packets. The size of these packets can influence network performance.

Small packets may increase protocol header overhead, while very large packets may exceed the supported Maximum Transmission Unit (MTU), potentially causing fragmentation or transmission problems.

This project creates a controlled virtual network, sends traffic using different packet sizes, captures packets, and compares network performance.

## 2. Problem Statement

The size of packets used during data transmission can affect network performance, including throughput, delay, and packet loss. Very small packets may create additional protocol overhead, while oversized packets may exceed the network MTU and lead to fragmentation or other transmission problems.

This project experimentally investigates the effect of packet size by comparing network performance under different packet-size conditions.

## 3. Objectives

- Study how different packet sizes affect network transmission efficiency.
- Create a virtual network using Linux Network Namespaces.
- Generate network traffic using iPerf3 with different packet sizes.
- Capture and analyse transmitted packets using Wireshark.
- Measure and compare throughput, delay (RTT), and packet loss.
- Identify a suitable packet size for the tested network conditions.

## 4. Proposed Methodology

1. **Network Setup:** Create two Linux Network Namespaces to represent communicating devices.
2. **IP Configuration:** Assign IP addresses and configure network interfaces and routes.
3. **Connectivity Testing:** Use ping to verify communication between the virtual devices.
4. **Traffic Generation:** Use iPerf3 to generate network traffic with different packet sizes.
5. **Packet Capture:** Use Wireshark to capture and analyse transmitted packets.
6. **Performance Measurement:** Measure throughput, RTT and packet loss.
7. **Result Comparison:** Compare the collected measurements to understand the impact of packet size.
8. **Recommendation:** Identify a suitable packet size based on the experimental results.

## 5. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Ubuntu / Linux | Operating environment for network configuration and testing |
| Linux Network Namespaces | Creates isolated virtual network environments |
| Virtual Ethernet (veth) pairs | Connects virtual network devices |
| iPerf3 | Generates traffic and measures network performance |
| Wireshark | Captures and analyses network packets |
| Python (Optional) | Organises results and creates comparison graphs |
| Windows PC | Host computer used to run the required environment |


**Project Title:** Impact of Packet Size on Network Transmission Efficiency

**Course:** Computer Networks and Network Programming (CNNP)

