# Lab Environment and Packet Analysis

## Objective

Establish a working wireless testing environment and determine whether the adapter could observe wireless traffic and perform the course's controlled packet injection test.

## Equipment

I used Kali Linux in VirtualBox, a TP-Link Archer T4U wireless adapter, a Verizon FiOS access point and a Windows client. Wireshark and the Aircrack-ng suite were used to examine the lab network.

## Process

1. I enabled the wireless interface and checked that it was visible to Kali. This established whether the operating system recognized the device.
2. I switched the adapter to monitor mode and checked the reported interface state using iwconfig. Monitor mode allows the adapter to observe wireless frames without operating as an ordinary connected client.
3. I reviewed the wireless scan output, paying attention to the lab network's channel, encryption type and signal information.
4. I examined packets in Wireshark and narrowed the displayed traffic to the lab access point. Filtering made the capture easier to interpret.
5. I reviewed the result of the authorized injection capability test. The report recorded 30 successful responses out of 30 attempts.

## Problems and adjustments

Understanding wireless channels and Wireshark filters was a major challenge. Simply seeing nearby networks did not mean I was observing the correct traffic. I learned to verify the channel and the selected network before interpreting results.

I also learned to distinguish three separate checks: device recognition, monitor-mode operation and reliable capture. A successful result at one stage does not guarantee success at the next.

## Result

The Lab 3 report documented a successful injection test with a 30/30 result. This demonstrated adapter functionality under the conditions of that test, not guaranteed performance in every later exercise.

## Evidence

The original Lab 3 report contains interface checks, monitor-mode verification, scan output, filtered Wireshark traffic and injection test results. Source: Lab 3 – WLAN and Its Inherent Insecurities (2026).
