# Wireless Network Security Assessment

Academic project | IAE-321 Applied Wireless Network Security | 2026

## Overview

I built a controlled wireless lab to learn how wireless networks authenticate clients, protect traffic and respond to security testing. I used Kali Linux, Wireshark and Aircrack-ng to examine wireless frames and evaluate the security of my own lab network.

One of the main challenges was getting reliable results from my USB wireless adapter. Even when Kali detected the adapter and reported monitor mode, the captured traffic was not always complete. I learned to check the evidence at each stage rather than assume that a successful command meant the entire test had worked.

## Lab environment

| Component | Equipment or software |
|---|---|
| Testing system | Kali Linux in VirtualBox |
| Wireless adapter | TP-Link Archer T4U v3, RTL88x2BU driver |
| Access point | Verizon FiOS G1100 |
| Client | Windows computer |
| Analysis tools | Wireshark and Aircrack-ng |

## Project walkthrough

| Documentation | Result |
|---|---|
| [Lab environment and packet analysis](docs/01-lab-environment.md) | Monitor mode verified; injection test reported 30/30 |
| [Wireless client traffic analysis](docs/02-client-analysis.md) | Partial handshake observed; complete capture not established in this attempt |
| [WPA2 security assessment](docs/03-wpa2-security-assessment.md) | Successful four-way handshake capture and weak lab passphrase recovery |
| [WLAN infrastructure assessment](docs/04-infrastructure-assessment.md) | Management frames generated and observed; disruption duration not measured |
| [Findings and recommendations](docs/05-security-findings.md) | Troubleshooting lessons and practical security recommendations |

## Troubleshooting approach

I checked the access point configuration, confirmed the Windows client's connection, verified adapter detection and interface mode, and reviewed wireless scan and capture results. When the first client-focused capture was incomplete, I considered driver compatibility, channel alignment, signal conditions and the timing of client activity. The later encryption lab produced a complete handshake that I reviewed in Wireshark.

The incomplete capture and successful capture were separate exercises. The later success demonstrated that the adapter could capture the required traffic under the conditions of that lab, but it did not prove exactly what caused the earlier failure.

## Key outcomes

- Verified wireless monitor mode and recorded a successful packet injection test in the controlled lab.
- Identified the difference between partial handshake activity and a complete EAPOL exchange.
- Successfully captured a WPA2 four-way handshake in the encryption lab.
- Compared password-testing and precomputation tool outputs.
- Examined wireless management frames and administrative security risks.

All active testing was performed against my authorized academic lab network. The repository includes 21 original lab screenshots, organized by exercise and embedded in the corresponding technical documents.

## References

See [references](references.md) for the course textbook and documentation resources.

## Screenshot evidence

The [client analysis](docs/02-client-analysis.md), [WPA2 assessment](docs/03-wpa2-security-assessment.md) and [infrastructure assessment](docs/04-infrastructure-assessment.md) include numbered figures from the original lab reports.

### Successful WPA2 handshake

![EAPOL exchange in Wireshark](screenshots/wpa2/wpa2-06.png)

Figure: EAPOL exchange documented in the completed WLAN encryption lab.
