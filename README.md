# ICMP Baseline vs Flood: Packet Capture in an Isolated Virtual Lab

A hands-on lab that captures and analyses ICMP traffic with Wireshark between two virtual machines, comparing a normal ping with a high-rate ping flood inside an isolated network.

![Tool](https://img.shields.io/badge/tool-Wireshark-1679A7) ![Lab](https://img.shields.io/badge/lab-VMware-lightgrey) ![Focus](https://img.shields.io/badge/focus-Traffic%20Analysis-blue)

> **Note:** Results and screenshots are withheld until my coursework is graded. This page describes the lab design and method.

## Overview

ICMP is used every day for diagnostics, but it is also used for reconnaissance and flooding. This lab builds a small isolated network and records what normal ICMP looks like next to a burst of rapid ICMP, so the difference can be seen in the packets themselves.

Everything runs on a private virtual subnet. Nothing in this lab touches a real or shared network.

## Lab Setup

| Node | Role | OS | Address |
|---|---|---|---|
| Alpha | Capture host and traffic source | Ubuntu 22.04 LTS, Wireshark | 192.168.40.10/24 |
| Bravo | Target endpoint | Windows 10 (ICMPv4-In allowed in firewall) | 192.168.40.20/24 |

- **Hypervisor:** VMware Workstation
- **Network:** both adapters on the same isolated Host-Only / custom VMnet segment, static addressing, `255.255.255.0`
- **Capture interface:** `ens33` on Alpha

## Method

1. Confirm hostnames and static IP addresses on both machines (`hostnamectl`, `ip addr show`, `ipconfig`).
2. Start a Wireshark capture on `ens33`.
3. **Baseline:** run a short, controlled ping with `ping -c 4`.
4. **Flood:** run a rapid ping with `sudo ping -f`, stopped manually with Ctrl + C.
5. Apply the `icmp` display filter and inspect request and reply pairs, TTL values, packet sizes and counts.

## What I Learned

- A display filter such as `icmp` quickly isolates one protocol in a very large capture.
- Default TTL values help identify what is sending traffic.
- Flood traffic shows up as a sharp change in packet rate, which is what detection rules and I/O graphs look for.
- ICMP can be abused for host sweeps, floods and covert data in its payload, so it is worth monitoring and rate-limiting.

## Limitations

- Two VMs on one host share resources, so the lab shows traffic patterns and not true network capacity.
- The target replies to everything, so this does not show how a real device behaves under denial of service.
- Results depend on VM resources and settings and will differ between runs.

## Disclaimer

For education only. Run flood tests only on systems you own, in an isolated lab. Never run them on networks or devices you do not have permission to test.

## License

MIT
