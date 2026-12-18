# How I Hardened My Mac’s Firewall with Stealth Mode

[![Cover slide from the project presentation](docs/presentation-cover.jpg)](https://github.com/Cyber-Trails/Mac-Firewall-Stealth-Mode/raw/refs/heads/main/docs/Mac-Firewall-Stealth-Mode.pdf)

[**Download the full presentation (PDF)**](https://github.com/Cyber-Trails/Mac-Firewall-Stealth-Mode/raw/refs/heads/main/docs/Mac-Firewall-Stealth-Mode.pdf) · [View the project card](assets/project-card.jpg)

**Mildred Owens · Home lab endpoint security · December 2026**

## Why I chose this title

“Hardening my Mac” means making the device expose less information than it needs to. “Stealth Mode” names the specific firewall setting I changed. I don't use the title to claim my Mac is invisible.

## Why I did it

Once my home-lab network was working, I wanted an extra layer on the Mac itself. I wanted it to give fewer clues to devices that send unsolicited network probes, without treating the router as my only line of defense.

## What I changed

I turned on **Enable stealth mode** in **System Settings → Network → Firewall → Options**.

![My Mac's Firewall Options showing Enable stealth mode switched on](images/stealth-mode-enabled.png)

*December 18, 2026. Actual configuration screenshot.*

## Where it fits

```mermaid
flowchart LR
    A["Household router"] -->|"Ethernet uplink"| B["My Netgear router"]
    B -->|"Home-lab Wi-Fi"| C["Mac · macOS firewall + Stealth Mode"]
```

The Netgear manages my lab's Wi-Fi and can still show the Mac as a connected device. Stealth Mode applies to the Mac's responses, not its association with the router. Having distinct Wi-Fi network names is not evidence of full network isolation.

## How it hardens the firewall

| Unsolicited request | What Stealth Mode changes | Why that helps |
| --- | --- | --- |
| ICMP echo request (a ping) | The Mac doesn't send an echo reply. | A ping alone doesn't give the sender confirmation that this Mac is there. |
| A connection attempt to a closed TCP or UDP port | The Mac doesn't respond to the probe. | The sender gets less feedback from a service that isn't available in the first place. |
| Traffic to a service the firewall allows | An allowed app or service can still reply. | I keep the services I need available. Stealth Mode isn't a substitute for checking which ones are allowed. |

This reduces what certain probes can learn. It doesn't hide normal network traffic, make the Mac appear as a different device, or guarantee that no one can discover it.

## What I verified

I verified that the switch was enabled on my Mac. I did **not** run a controlled before-and-after ping or port test, so I don't claim a measured result from these screenshots. They document the configuration.

## Supporting evidence: other Wi-Fi privacy settings

These are separate from the firewall. In each screenshot, **Private Wi-Fi Address** is set to **Fixed**. The different address endings show that macOS used a different device address for each saved network shown. Fixed does not mean the address rotates every time I reconnect. Only the last two characters are shown here; IP and router addresses are hidden.

| My Netgear Wi-Fi | Second Netgear Wi-Fi | Household Wi-Fi |
| --- | --- | --- |
| [Netgear configuration screenshot](images/netgear-address-redacted.png) | [Second Netgear configuration screenshot](images/netgear-second-address-redacted.png) | [Household configuration screenshot](images/household-address-redacted.png) |

In my [Wi-Fi join settings](images/wifi-join-settings.png), unfamiliar networks are set to **Notify** and automatic hotspot discovery is set to **Never**. Known networks can still join automatically.

## Lessons learned and what I gain

- **A missing ping reply is not an outage diagnosis.** For support work, I first check the connection and the service I actually need rather than assuming the Mac is offline.
- **Each layer has a different job.** The router connects my lab devices; the firewall decides which incoming connections can reach the Mac; Stealth Mode gives less feedback to probes; Private Wi-Fi Address limits reuse of the same device identifier across networks.
- **I can show the setting without overstating its impact.** This gives me a practical security configuration I can explain to a recruiter, along with a clear distinction between enabling a control and measuring how it behaves.

**Related case study:** [Diagnosing Mac Wi-Fi Dropouts](https://github.com/Cyber-Trails/Mac-Wifi-Dropout-Troubleshooting).
