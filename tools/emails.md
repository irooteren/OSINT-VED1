# 📧 Email OSINT

Email OSINT is the process of collecting publicly available and lawful
information about an email address. It is used in cybersecurity,
fraud investigation, incident response, and digital research.

---

## 🧭 What Email OSINT Can Reveal

From a single email address you may discover:
- Accounts registered on websites
- Data breach exposure
- Aliases and patterns
- Domain and mail provider
- Reputation and risk level

---

## 🧠 How Email OSINT Works

1. Validate the email format  
2. Analyze the domain (MX, SPF, DKIM, DMARC)  
3. Check reputation and spam history  
4. Search for breach exposure  
5. Look for public account usage  
6. Correlate multiple signals  

---

## 🛠️ Core Tools

### 🔐 Have I Been Pwned (HIBP)
https://haveibeenpwned.com

* Checks if an email appears in known data breaches.

Use:
- Enter the email on the website
- It shows which breaches it was found in

---

### 🧪 EmailRep
```bash
https://emailrep.io
```
Checks risk, reputation, and history of an email.

Command (Linux/Kali):
```bash
curl https://emailrep.io/example@domain.com
```


### 🏢 Hunter

- https://hunter.io

- Finds business email addresses linked to a domain.  


Use:

- Enter company domain

- Hunter returns email patterns and addresses


### 🧬 IntelX

- https://intelx.io

- Search engine for leaks, documents, and public records.   


Use:

- Enter email in IntelX search

- View where it appears in datasets


### 🕵️ DeHashed

- https://dehashed.com

- Professional breach intelligence platform.  


Use:

- Search email

- View breach exposure and metadata

### 🌐 Domain & Mail OSINT

- Check mail servers and protections.

- Commands:
```bash
nslookup -type=mx domain.com
nslookup -type=txt domain.com
```
- These show:

1. Email provider

2. SPF, DKIM, DMARC records
3. Anti-spoofing protection  

### 🧪 Disposable & Risk Detection

- https://kickbox.com

- https://mailcheck.ai  



These check if an email is:

- Temporary

- Fake

- Invalid

- Catch-all

### 🧷 Account Discovery

- Some services show if an email is registered:

- GitHub password reset

- Gravatar lookup

- Public SaaS platforms  


Always stay within website rules.

### ✅ Verification

- Never trust one source.

 Verify using:  


- Breach data

- Reputation

- Domain info

- Multiple tools

- More matches = higher confidence.

### 🛡️ OPSEC

- Use VPN

- Use a research VM

- Do not test private people

- Do not abuse tools

- Follow the law