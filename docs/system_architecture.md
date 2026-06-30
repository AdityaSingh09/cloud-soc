# System Architecture & Technical Specifications

## 1. Network & Port Mapping Baseline
To maintain strict isolation between the production management layer and the public-facing deception surface, the following port configuration has been implemented on the host VirtualBox VM:
* **Management Port (SSH):** Port `2223` -> Forwards to Host VM SSH daemon (User: `adi`).
* **Attack Surface Port (SSH):** Port `2224` -> Forwards to Cowrie Container internal port `2222`.

## 2. Container Software Manifest
* **Honeypot Engine:** Cowrie Malicious Activity SSH/Telnet Honeypot (v3.0.5.dev12).
* **Base Dependency Stack:** Python 3.13.5, Twisted Framework 26.4.0.
* **Emulated Target Environment:** `linux-x64-lsb` (Debian GNU/Linux simulation).