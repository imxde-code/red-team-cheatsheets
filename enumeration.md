# Enumeration & Recon

## Nmap

```bash
# Quick version + default scripts
nmap -sV -sC -oA scan <target>

# Full port scan (all 65535)
nmap -p- --min-rate 5000 -oA allports <target>

# Targeted scan on discovered ports
nmap -sV -sC -p 22,80,443 -oA targeted <target>

# UDP top 100
nmap -sU --top-ports 100 <target>

# OS detection
nmap -O <target>

# Vulnerability scripts
nmap --script vuln <target>

# SMB enumeration
nmap --script smb-enum-shares,smb-enum-users -p 445 <target>

# HTTP enumeration
nmap --script http-enum -p 80,443 <target>
```

---

## Gobuster

```bash
# Directory brute force
gobuster dir -u http://<target> -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,html,txt

# DNS subdomain enumeration
gobuster dns -d <domain> -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt

# Virtual host enumeration
gobuster vhost -u http://<target> -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt

# With status code filter
gobuster dir -u http://<target> -w <wordlist> -s 200,301,302

# With authentication
gobuster dir -u http://<target> -w <wordlist> -U admin -P password
```

---

## FFuf

```bash
# Directory fuzzing
ffuf -u http://<target>/FUZZ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt

# Extension fuzzing
ffuf -u http://<target>/FUZZ -w <wordlist> -e .php,.html,.txt,.bak

# Subdomain fuzzing
ffuf -u http://FUZZ.<domain> -w <wordlist> -H "Host: FUZZ.<domain>"

# Parameter fuzzing (GET)
ffuf -u http://<target>/page?FUZZ=value -w <wordlist>

# POST parameter fuzzing
ffuf -u http://<target>/login -X POST -d "FUZZ=value" -w <wordlist>

# Filter by size (remove false positives)
ffuf -u http://<target>/FUZZ -w <wordlist> -fs 1234
```

---

## Subdomain Enumeration

```bash
# Subfinder
subfinder -d <domain> -o subdomains.txt

# Amass passive
amass enum -passive -d <domain>

# Amass active
amass enum -active -d <domain> -o amass.txt

# DNSX resolve list
dnsx -l subdomains.txt -o resolved.txt

# HTTPx probe
httpx -l resolved.txt -o live.txt
```

---

## Service Fingerprinting

```bash
# Banner grab
nc -nv <target> <port>

# HTTP headers
curl -I http://<target>

# SSL cert info
openssl s_client -connect <target>:443

# SMB version
smbclient -L //<target> -N

# FTP anonymous login check
ftp <target>
# username: anonymous | password: (blank)

# SNMP walk
snmpwalk -v2c -c public <target>
```

---

## OSINT

```bash
# theHarvester
theHarvester -d <domain> -b google,bing,linkedin

# Shodan CLI
shodan search hostname:<domain>
shodan host <ip>

# Whois
whois <domain>

# Certificate transparency
# https://crt.sh/?q=<domain>

# Google dorks
site:<domain> filetype:pdf
site:<domain> inurl:admin
site:<domain> intitle:"index of"
"<domain>" ext:sql OR ext:env OR ext:log
```
