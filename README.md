# 🔍 Port Scanner

A fast, multi-threaded port scanner written in Python for network security analysis and reconnaissance.

## Features

- ⚡**Multi-threaded scanning** — scans hundreds of ports simultaneously
-  **Banner grabbing** — identifies services running on open ports
-  **Common ports mode** — quickly scan well-known ports
-  **Clean output** — easy-to-read formatted results
-  **Flexible options** — customize port range, timeout, and thread count

## Requirements

- Python 3.6+
- No external libraries required (uses standard library only)

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/port-scanner.git
cd port-scanner
```

## Usage

### Basic scan (ports 1–1024)
```bash
python scanner.py scanme.nmap.org
```

### Custom port range
```bash
python scanner.py scanme.nmap.org -s 1 -e 9999
```

### Scan common ports only
```bash
python scanner.py scanme.nmap.org --common
```

### All options
```bash
python scanner.py <host> [options]

Arguments:
  host                  Target IP address or hostname

Options:
  -s, --start INT       Start port (default: 1)
  -e, --end   INT       End port (default: 1024)
  -t, --timeout FLOAT   Timeout in seconds (default: 1.0)
  --threads INT         Number of threads (default: 100)
  --common              Scan only common ports
```

## Example Output

```
==================================================
  Port Scanner
==================================================
  Target  : scanme.nmap.org
  Range   : 1 - 1024
  Started : 2025-05-18 10:30:00
==================================================

  [OPEN] Port    22  →  SSH
  [OPEN] Port    80  →  HTTP

==================================================
  SCAN COMPLETE
==================================================
  Host       : scanme.nmap.org
  Open ports : 2
  Duration   : 4.32 seconds
==================================================

  PORT     SERVICE         BANNER
  ---------------------------------------------
  22       SSH             SSH-2.0-OpenSSH_6.6...
  80       HTTP            HTTP/1.1 200 OK...
```

## Common Ports Reference

| Port | Service | Description |
|------|---------|-------------|
| 21   | FTP     | File Transfer Protocol |
| 22   | SSH     | Secure Shell |
| 80   | HTTP    | Web Traffic |
| 443  | HTTPS   | Secure Web Traffic |
| 3306 | MySQL   | Database |
| 3389 | RDP     | Remote Desktop |

##  Legal Disclaimer

This tool is intended for **educational purposes** and **authorized security testing only**.
Always obtain proper permission before scanning any network or system you do not own.
Unauthorized port scanning may be illegal in your jurisdiction.

## Learning Resources

- [What is Port Scanning?](https://www.cloudflare.com/learning/security/what-is-port-scanning/)
- [Python socket documentation](https://docs.python.org/3/library/socket.html)
- [CompTIA Security+](https://www.comptia.org/certifications/security)

## Author

**Your Name**
- GitHub: [@YOUR_USERNAME](https://github.com/YOUR_USERNAME)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)

## License

MIT License — feel free to use and modify for educational purposes.
