# 👤 Username Enumeration

Username enumeration is one of the most powerful techniques in Open-Source Intelligence (OSINT).  
People reuse the same username across multiple platforms, which allows investigators to connect multiple accounts to the same person.

This file explains **how to find, verify, and correlate usernames** across the internet.

---

## 🔍 1. What is Username OSINT?

A username can reveal:
- Social media profiles  
- Coding platforms  
- Forums  
- Gaming accounts  
- Email patterns  
- Even real identities  

Example:  
If someone uses the username `darkwolf23` on GitHub, Reddit, and Instagram, those accounts most likely belong to the same person.

---

## 🛠️ 2. Manual Discovery

Before using tools, always do manual searches.

### 🔎 Search Engine Queries
Use quotes to find exact matches:
```bash
"darkwolf23"
"darkwolf_23"
"darkwolf23_"
```


Platform-specific searching:
```bash
site:github.com "darkwolf23"
site:reddit.com "darkwolf23"
site:twitter.com "darkwolf23"
site:instagram.com "darkwolf23"
```


---

### 🔗 Direct Profile Checks

Most platforms use predictable URLs:

https://github.com/irooteren

https://twitter.com/irooteren

https://instagram.com/irooteren

https://reddit.com/u/irooteren


If a profile loads, that username exists on that platform.

---

## ⚙️ 3. Automated Tools

### 🧰 Maigret
A powerful open-source tool that checks usernames across hundreds of platforms.

GitHub:  
https://github.com/soxoj/maigret 


#### Install
```bash
- sudo apt install python3-pip
- pip3 install maigret
```

#### Run
```bash
maigret darkwolf23
```

#### Save results
```bash
maigret darkwolf23 --json result.json
```
This produces a list of found accounts with confidence levels.



Outputs:
- List of found accounts
- Confidence score
- Platform links

---

### 🧰 Snoop
A high-accuracy username enumeration tool.

GitHub:  
https://github.com/snooppr/snoop  


#### Install
```bash
- git clone https://github.com/snooppr/snoop
- cd snoop
- pip3 install -r requirements.txt
```

#### Run
```bash
python3 snoop.py darkwolf23
```
Why it’s useful:
- Uses fingerprinting
- Reduces false positives
- Gives structured output

---

### 🧰 Sherlock
Searches for usernames across many websites.

GitHub:  
https://github.com/sherlock-project/sherlock  


#### Install
```bash
- git clone https://github.com/sherlock-project/sherlock
- cd sherlock
- pip3 install -r requirements.txt
```

#### Run
```bash
python3 sherlock darkwolf23
```
⚠️ Note:  
Sherlock often shows false positives — always verify manually.

---

## 🌐 4. Platform-Specific Clues

| Platform | What to Look For |
|--------|----------------|
| Twitter / X | Followers, mentions, bio links |
| Instagram | Bio, highlights, linked sites |
| GitHub | Repositories, commit names |
| Reddit | Posts, comments, interests |
| TikTok | Bio links, reposted content |

---

## ✅ 5. How to Verify a Match

Never assume two usernames belong to the same person.

Check:
- Profile pictures  
- Bio text  
- Writing style  
- Linked websites  
- Same email or contact links  

If 3–4 signals match, confidence is high.

---

## 🛡️ 6. OPSEC Tips

When doing username OSINT:

- Use a VPN  
- Use a burner browser profile  
- Do not log into real accounts  
- Never interact with the target  
- Avoid triggering security alerts  

Good OPSEC keeps you anonymous and safe.

---
