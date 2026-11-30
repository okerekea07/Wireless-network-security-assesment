# Wireless Network Security Assessment

This project documents wireless security exercises completed in a controlled academic lab using Kali Linux, Wireshark and Aircrack-ng. The goal was to understand wireless authentication, encryption, management traffic and common configuration weaknesses.

## Lab environment

- Kali Linux in VirtualBox
- TP-Link Archer T4U v3 wireless adapter
- Verizon FiOS G1100 lab router
- Windows wireless client
- Wireshark and Aircrack-ng

## Documentation

- [Lab environment and troubleshooting](docs/01-lab-environment.md)
- [Wireless client traffic analysis](docs/02-client-analysis.md)
- [WPA2 security assessment](docs/03-wpa2-security-assessment.md)
- [WLAN infrastructure assessment](docs/04-infrastructure-assessment.md)
- [Findings and recommendations](docs/05-security-findings.md)

## Results

One wireless client exercise did not capture a complete WPA2 handshake. A separate WLAN encryption lab successfully captured the WPA2 four-way handshake. These were different exercises and should not be confused.

The project strengthened my understanding of monitor mode, packet analysis, wireless authentication and troubleshooting. It also demonstrated why capture evidence should be verified before drawing conclusions.

All active testing was limited to an authorized lab environment.
