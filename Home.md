
# VAPT Tools - A Suite of Security Testing Tools

Welcome to the **VAPT Tools** wiki! This project aims to provide a collection of **Vulnerability Assessment and Penetration Testing (VAPT)** tools to perform comprehensive security testing on web applications, networks, and services.

> **VAPT (Vulnerability Assessment and Penetration Testing)** is a critical process that helps in identifying, analyzing, and fixing vulnerabilities in your systems, ensuring your digital assets are safe from malicious actors.

---

## 🔧 Tools Overview

The VAPT Tools suite includes the following security tools:

- **FFUF** - Web fuzzing for hidden directories, files, and resources.
- **Sublist3r** - Subdomain enumeration for discovering subdomains.
- **Nikto** - Web server scanner for identifying vulnerabilities.
- **Nmap** - Network scanner for identifying open ports and services.
- **DNSdumpster** - Free online resource for DNS enumeration and subdomain discovery.
- **Whois** - Domain registration details.
- **Curl** - Command-line tool to transfer data from or to a server.
- **SSL Labs** - SSL/TLS information gathering for web servers.

---

## 🛠 Installation

To get started with **VAPT Tools**, you'll need to install some dependencies on your system.

### 🐍 Python Requirements

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/vapt-tools.git
   cd vapt-tools
   ```

2. Create a virtual environment:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate   # For Linux/macOS
   .venv\Scripts\activate      # For Windows
   ```

3. Install the required Python packages:

   ```bash
   pip install -r requirements.txt
   ```

### ⚙️ Required Tools

Ensure you have the following tools installed on your machine:

- **Nmap**: Install with `apt install nmap` or download from [[Nmap website](https://nmap.org/)](https://nmap.org).
- **Nikto**: Install with `apt install nikto` or download from [[Nikto GitHub](https://github.com/sullo/nikto)](https://github.com/sullo/nikto).
- **Sublist3r**: Install with `pip install sublist3r`.
- **Curl**: Install with `apt install curl`.
- **Whois**: Install with `apt install whois`.

---

## 🚀 Usage

### Basic Usage

To run the tools, simply invoke the script with the target URL and scan level:

```bash
python3 sc.py -d <target_url> -l <scan_level>
```

Where:
- `-d <target_url>`: The target domain or URL you want to scan (e.g., `google.com`).
- `-l <scan_level>`: The scan level, which defines the depth of the test. Available levels:
  - `1`: Basic Info Gathering
  - `2`: Intermediate Scanning
  - `3`: Comprehensive Scanning (All tools)

### Example Command:

```bash
python3 sc.py -d google.com -l 3
```

This will run a full vulnerability scan using all the tools at scan level 3.

---

## 🧰 Tools in Detail

### 1. **FFUF** - Web Fuzzing

`ffuf` is a fast web fuzzing tool used to discover hidden directories, files, and resources. You can specify a wordlist and the tool will make HTTP requests to find resources.

```bash
ffuf -u http://example.com/FUZZ -w /path/to/wordlist.txt -t 50 -mc 200
```

Where:
- `FUZZ` is the placeholder for wordlist injection.
- `-w`: Path to the wordlist.
- `-t`: Number of concurrent threads (default is 40).
- `-mc`: Specify the status codes to match (e.g., `200` for success).

---

### 2. **Sublist3r** - Subdomain Enumeration

Sublist3r helps to identify subdomains associated with a domain.

```bash
sublist3r -d example.com
```

This command will enumerate subdomains for `example.com`.

---

### 3. **Nikto** - Web Server Scanning

Nikto is a web server scanner that detects various vulnerabilities such as outdated software, security misconfigurations, and potential attack vectors.

```bash
nikto -h http://example.com
```

This command will scan the website at `example.com` for vulnerabilities.

---

### 4. **Nmap** - Network Scanning

Nmap is used for network exploration and vulnerability scanning. It can detect open ports, services, and versions.

```bash
nmap -T4 example.com
```

This will run a fast scan with Nmap on `example.com`.

---

## 📚 Examples of Usage

### Example 1: Level 1 - Basic Information Gathering

This level gathers basic information about the target using tools like **curl**, **whois**, and **nslookup**:

```bash
python3 sc.py -d example.com -l 1
```

### Example 2: Level 2 - Intermediate Scanning

At this level, intermediate tools like **nmap** and **nikto** will be run for a deeper analysis of the target:

```bash
python3 sc.py -d example.com -l 2
```

### Example 3: Level 3 - Full Scan

This is the most comprehensive scan, running all tools for maximum coverage:

```bash
python3 sc.py -d example.com -l 3
```

---

## 🌟 Contributing

Contributions are welcome! If you find any bugs or want to add new features to **VAPT Tools**, please fork the repository and submit a pull request. Here are some ways you can help:

- Reporting bugs or issues.
- Adding more tools or improving existing ones.
- Optimizing the performance of the tools.

### Steps to Contribute:

1. Fork the repository.
2. Clone your fork to your local machine.
3. Create a new branch for your feature or bugfix.
4. Make your changes and commit them.
5. Push your changes and create a pull request.

---

## 📜 License

This project is licensed under the MIT License - see the [[LICENSE](https://chatgpt.com/LICENSE)](LICENSE) file for details.

---

## 💬 Contact

For questions or suggestions, feel free to open an issue in the repository or reach out via email to **[your-email@example.com](mailto:your-email@example.com)**.

---

## ⚡️ Credits

- [[Sublist3r](https://github.com/aboul3la/Sublist3r)](https://github.com/aboul3la/Sublist3r) - Subdomain enumeration tool.
- [[Nikto](https://github.com/sullo/nikto)](https://github.com/sullo/nikto) - Web vulnerability scanner.
- [[Nmap](https://nmap.org/)](https://nmap.org) - Network exploration tool.
- [[FFUF](https://github.com/ffuf/ffuf)](https://github.com/ffuf/ffuf) - Web fuzzer.

---

> **"Security is a process, not a product."** – Bruce Schneier

