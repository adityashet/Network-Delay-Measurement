📡 Network Delay Measurement Tool (SDN-Based)
📌 Overview

This project implements a Network Delay Measurement Tool using Software-Defined Networking (SDN). It leverages the POX Controller and Mininet to measure and analyze latency (RTT) between hosts in a network.

Unlike traditional tools, this system provides a centralized and real-time view of network delay using SDN principles.

🎯 Objectives
Measure latency between hosts in an SDN environment
Use controller-based ICMP probing for RTT calculation
Build a dynamic latency matrix for all host pairs
Compute statistics: min, avg, max, standard deviation
Ensure network integrity using pingall and flow verification
🏗️ Architecture
🔹 Components
POX Controller – Handles probe generation and RTT computation
OpenFlow Switch (OVS) – Forwards packets to controller
Mininet – Simulates hosts and network topology
ICMP Probes – Used for delay measurement
Latency Matrix – Stores RTT values between hosts
🌐 Mininet Topology
1 Switch: s1
4 Hosts: h1, h2, h3, h4
Star topology (all hosts connected to switch)
🔗 Link Characteristics
Link	Delay	Bandwidth	Loss	Type
h1–s1	5 ms	100 Mbps	0%	Normal
h2–s1	10 ms	100 Mbps	0%	Normal
h3–s1	80 ms	10 Mbps	5%	Congested
h4–s1	Variable	100 Mbps	0%	Dynamic
⚙️ How It Works
Controller connects to switch
Installs table-miss flow rule
Periodically sends ICMP probes
Receives replies via packet_in
Computes RTT using timestamps
Updates latency matrix
📊 Features
✅ Centralized delay measurement
✅ Real-time RTT calculation
✅ Rolling statistics (window size = 20)
✅ Dynamic host discovery
✅ Full latency matrix generation
✅ Zero packet loss verification
📈 Performance Metrics
Average RTT: ~2.1 ms
Packet Loss: 0%
Probe Interval: 5–6 seconds
Samples per pair: 20
Environment: Ubuntu 24.04 + Mininet + OVS + POX
📂 Project Structure
├── delay_measure.py     # POX Controller logic
├── topology.py         # Mininet topology
├── screenshots/        # Demo outputs
├── README.md           # Project documentation
▶️ How to Run
1️⃣ Start POX Controller
cd ~/pox
python pox.py log.level --DEBUG delay_measure
2️⃣ Run Mininet Topology
sudo python topology.py
3️⃣ Verify Flow Rules
sudo ovs-ofctl dump-flows s1
4️⃣ Test Connectivity
pingall
📸 Output
RTT logs in terminal
Latency matrix (all host pairs)
Statistics (min, avg, max, std dev)
Flow table verification
🔗 GitHub Repository

(Add your GitHub link here)

✅ Conclusion

This project demonstrates how SDN enables centralized and efficient network monitoring. By using controller-based probing, it provides accurate and scalable delay measurement without requiring host-side tools.

It highlights the power of SDN in:

QoS analysis
Traffic engineering
Network diagnostics
👨‍💻 Author

Aditya shet
SRN: PES2UG24AM015
