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


## Screenshot evidence

### Figure 1. Router administration status

![Router administration status](../screenshots/infrastructure/infrastructure-01.png)

### Figure 2. Wireless scan results

![Wireless scan results](../screenshots/infrastructure/infrastructure-02.png)

### Figure 3. Controlled management-frame test output

![Controlled management-frame test output](../screenshots/infrastructure/infrastructure-03.png)

### Figure 4. Capture status

![Capture status](../screenshots/infrastructure/infrastructure-04.png)

### Figure 5. Management frames observed in Wireshark

![Management frames observed in Wireshark](../screenshots/infrastructure/infrastructure-05.png)

### Figure 6. Additional controlled test output

![Additional controlled test output](../screenshots/infrastructure/infrastructure-06.png)
