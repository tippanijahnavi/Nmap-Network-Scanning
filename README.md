# Basic Network Scanning using Nmap

## Introduction

Nmap (Network Mapper) is an open-source network scanning tool used to discover devices, open ports, running services, and operating systems on a network.

## Objective

The objective of this task is to perform network scanning using Nmap and analyze open ports and services for security risks.

## Tools Used

- Kali Linux
- Nmap
- VirtualBox

## Installation Steps

1. Installed Kali Linux Virtual Machine.
2. Opened Kali Linux Terminal.
3. Verified Nmap installation using:
nmap --version

Nmap comes pre-installed in Kali Linux.

## Scans Performed

### 1. Basic Port Scan

Command:
nmap 192.168.220.128

Purpose:
- Identify open and closed ports.

---

### 2. Service Version Scan

Command:
nmap -sV 192.168.220.128

Purpose:
- Identify services running on open ports and their versions.

---

### 3. OS Detection Scan

Command:
sudo nmap -O 192.168.220.128

Purpose:
- Detect the operating system of the target machine.

---

## Why Network Scanning Matters

Network scanning helps security professionals:

- Identify open ports.
- Detect unnecessary services.
- Find possible vulnerabilities.
- Improve network security.

## Ethical Guidelines

- Scan only systems you own or have permission to test.
- Never scan external or production systems without authorization.
- Use cybersecurity tools responsibly.
- Follow ethical hacking guidelines.

## Conclusion

Nmap scanning helps security analysts understand network exposure and identify potential security risks.