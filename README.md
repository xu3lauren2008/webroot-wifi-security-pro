<h1 align="center">Webroot Wifi Security Pro - Home Network Protection for Windows 10/11</h1>

<p align="center"><i>Webroot Wifi Security Pro is a network security suite that watches over the Wi-Fi your Windows PC connects to and the devices sharing it. It is built for people who want to know that their home network is safe without needing to read router logs or run packet captures themselves.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0969da?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Webroot Wifi Security Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://xu3lauren2008.github.io/webroot-wifi-security-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Webroot Wifi Security Pro

Webroot Wifi Security Pro is a home network security suite from Webroot, a security vendor long known for its lightweight antivirus and endpoint products. What separates it from a standard antivirus package is its focus on the network layer: it inspects the Wi-Fi connection itself, flags suspicious access points, and filters the traffic that passes through the machine, rather than only scanning files sitting on disk.

The program was built for the everyday Windows home setup where a laptop, a couple of phones, and a smart TV all share one router, and where the router's own admin page is rarely opened. It runs quietly in the background alongside whatever antivirus or firewall the user already has, adding a network-focused layer without asking the user to replace existing tools. Its device scan and rogue access point alerts are aimed at catching the things a file scanner cannot see, such as a nearby hotspot imitating the home network or an unfamiliar device joining the LAN.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit), latest update |
| CPU | Dual-core 1.5 GHz | Quad-core 2.0 GHz or faster |
| RAM | 2 GB | 4 GB or more |
| Network | 802.11n Wi-Fi adapter | 802.11ac or 802.11ax adapter |
| Storage | 1 GB free space | 2 GB free space on an SSD |
| Product-specific | Webroot account for license activation | Webroot account plus active subscription |

## What It Does

* Monitors the Wi-Fi connection in real time and warns when the PC joins an unsecured or suspicious network.
* Detects rogue access points that imitate a trusted SSID and alerts when one appears nearby.
* Filters DNS requests through Webroot's threat intelligence to block known malicious domains.
* Scans the local network and lists connected devices so unfamiliar hardware can be identified.
* Flags devices that join the network without a recognizable manufacturer or hostname.
* Displays a per-network safety summary so the user can tell a home network from a public hotspot at a glance.

## Why It's Useful

Public Wi-Fi is the obvious case. When you open a laptop in a coffee shop, the network list shows a dozen names, and some of them are deliberately misspelled versions of the real one. Webroot Wifi Security Pro compares the access point you are joining against its threat data and flags the ones that match known rogue patterns, which is a check most people cannot do by eye.

At home the problem is quieter. A neighbor's device, a misconfigured smart plug, or an old router left in bridge mode can appear on your LAN without anyone noticing. The device scan turns that into a visible list, and the rogue access point alert catches the more targeted case where someone is broadcasting a clone of your home SSID to lure devices onto their hardware.

DNS filtering is the third piece. Adware and phishing pages often resolve through domains that are known bad, and blocking the lookup stops the connection before the browser ever reaches the page. It runs at the system level, so it covers browsers and apps alike, not just the one window you were watching.

## Getting Started

1. Download the installer from the Webroot account page and run it, accepting the default install path.
2. Launch Webroot Wifi Security Pro and sign in with your Webroot account to activate the license.
3. Open the Network tab and let the first scan finish so the app maps your current Wi-Fi and connected devices.
4. Turn on Rogue Access Point Alerts and DNS Filtering from the Protection panel if they are not already enabled.
5. Join your home network, wait for the summary to show the network as trusted, then open the Devices list to confirm every entry is one you recognize.

## Common Tasks

**Check whether a public hotspot is safe.** Connect to the network, open the Network tab, and read the safety summary. Webroot Wifi Security Pro flags known rogue patterns and unsecured connections before you sign in to anything.

**Review the devices on your home network.** Open the Devices panel and let the scan run. Each entry shows a hostname and manufacturer where available, so you can spot the one that does not belong.

**Block a suspicious domain.** Open Protection and enable DNS Filtering. Lookups for domains on Webroot's threat list are blocked system-wide, and the Blocked tab logs each one.

**Get an alert when a rogue access point appears.** Turn on Rogue Access Point Alerts in the Protection panel. The app notifies you when an access point imitating a saved SSID is detected nearby.

## FAQ

### Does Webroot Wifi Security Pro replace my antivirus?

No, it works alongside one. The suite handles network-level threats such as rogue access points, DNS-based attacks, and unfamiliar devices, while a separate antivirus handles file scanning.

### Can it see devices that are not running Windows?

Yes, the device scan reads the network, not the operating system. Phones, smart TVs, and routers show up in the Devices list as long as they are connected to the same network.

### Does DNS filtering slow down browsing?

The lookups go through Webroot's resolver, which typically adds only a few milliseconds. Most users do not notice a difference on ordinary browsing.

### What happens if I connect to a network it flags?

The app shows a warning and marks the network as untrusted in the summary. You can still connect if you choose to, but the alert stays visible and DNS filtering continues to run.

## Notes

Webroot and Webroot Wifi Security Pro are trademarks of Webroot Inc. This page describes the Windows product for informational purposes and is not an official Webroot publication. Feature availability and system behavior may differ by version and subscription tier.