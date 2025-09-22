# Network Scanning Task

## Overview
This repository contains files for a network scanning task using Nmap on Windows.

## Files
- `scans/` - Scan results (devices and ports)
- `scripts/` - PowerShell commands/scripts used to run Nmap

## Tasks Performed
1. Host discovery on local network (192.168.29.0/24)
2. Port scanning of each live host using SYN scan (`-sS`) and service detection (`-sV`)
3. Analysis of open ports and services
4. Optional packet capture with Wireshark
5. Identification of potential security risks from open ports
6. Results saved as `.txt` files

## How to Use
1. Open PowerShell in the `scripts/` folder.
2. Run `.\nmap_scan.ps1`.
3. Scan results will be saved in the `scans/` folder (or your Desktop).

## Notes
- Only scan devices you own or have permission to scan.
- Make sure `nmap.exe` is in the same folder as the script or update the script path accordingly.
