# Raspberry Pi 5 — WireGuard VPN + Pi-hole Home Lab

## Project Overview
A network-level ad blocking and encrypted VPN solution built on a 
Raspberry Pi 5, running entirely over WiFi. Designed as a home lab 
project to develop practical SOC analyst skills including DNS 
filtering, VPN architecture, log analysis, and network security.

## Hardware
- Raspberry Pi 5 Model B (4GB)
- Argon One V5 Case
- Vodafone Home Router

## Software Stack
- OS: Debian GNU/Linux 13 (Trixie) aarch64
- Pi-hole v6.4 — Network-wide DNS filtering
- WireGuard (via PiVPN) — Encrypted VPN tunnel
- DuckDNS — Dynamic DNS for remote access

## Architecture
All network DNS traffic routes through Pi-hole before reaching 
upstream resolvers. WireGuard VPN clients tunnel back to the Pi 
remotely, also routing their DNS through Pi-hole. This provides:
- Network-wide ad and tracker blocking (81,935 domains)
- Encrypted remote access from any device
- Full DNS query logging for security monitoring

## Key Security Concepts Demonstrated
- DNS filtering and sinkholing
- VPN tunnel architecture (WireGuard/UDP, port 51820)
- Dynamic DNS for stable remote endpoint
- Principle of least privilege (single port exposure)
- Network traffic logging and monitoring
- WiFi power management hardening
- Static DHCP reservation for server stability

## Setup Steps
1. Reserved static DHCP lease on router for Pi's WiFi MAC
2. Installed Pi-hole with Cloudflare DNSSEC upstream
3. Configured router DNS to point to Pi-hole
4. Installed WireGuard via PiVPN
5. Configured DuckDNS for dynamic public IP tracking
6. Set up port forwarding (UDP 51820) on router
7. Generated client profiles and tested tunnel

## Results
- Pi-hole active with 81,935 blocked domains
- WireGuard VPN tunnel confirmed active
- DNS queries routing through Pi-hole from VPN clients
- IPv4 traffic successfully tunnelled and masked

## Skills Demonstrated
- Linux system administration (Debian)
- Network configuration and troubleshooting
- VPN deployment and cryptographic concepts
- DNS architecture and security
- Firewall and port forwarding configuration
- Documentation and version control

