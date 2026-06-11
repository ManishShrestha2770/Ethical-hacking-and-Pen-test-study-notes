# Ethical Hacking & Penetration Testing — Study Notes

> Source: Course walkthrough covering Kali Linux fundamentals through web application exploitation and defense.

## Table of Contents
1. [Introduction to Kali Linux](#introduction-to-kali-linux)
2. [Kali Linux UI and Core Tools](#kali-linux-user-interface-and-core-features)
3. [Linux Terminal Basics](#introduction-to-linux-terminal)
4. [Website Fundamentals](#website-fundamentals-in-ethical-hacking)
5. [Methodology of Hacking a Website](#methodology-of-hacking-a-website-ethical)
6. [WHOIS Lookup](#information-gathering-whois-lookup)
7. [Discovering Website Technologies](#discovering-website-technologies)
8. [DNS Reconnaissance](#dns-reconnaissance)
9. [Subdomain Enumeration](#subdomain-enumeration)
10. [Directory Enumeration](#directory-enumeration-directory-brute-forcing)
11. [File Upload Vulnerabilities](#file-upload-vulnerabilities)
12. [HTTP GET/POST & Burp Suite](#http-get-and-post-requests-and-interception-with-burp-suite)
13. [Web Shells & Reverse Shells](#web-shell-execution-and-reverse-shells)
14. [Fixing File Upload Vulnerabilities](#fixing-and-securing-file-uploads)
15. [Command Injection](#code-execution-vulnerability-command-injection)
16. [Reverse Shell via Command Injection](#reverse-shell-via-command-injection)
17. [Fixing Command Injection](#fixing-command-injection-vulnerabilities)
18. [Summary Table & Key Insights](#summary-table-of-ethical-hacking-steps-discussed)

---

## Introduction to Kali Linux

- Specialized Linux distribution for penetration testing and ethical hacking.
- Built and maintained by Offensive Security.
- Comes preloaded with hundreds of hacking/security tools (network scanners, password crackers, etc.) — described as a "hacker's Swiss Army knife."
- Free, open-source, based on Debian.
- Advantage: optimized, fully loaded environment — no need to install tools individually.
- Supports low-spec machines and gets frequent updates.

`[Timestamp: 01:23]`

---

## Kali Linux User Interface and Core Features

- Desktop environments: XFCE or GNOME (chosen at install).
- Interface elements:
  - **Left:** Shortcuts for Terminal, File Manager, Browser
  - **Top bar:** settings, power options, Wi-Fi, etc.
  - **Applications menu:** categorized tools for info gathering, vulnerability analysis, web app attacks, password attacks, wireless attacks.

### Major Tools

| Tool | Purpose |
|---|---|
| Nmap | Network scanning |
| Burp Suite | Web application penetration testing |
| Wireshark | Packet capture and analysis |
| Metasploit | Exploit framework |
| John the Ripper | Password cracking |
| Hydra | Brute force attacks |

- Heavily terminal-driven; command line proficiency is essential.
- **Recommended usage:** Not a daily desktop OS — use in VMs or dedicated lab setups (testing networks, CTFs, certifications).

`[Timestamp: 04:29]`

---

## Introduction to Linux Terminal

- CLI for direct OS commands without GUI distractions.
- Prompt indicators:
  - `$` = normal user
  - `#` = root user

### Navigation Commands

| Command | Description |
|---|---|
| `pwd` | Show current directory |
| `ls` | List files & folders |
| `cd <dir>` | Change directory |
| `cd ..` | Move up one directory |
| `cd` | Go to home directory |

### File & Folder Management

| Command | Action |
|---|---|
| `mkdir test_folder` | Create folder |
| `touch file1.txt` | Create blank file |
| `cat file1.txt` | Show file content |
| `rm file1.txt` | Delete file |
| `rm -r test_folder` | Delete folder recursively |
| `clear` | Clear terminal screen |

- `man <command>` — access manual pages for command usage help.
- `sudo <command>` — runs commands with administrative privileges (prompts for password). Use carefully.

`[Timestamp: 07:48]`

---

## Website Fundamentals in Ethical Hacking

- **Definition:** A website is a collection of web pages hosted on a server, accessed via a browser.

### How Websites Work
1. Browser sends an HTTP request to a server.
2. Server processes the request (e.g., returns login page or data).
3. Server responds with an HTTP response, typically HTML content.
4. Browser renders and displays the content.

- **Client-server model:** Browser = client, server = web app hosting the site.

### Website Components
- **Frontend:** visible UI — HTML (structure), CSS (design), JavaScript (interactivity).
- **Backend:** server-side logic (data processing/storage) — PHP, Python, Node.js + databases like MySQL, MongoDB.

### Types of Websites

| Type | Description |
|---|---|
| Static | Fixed content, changes only on file update |
| Dynamic | Interactive, user data triggers content changes |

- Most vulnerabilities occur in **dynamic** websites due to interaction between user input and backend logic.
- Understanding website internals is crucial for locating potential vulnerabilities.

`[Timestamp: 11:58]`

---

## Methodology of Hacking a Website (Ethical)

A structured 5-step process:

| Step | Description | Typical Tools |
|---|---|---|
| 1. Recon | Gather info about website tech, CMS, subdomains, open ports, emails, login pages | OWASP, NSLookup, Google Dorking, TheHarvester |
| 2. Scanning | Identify open ports, running services, vulnerable software | Nmap, Nikto, DirBuster, Wappalyzer, WhatWeb |
| 3. Vulnerability Testing | Look for SQL Injection, XSS, Command Injection, File Upload flaws, broken access control | Burp Suite, OWASP ZAP, manual tampering |
| 4. Exploitation | Use vulnerabilities to gain access or extract data (with permission only!) | SQLmap, shell uploads, session hijacking tools |
| 5. Reporting | Write professional report with findings, proof of concept, fix recommendations | Documentation and communication |

> ⚠️ **Ethical rule:** Never hack without explicit permission. Practice in safe labs and CTFs like DVWA, Metasploitable, WebGoat.

`[Timestamp: 16:16]`

---

## Information Gathering: WHOIS Lookup

- WHOIS is a database of domain registration info: owner, registrar, registration/expiry dates, DNS servers, contact emails (if not privacy protected).
- This is **passive reconnaissance** — no interaction with the target server, purely public info.

### Helpful Insights
- Identifying ownership and linked domains.
- Recognizing recent changes in registration (possible vulnerabilities).
- Finding contacts relevant to social engineering or bug bounties.

### Limitations
- Privacy protection services and GDPR mask personal data.

**Example:**
```bash
whois example.com
```
Outputs registrar info, domain status, and name servers.

`[Timestamp: 20:00]`

---

## Discovering Website Technologies

Knowing the tech stack empowers targeted testing strategies:
- **WordPress** → check for outdated plugins.
- **Apache server** → check for misconfigurations.
- **PHP vs Node.js backend** → influences payload types.
- **JS frameworks** (React, Angular) → influence front-end validation patterns.

### Tools

| Tool | Description | Usage/Access |
|---|---|---|
| Wappalyzer | Web-based tech profiler | website or browser extension |
| BuiltWith | Similar web analysis service | website |
| WhatWeb | CLI fingerprinting tool | `whatweb example.com` |
| Netcraft | Site hosting & tech profiling | website |

- Findings shape ethical hacking approach: attack vectors for specific CMS, known vulnerabilities for platforms.

`[Timestamp: 24:25]`

---

## DNS Reconnaissance

DNS records map domain names to IP addresses and provide other domain-related info — critical for mapping the target.

### Important DNS Record Types

| Record Type | Description |
|---|---|
| A | Maps domain to IPv4 address |
| AAAA | Maps domain to IPv6 address |
| CNAME | Alias pointing to another domain |
| MX | Mail server info |
| NS | Name servers for domain |
| TXT | Miscellaneous text info (e.g., SPF settings) |
| SOA | Start of authority record for zone |

### Tools

| Tool | Usage | Description |
|---|---|---|
| `nslookup` | `nslookup example.com` | Query DNS records |
| `dig` | `dig example.com any` | Detailed and structured DNS info output |

- Reverse DNS lookup helps find hostnames from IPs and may reveal hidden environments or subdomains.
- DNS recon is **passive** and does not alert the target server.

`[Timestamp: 28:22]`

---

## Subdomain Enumeration

Subdomains (e.g., `admin.example.com`) often host internal tools, login portals, APIs, test environments, or forgotten services — potential attack vectors.

### Two Approaches

**Passive:** using public sources like SSL certificates, VirusTotal, or search engines.
- Examples: `crt.sh`, VirusTotal domain search, Sublist3r.

**Active:** brute force or DNS scanning for possible subdomains using wordlists.
- Examples: Gobuster, Amass.

- After discovery, use tools like **HTTPX** or **HTTProbe** to check which subdomains are live and investigate for vulnerabilities.

> ⚠️ Only scan subdomains for domains you own or have explicit permission to test.

`[Timestamp: 32:53]`

---

## Directory Enumeration (Directory Brute Forcing)

Search for hidden files and folders not linked on visible pages but still accessible — e.g., admin panels, upload directories, backup files, config files.

### Tools

| Tool | Description |
|---|---|
| DirBuster | Command-line brute force directory finder |
| Gobuster | Fast directory and DNS brute forcer |
| Dirsearch | Python-based enumeration tool |

- Need wordlists for common directory/file names, e.g., **SecLists** collection.
- Scan results filtered by HTTP status code **200 (OK)** are the priority for manual examination.
- Use manual browsing, Burp Suite, or other tools to inspect found directories and assess vulnerabilities (open login, upload points, backup exposures).

`[Timestamp: 37:24]`

---

## File Upload Vulnerabilities

- Occur when websites accept files but fail to properly validate/restrict file type, content, storage location, or execution permissions.
- Attackers can upload malicious scripts (e.g., PHP web shells) and execute arbitrary server commands.
- Typical vulnerable upload points: profile picture uploads, resume submissions, contact forms.
- **Exploit demo:** upload a PHP shell script and access it via the web → Remote Code Execution (RCE).

### Consequences
- Full control over server, file system browsing, uploading further malware, pivoting into internal networks.

### Defenses
- Check file extensions, MIME types, rename files, store files outside web root, disable script execution, limit upload size.
- Test multiple file types, client-side vs server-side filters, and content-based verification.

`[Timestamp: 42:24]`

---

## HTTP GET and POST Requests and Interception with Burp Suite

### HTTP Methods

| Method | Purpose | Characteristics |
|---|---|---|
| GET | Retrieve data (e.g., search query) | Data in URL, visible, bookmarkable, interceptable |
| POST | Send data (e.g., login forms, file uploads) | Data in request body, less visible, requires HTTPS for security |

- **Burp Suite** intercepts HTTP requests for manual manipulation of headers, parameters, cookies, and body content.

### What Interception Teaches
- How attackers try SQL injections or brute force passwords.
- How attackers change file names/content-type headers to bypass upload restrictions.

- **Burp Repeater** and **Burp Intruder** are automation tools (covered in future modules).

`[Timestamp: 50:19]`

---

## Web Shell Execution and Reverse Shells

### Web Shell
- A PHP (or other language) script uploaded to a server allowing remote OS command execution via browser.
- Demonstrated commands: `ls`, `uname -a`, `cat /etc/passwd`.
- Limited by browser, but provides attacker control.

### Reverse Shell
- Victim server connects back to attacker machine, creating fully interactive terminal access.
- Setup: run a listener (e.g., `netcat`/`nc`) on the attacker machine and inject a reverse shell payload.
- Grants attacker a full terminal experience on the target server.

### Defensive Measures
- Block PHP execution in upload directories.
- Validate file types and contents.
- Antivirus scanning.
- Web Application Firewall (WAF) usage.
- Monitor outgoing connections.

`[Timestamp: 59:23]`

---

## Fixing and Securing File Uploads

File upload risk arises from server-side interaction with user-supplied files.

| Step | Description |
|---|---|
| 1. Strict extension whitelist | Only allow trusted file types (e.g., JPG, PNG, PDF); disallow executable/script types. |
| 2. MIME and content checks | Verify real file content backend-side (e.g., PHP's `finfo`). |
| 3. Rename files | Rename uploaded files to random strings/hashes to prevent predictable malicious names. |
| 4. Store outside web root | Prevent direct web access to uploaded files. |
| 5. Disable script execution | Use `.htaccess` or server configs to stop scripts running in upload folders. |
| 6. Proper file permissions | Avoid `chmod 777`; use restrictive permissions (e.g., 644/755). |
| 7. Antivirus scan | Use ClamAV or commercial scanners to detect malware in files. |
| 8. Limit upload size and type | Cap file sizes; reject unnecessary archive formats (zip, rar) to prevent abuse/DoS. |
| 9. CAPTCHA or anti-bot | Prevent automated malicious uploads. |
| 10. Server-side validation | Never trust client-side checks alone — all validations must be server-side. |

### Common Mistakes
- Trusting headers only.
- Allowing disguised file types.
- Storing files in public folders.
- No logging.
- Improper filename sanitization.

`[Timestamp: 01:05:00]`

---

## Code Execution Vulnerability (Command Injection)

- Occurs when user input is passed directly to OS commands without sanitization or filtering.
- Allows attacker to append additional OS commands, e.g., pinging an IP plus executing `whoami`.

### Demonstrated Step-by-Step Lab (DVWA)
1. Set security level to low.
2. Submit vulnerable form — e.g., ping field processing input with PHP `system` command.
3. Inject command: `127.0.0.1; whoami` → executes successfully.
4. Further commands: list files (`ls`), show system info (`uname -a`), read passwords (`cat /etc/passwd`).

- **Root cause:** input passed unsanitized to a shell command, leading to execution of unintended commands.
- Command injection is an extremely dangerous vulnerability with potential for full system compromise.

`[Timestamp: 01:13:52]`

---

## Reverse Shell via Command Injection

- **Setup:** Kali Linux listens on a port (e.g., 4444) via:
  ```bash
  nc -lvn 4444
  ```
- Inject a crafted payload in the vulnerable form to trigger a reverse shell — victim connects back to attacker terminal.
- **Benefits of reverse shell:** full interactive terminal, ability to run commands like `cd`, `nano`, `wget`, or Metasploit payloads.

### Defensive Measures
- Sanitize and validate all user inputs.
- Avoid passing user input to system commands.
- Use API or built-in functions rather than shell calls.
- Disable dangerous binaries (`bash`, `nc`, `perl`) if unused.
- Use Web Application Firewalls (WAFs) to detect attacks.
- Run app with least-privilege user accounts.
- Isolate processes via containers for damage control.

`[Timestamp: 01:18:26]`

---

## Fixing Command Injection Vulnerabilities

### Best Practices for Developers

| Practice | Explanation |
|---|---|
| Avoid use of system exec | Don't call OS commands unless absolutely necessary. |
| Use parameterized inputs | Sanitize inputs using functions like `escapeshellarg()`. |
| Whitelist expected input | Validate inputs strictly with regex or type checks. |
| Use built-in validation | Filter inputs via dedicated libraries or validation APIs. |

### Code Example

**Vulnerable:**
```php
system("ping " . $_GET['ip']);
```

**Secured:**
```php
$ip = escapeshellarg($_GET['ip']);
system("ping " . $ip);
```

> Better yet: validate the IP format with filters before calling `system()` at all.

### Server-Side Measures
- Run web server as a non-root user (e.g., `www-data`).
- Disable unnecessary binaries.
- Monitor outgoing connections to detect reverse shells.
- Use WAFs like ModSecurity or cloud-based solutions.
- Employ container isolation and application sandboxing.

---

## Summary Table of Ethical Hacking Steps Discussed

| Phase | Actions & Tools | Key Points |
|---|---|---|
| Setup & Tools | Kali Linux, Terminal commands, pre-installed tools | Kali provides an out-of-the-box hacking platform optimized for pentesting; terminal skills essential. |
| Recon | WHOIS, DNS records (`nslookup`, `dig`), tech fingerprinting (Wappalyzer, WhatWeb), subdomain enumeration (Sublist3r, Amass), directory enumeration (Gobuster, DirBuster) | Collect passive and active information to map the target infrastructure safely. |
| Vulnerability Testing | SQLi, XSS, Command Injection, File upload flaws | Using Burp Suite and other scanning tools, identify weaknesses in web apps through structured tests. |
| Exploitation | Inject shells, reverse shells, payloads in DVWA, Metasploit | Demonstrated exploitation techniques while underscoring ethical limitations (permission required). |
| Post-exploitation | Gain shell access, pivot internally, analyze data | Full system control achieved via reverse shell; potential serious impact on businesses if vulnerable. |
| Defensive Measures | Input validation, strict upload controls, WAFs, containerization, secure coding | Equally important to fix vulnerabilities to protect systems from malicious attackers. |

---

## Key Insights

- Understanding both front-end and back-end website functions is crucial for effective ethical hacking.
- Reconnaissance is the foundation of a structured hacking approach: **gather → scan → test → exploit → report**.
- Kali Linux is an indispensable specialized toolset that minimizes setup time and maximizes hacking efficiency.
- Command injection and file upload flaws are among the most critical vulnerabilities, allowing remote code execution and system takeover.
- Safe hacking requires working only on **authorized systems or labs**; unauthorized testing is illegal and unethical.
- Strong defensive coding practices and system hardening significantly reduce vulnerability exposure.
- Tools like Burp Suite enable fine-grained control over HTTP traffic, crucial for testing and exploiting web vulnerabilities.
