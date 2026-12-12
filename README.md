🔍 Network Traffic Analyzer
A GUI-Based Network Monitoring & Security Threat Detection Tool

<p align="center">
<img src="https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/GUI-Tkinter-orange?style=for-the-badge" />
<img src="https://img.shields.io/badge/Packet%20Analysis-Scapy-green?style=for-the-badge" />
<img src="https://img.shields.io/badge/Visualization-Matplotlib-red?style=for-the-badge" />
<img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey?style=for-the-badge" />
</p>

<p align="center">
<b>Monitor. Analyze. Visualize. Detect.</b>
<br>
A Python-powered network traffic analyzer designed to capture, inspect, and visualize network packets while identifying potentially suspicious network activity.
</p>

📌 Overview

Network Traffic Analyzer is a Python-based desktop application that provides real-time network traffic monitoring and basic security analysis through an intuitive graphical user interface.

Built using Tkinter, Scapy, and Matplotlib, this tool captures network packets from a selected network interface, analyzes communication protocols, monitors traffic statistics, and visualizes network activity through interactive-style charts.

It also includes basic suspicious activity detection based on TCP SYN packet flags, helping users understand network behavior and identify potential anomalies.

Whether you're a cybersecurity student, networking enthusiast, or security professional, this project provides a practical introduction to packet analysis and network monitoring.

✨ Key Features
Feature	Description
📡 Live Packet Capture	Capture network packets using Scapy.
🌐 Interface Selection	Select an available network interface.
🔎 Packet Filtering	Apply BPF filters to focus on specific traffic.
📊 Real-Time Statistics	Monitor TCP, UDP, ICMP, HTTP, and total packets.
🚨 Suspicious Activity Detection	Flag TCP SYN packets for basic traffic analysis.
📈 Traffic Visualization	Display protocol distribution, packet timeline, and source IP statistics.
📦 Packet Inspection	View source IP, destination IP, protocol, ports, and TCP flags.
⏱️ Capture Duration	Configure how long packet capture should run.
🖥️ GUI Dashboard	Simple desktop interface with separate analysis tabs.
🛠️ Technologies Used
Python – Core programming language.
Tkinter – Desktop graphical user interface.
Scapy – Network packet capture and inspection.
Matplotlib – Traffic visualization and charts.
Pillow (PIL) – Image processing support.
Threading – Background packet capture.
Collections – Efficient packet statistics using Counter.
📂 Project Structure
text
Network-Traffic-Analyzer/
│
├── network_traffic_analyzer.py
│
├── README.md
│
├── requirements.txt
│
└── screenshots/
    ├── dashboard.png
    ├── visualizations.png
    └── packet-details.png

⚙️ Installation
1. Clone the Repository
bash
git clone https://github.com/yourusername/Network-Traffic-Analyzer.git

2. Navigate to the Project Directory
bash
cd Network-Traffic-Analyzer

3. Install Dependencies
bash
pip install scapy matplotlib pillow

4. Install Packet Capture Dependencies

Depending on your operating system, install the required packet capture support:

Windows: Install Npcap.
Linux: Ensure the required packet capture libraries and permissions are configured.
macOS: Ensure packet capture permissions and dependencies are configured.
5. Run the Application
bash
python network_traffic_analyzer.py


Note: Packet capture may require administrator/root privileges and appropriate permissions for the selected network interface.

🚀 How to Use
Step 1: Launch the Application

Run the Python script to open the Network Traffic Analyzer dashboard.

Step 2: Select Network Interface

Choose the network interface you want to monitor from the dropdown list.

Step 3: Configure Capture Settings

Set your preferred capture parameters:

Duration: Specify the capture duration in seconds.
Filter: Enter a packet filter to capture relevant traffic.

Default filter:

text
tcp or udp or icmp

Step 4: Start Packet Capture

Click Start Capture to begin monitoring network traffic.

The application captures packets in a background thread while updating the dashboard.

Step 5: Monitor Network Statistics

View real-time statistics, including:

Total packets captured.
TCP packets.
UDP packets.
ICMP packets.
HTTP-related packets.
Suspicious TCP SYN packets.
Step 6: Analyze Visualizations

Navigate to the Visualizations tab to explore:

Protocol Distribution – Displays the distribution of network protocols.
Packet Timeline – Displays packet sequence information.
Top Source IPs – Identifies the most frequently observed source IP addresses.
Security Status – Compares normal and flagged packets.
Step 7: Inspect Packet Details

Open the Packet Details tab to inspect individual packet information, including:

Source IP address.
Destination IP address.
Protocol number.
TCP source and destination ports.
TCP flags.
UDP source and destination ports.

Click Stop Capture to stop monitoring.

📊 Dashboard Modules
1. Capture Controls

Configure network interfaces, capture duration, and packet filters.

2. Real-Time Statistics

Monitor packet counts and protocol distribution during capture.

3. Traffic Visualization

Understand network behavior through graphical representations.

4. Packet Details

Inspect captured packet metadata for network troubleshooting and analysis.

5. Basic Security Monitoring

Identify TCP SYN packets as potentially suspicious events for further investigation.

🔐 Security Detection Logic

The application includes a basic TCP SYN packet detection mechanism.

It checks whether a captured TCP packet has the SYN flag set without other TCP flags.

python
if packet.haslayer(scapy.TCP) and packet[scapy.TCP].flags == 2:
    suspicious_count += 1


This can help highlight SYN-only packets during network monitoring.

Important: A SYN packet is a normal part of TCP connection establishment. A high number of SYN packets alone does not confirm a SYN flood attack. Reliable detection requires additional analysis, such as packet rates, destination concentration, connection completion, and time-based thresholds.

📦 Dependencies

Install the required Python packages:

bash
pip install scapy matplotlib pillow


Standard Python libraries used:

tkinter
threading
collections
datetime
time
json
🎯 Use Cases
📚 Cybersecurity learning and practical experiments.
🌐 Network traffic monitoring.
🔍 Basic packet inspection.
📊 Network protocol analysis.
🛡️ Introductory security anomaly monitoring.
🧪 Networking and cybersecurity laboratory demonstrations.
🖥️ Educational network troubleshooting.
⚠️ Limitations
The current detection logic is basic and may produce false positives.
HTTP packet counting is based on TCP port 80 and does not identify all HTTP traffic.
HTTPS payloads are generally encrypted and cannot be interpreted as plaintext by this tool.
The packet timeline currently represents packet sequence rather than actual time-based traffic rates.
Packet capture performance depends on hardware, interface, and operating system.
The current implementation stores captured packets in memory.
The application is intended for basic monitoring and educational purposes, not as a replacement for enterprise-grade IDS/IPS solutions.
🔮 Future Enhancements

Potential improvements include:

Advanced anomaly detection.
Time-based traffic analysis.
SYN flood detection using configurable thresholds.
DNS traffic monitoring.
Port scanning anomaly detection.
Packet export to PCAP and CSV.
Network traffic filtering by IP and port.
Alert notifications for suspicious activity.
Dark/light theme customization.
Improved packet capture performance.
Historical traffic reports.
Advanced protocol identification.
📸 Screenshots

Add screenshots of your application in the screenshots/ directory.

Main Dashboard

!Main Dashboard

Traffic Visualizations

!Traffic Visualizations

Packet Details

!Packet Details

🤝 Contributing

Contributions are welcome!

If you have ideas for improving this project:

Fork the repository.
Create a new branch.
Implement your changes.
Commit your changes.
Submit a Pull Request.
⚖️ Disclaimer

This project is developed strictly for educational purposes, authorized network monitoring, cybersecurity research, and legitimate network troubleshooting.

Only capture and analyze network traffic on systems and networks for which you have explicit authorization.

The developer is not responsible for misuse, unauthorized monitoring, or any damage caused by improper use of this software.

👨‍💻 Author

Your Name

GitHub: saiikrishnareddy
Project: Network Traffic Analyzer
📜 License

This project is available under the MIT License.

You may add an MIT LICENSE file to the repository to apply this license.

<p align="center">
<b>⭐ If you find this project useful, consider giving it a star!</b>
<br><br>
Made with ❤️ and Python
</p>
