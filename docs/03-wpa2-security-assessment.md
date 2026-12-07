# WPA2 Security Assessment

## Objective

Examine WPA2 authentication in the controlled Wireless Lab environment, verify a complete handshake capture and compare the results of the course's password-security exercises.

## Process

I began by reviewing the access point settings and confirming the Windows client connection. I checked that Kali recognized the TP-Link Archer T4U v3 and its RTL88x2BU driver, and verified the wireless interface mode.

I then reviewed the wireless scan results to confirm the intended lab network and its channel. The capture tool reported a WPA handshake. Rather than relying only on that indication, I opened the recorded traffic in Wireshark and reviewed the EAPOL exchange. The lab report documented the complete four-way handshake.

## Verification

The successful capture was supported by two separate observations: the handshake indication in the capture output and the EAPOL messages displayed in Wireshark. This was the result missing from the earlier client-focused exercise.

## Password-security evaluation

The report records output from airolib-ng, genpmk and Cowpatty during the authorized lab exercise. I compared database processing and precomputation output and observed successful recovery of the deliberately weak lab passphrase.

I learned that obtaining a handshake and evaluating password strength are different tasks. The former provides authentication evidence; the latter depends on the password choices and the test conditions. Precomputation is also associated with the network name (SSID), so results from different configurations are not automatically comparable.

The report documents tool output but does not establish a controlled benchmark with identical test conditions. I therefore do not claim a specific performance advantage.

## Result

**Successful WPA2 four-way handshake capture and successful weak lab passphrase recovery.**

The exercise demonstrated why long, unique wireless passphrases matter. No passphrases, candidate lists or raw authentication captures are published here.

Source: Lab 6 redo – WLAN Encryption Flaws (2026), figures 1–9.


## Screenshot evidence

### Figure 1. Lab access point configuration

![Lab access point configuration](../screenshots/wpa2/wpa2-01.png)

### Figure 2. Windows client connection

![Windows client connection](../screenshots/wpa2/wpa2-02.png)

### Figure 3. Kali adapter and driver recognition

![Kali adapter and driver recognition](../screenshots/wpa2/wpa2-03.png)

### Figure 4. Wireless scan results

![Wireless scan results](../screenshots/wpa2/wpa2-04.png)

### Figure 5. Handshake indication in capture output

![Handshake indication in capture output](../screenshots/wpa2/wpa2-05.png)

### Figure 6. EAPOL exchange in Wireshark

![EAPOL exchange in Wireshark](../screenshots/wpa2/wpa2-06.png)

### Figure 7. PMK database processing output

![PMK database processing output](../screenshots/wpa2/wpa2-07.png)

### Figure 8. Precomputation output

![Precomputation output](../screenshots/wpa2/wpa2-08.png)

### Figure 9. Password-security evaluation result

![Password-security evaluation result](../screenshots/wpa2/wpa2-09.png)
