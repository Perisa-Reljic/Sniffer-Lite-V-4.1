================================================================================
Let me Script You: Sniffer Lite v4.1
GUI, CLI & Network Administration Tool for Linux
================================================================================

Author      : Perisa Reljic [ ▽ Ш ]
Studio      : Art Studio Shumadia Gothic [ Ш ]
Project     : Let me Script You
Environment : Linux / Python 3 (tkinter + Python 3 standard library)
Website     : https://perisareljic.name | https://en.perisareljic.name
GitHub      : https://github.com/Perisa-Reljic

--------------------------------------------------------------------------------
OVERVIEW
--------------------------------------------------------------------------------
Sniffer Lite v4.1 is a lightweight diagnostic, reconnaissance, and network
administration utility for Linux. Building on the v4.0 CLI tool, version 4.1
adds a Tkinter graphical interface (Dark and Light themes), an integrated PTY
terminal with process control, and a Network Administration (NetAdmin) view,
while preserving fast command-line and interactive terminal menu workflows.

It relies on the Python 3 standard library (socket, ssl, urllib, subprocess,
concurrent.futures, json, ipaddress, pty) and tkinter—requiring no external
Python pip packages—with optional integration for system tools such as dig,
host, nmap, ip, and ss when installed.

--------------------------------------------------------------------------------
KEY FEATURES
--------------------------------------------------------------------------------
- Graphical User Interface (GUI): Dark/Light theme switcher, 2x4 quick action
  grid, log export/clearing, and an About dialog with the Shumadia Gothic
  emblem.
- Integrated PTY Terminal & Process Control: Run commands directly inside the
  GUI with command history, directory tracking, optional sudo support, Stop
  (SIGTERM) signal control, or launch an external terminal.
- Network Administration (NetAdmin): Auto-detects local IPv4 subnets and
  provides one-click helpers for Nmap host discovery (-sn -T4), Nmap fast
  ports (-F), interfaces (ip -br a), routes (ip r), listening sockets
  (ss -tulnp), and ping checks.
- Multi-threaded TCP Port Scanner: Scans common service ports (17 ports),
  the first 1,000 ports (1k / 1-1000), or custom port lists/ranges (1-65535)
  with lightweight banner grabbing, --threads, and --timeout options.
- TLS/SSL Certificate Check: Inspects protocol and cipher on port 443,
  Subject CN, Issuer Organization, validity dates, and SAN domains.
- HTTP Stack & Security Headers Audit: Checks status codes, final redirect URL,
  Server and X-Powered-By headers, OPTIONS methods, Set-Cookie flags, basic
  stack detection (WordPress, WooCommerce, Cloudflare, Plesk), and splits
  security headers into CORE and OPTIONAL.
- DNS Lookups (--dns): Resolves A and AAAA records, plus NS, MX, and TXT
  records via dig (with host fallback).
- Subdomain & Endpoint Recon (--recon): Probes common subdomains and common
  web/WordPress endpoints.
- Optional Nmap Integration (--nmap & --nmap-deep): Runs nmap -sV and
  optional HTTP/SSL NSE scripts.
- Reports & Snapshot Comparison (--save, --json, --diff): Saves text and JSON
  reports and compares current scan results against a previous JSON snapshot.

--------------------------------------------------------------------------------
USAGE
--------------------------------------------------------------------------------
1. Make the script executable:
   chmod +x sniffer_lite_4.1.py

2. Launch GUI (default when run with no arguments) or interactive CLI menu:
   python3 sniffer_lite_4.1.py
   ./sniffer_lite_4.1.py --gui
   ./sniffer_lite_4.1.py --menu

3. Run direct CLI commands:
   python3 sniffer_lite_4.1.py perisareljic.name
   python3 sniffer_lite_4.1.py perisareljic.name --dns
   python3 sniffer_lite_4.1.py perisareljic.name 1k --recon
   python3 sniffer_lite_4.1.py perisareljic.name common --dns --nmap-deep --save report.txt --json report.json
   python3 sniffer_lite_4.1.py perisareljic.name 1k --recon --diff report.json

--------------------------------------------------------------------------------
DISCLAIMER
--------------------------------------------------------------------------------
IMPORTANT USAGE NOTICE:
Sniffer Lite v4.1 is developed strictly for educational, diagnostic, and
administrative purposes. It is intended for webmasters, system administrators,
and system owners to inspect and improve the security and reliability of their
own domains, servers, and network infrastructure, or environments with explicit
written authorization from the owner.

Any misuse of this tool is strictly prohibited, including unauthorized scanning
of third-party systems, networks, and web applications. The author assumes no
responsibility for any damage, legal consequences, or misuse resulting from
using this code in violation of law and ethical standards.
================================================================================
