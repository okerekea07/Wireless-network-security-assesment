# Findings and Recommendations

## Summary of results

| Exercise | Evidence | Outcome |
|---|---|---|
| Packet analysis and injection | Interface checks, packet capture, 30/30 test result | Successful under tested conditions |
| Client analysis | Monitor mode and partial handshake-related traffic | Incomplete capture |
| WLAN encryption | Handshake indication and Wireshark EAPOL exchange | Successful capture |
| Password-security evaluation | Lab tool output | Weak lab passphrase recovered |
| WLAN infrastructure | Terminal and Wireshark management traffic | Frames observed; outage duration unverified |

## Troubleshooting lessons

My main mistake was expecting adapter detection or monitor mode to guarantee a complete capture. I learned to check each stage independently: client connectivity, interface recognition, interface state, channel alignment and the captured evidence.

When a result was incomplete, I documented what I could verify instead of claiming a successful outcome. The later WPA2 lab demonstrated that a complete capture was possible, although I cannot isolate the cause of the earlier incomplete capture from the evidence available.

## Practical security recommendations

Use long, unique wireless passphrases and WPA3 where supported. Keep access point firmware current, secure administrative accounts and consider Protected Management Frames for compatible clients. Investigate unexpected disconnects rather than assuming their cause.

## Scope

These findings apply to the controlled academic lab and the documented test conditions. They do not establish vulnerabilities in any third-party network.

See the [project references](../references.md).
