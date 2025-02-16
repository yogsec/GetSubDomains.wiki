# GetSubDomains - Wiki

## Problem

### The Challenge of Subdomain Enumeration
Subdomain enumeration is a critical process in cybersecurity, particularly for security researchers, penetration testers, and bug bounty hunters. Subdomains often expose hidden services, development environments, and sensitive information that can lead to security vulnerabilities. Without an efficient subdomain enumeration tool, professionals face the following challenges:

- **Manual Enumeration**: Manually finding subdomains is time-consuming and inefficient.
- **Limited Data Sources**: Many tools rely on DNS records alone, which may not reveal all subdomains.
- **Lack of Real-time Data**: Some enumeration methods do not leverage up-to-date data, leading to incomplete results.
- **Inefficiency**: Using multiple tools to gather subdomains can slow down the reconnaissance process.

## Solution

### GetSubDomains: A Fast and Efficient Bash Tool
**GetSubDomains** is a Bash-based tool designed to retrieve subdomains quickly using **crt.sh** certificate transparency logs. It addresses the common challenges faced by security professionals by offering a simple and efficient solution.

### Key Features:
- **Certificate Transparency Logs**: Fetches subdomains from crt.sh, a trusted and up-to-date source.
- **Speed and Efficiency**: Designed for rapid subdomain enumeration.
- **Output Flexibility**: Option to display results on the terminal or save to a file.
- **Ease of Use**: Simple command-line interface.
- **Cross-Platform**: Works on Linux and macOS.

### Installation
```bash
sudo apt install jq curl -y  # Debian-based systems
brew install jq curl          # macOS

git clone https://github.com/yogsec/GetSubDomains
```

### Usage
```bash
./getsubdomains.sh -d example.com
```

#### Additional Options:
- **Save Output to File:**
  ```bash
  ./getsubdomains.sh -d example.com -s subdomains.txt
  ```
- **Display Help:**
  ```bash
  ./getsubdomains.sh -h
  ```
- **Show Version:**
  ```bash
  ./getsubdomains.sh -v
  ```

### Example Output
```
Fetching subdomains for: example.com
sub1.example.com
sub2.example.com
sub3.example.com
...
Subdomains saved to subdomains.txt
```

## Importance

### Why Subdomain Enumeration Matters
- **Attack Surface Expansion**: Subdomains often host applications and services that may be overlooked, expanding the potential attack surface.
- **Uncovering Hidden Services**: Development, staging, or backup environments are often less secure than production systems.
- **Identifying Misconfigurations**: Subdomains can reveal cloud storage, admin panels, and other sensitive endpoints.
- **Bug Bounty Hunting**: Finding hidden subdomains often leads to discovering high-impact vulnerabilities, increasing the chances of significant rewards.
- **Real-Time Discovery**: Certificate transparency logs provide fresh and accurate subdomain data.

## License
This project is open-source and licensed under the MIT License.

