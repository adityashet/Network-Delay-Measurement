# 📡 Network Delay Measurement Tool (SDN-Based)

## 📌 Overview

This project implements a **Network Delay Measurement Tool** using
**Software-Defined Networking (SDN)**. It leverages the **POX
Controller** and **Mininet** to measure and analyze **latency (RTT)**
between hosts in a network.

------------------------------------------------------------------------

## 🎯 Objectives

-   Measure latency between hosts in an SDN environment\
-   Use controller-based ICMP probing for RTT calculation\
-   Build a **dynamic latency matrix** for all host pairs\
-   Compute statistics: **min, avg, max, standard deviation**

------------------------------------------------------------------------

## 🏗️ Architecture

-   POX Controller\
-   OpenFlow Switch (OVS)\
-   Mininet\
-   ICMP Probes\
-   Latency Matrix

------------------------------------------------------------------------

## 🌐 Mininet Topology

-   1 Switch: s1\
-   4 Hosts: h1, h2, h3, h4\
-   Star topology

------------------------------------------------------------------------

## ⚙️ How It Works

1.  Controller connects to switch\
2.  Installs table-miss rule\
3.  Sends ICMP probes\
4.  Computes RTT\
5.  Updates latency matrix

------------------------------------------------------------------------

## 📂 Project Structure

delay_measure.py\
topology.py\
screenshots/\
README.md

------------------------------------------------------------------------

## ▶️ How to Run

``` bash
cd ~/pox
python pox.py log.level --DEBUG delay_measure
```

``` bash
sudo python topology.py
```

------------------------------------------------------------------------

## 👨‍💻 Author

Ayush U Gaikwad\
SRN: PES2UG24AM036
