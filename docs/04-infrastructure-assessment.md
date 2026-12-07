# WLAN Infrastructure Assessment

## Objective

Examine wireless access point administration and understand how wireless management traffic relates to network availability.

## Process

I opened the Verizon FiOS G1100 management interface and reviewed the router status information. This established the equipment used for the exercise, but the screenshot did not prove that a default administrative password had been recovered.

I then reviewed Kali's wireless scan output to identify the authorized lab network and its configuration. During the controlled deauthentication exercise, I observed terminal output and subsequently examined the captured management frames in Wireshark.

## Evidence and limitations

The report includes six figures covering the router interface, wireless scan, terminal activity, capture status and Wireshark management frames. The evidence established that deauthentication-related frames were generated and observed.

I reported frame loss during the exercise, but did not measure the duration of a client outage or independently establish the extent of disruption. Terminal activity alone does not prove that a client was successfully disconnected.

## What I learned

The main lesson was to distinguish the activity of a security testing tool from its actual effect. Wireless infrastructure security includes both administrative account protection and the availability of wireless connections.

## Recommendations

- Replace default administrative credentials with unique passwords.
- Maintain router firmware.
- Use Protected Management Frames where compatible.
- Monitor unusual wireless management traffic and investigate unexpected disconnects.

Source: Lab 7 – Attacking the WLAN Infrastructure (2026).
