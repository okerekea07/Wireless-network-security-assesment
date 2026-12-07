# Wireless Client Traffic Analysis

## Objective

Examine wireless client activity and determine whether the captured evidence established a complete WPA four-way handshake.

## Process and observations

| Stage | What I checked | What the evidence established |
|---|---|---|
| Access point | Lab network configuration | Intended network and security configuration |
| Windows client | Wireless connection status | Client connected to the intended network |
| Kali interface | Adapter and driver recognition | TP-Link Archer T4U v3 and RTL88x2BU driver detected |
| Monitor mode | Reported interface type | Monitor mode was active |
| Wireless scan | Access points and station activity | Adapter received wireless traffic |
| Wireshark | Handshake-related frames | Partial exchange, not a complete handshake |

## Where the attempt fell short

The last capture appeared to show the beginning of the handshake but did not establish the complete exchange. A WPA four-way handshake uses EAPOL-Key messages to establish session keys between an access point and its client. Seeing one message is not equivalent to observing the complete exchange.

## Troubleshooting

I suspected the adapter or driver might have contributed to the incomplete capture. However, the adapter was detected and received frames, so I could not conclude that it had completely failed.

Other possible causes were a channel mismatch, weak signal, client reconnect timing or an incomplete capture window. The screenshots did not establish which cause was responsible.

My approach was to separate the stages that had worked from the final result that was missing. The later encryption exercise successfully captured a handshake, but the evidence does not identify a single confirmed fix for this earlier attempt.

## Result and lesson

This attempt was partially successful: the setup and traffic observation worked, but the complete handshake was not established. I learned to evaluate the packet evidence rather than rely only on terminal status messages.

Source: Week 6 – Chapter 4, Attacking a Client, revised lab report (2026). See the [successful encryption exercise](03-wpa2-security-assessment.md).
