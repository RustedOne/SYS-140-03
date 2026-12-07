Week 13 covers **passwords**: how attackers go after them, and how systems store them safely with hashing, salting, and peppering. It also covers **hardware keyloggers**, and introduces **digital investigations** (digital forensics), including the process investigators follow and this week's labs.

*Sources: the "P@sswords" slides, the "Understanding How a Hardware Keylogger Works" handout, and the "Digital Investigations" slides. This builds on [Week 12: Introduction to Computer Security](Week-12-‐-Introduction-to-Computer-Security).*

## Contents

1. [Passwords and Authentication](#1-passwords-and-authentication)
2. [How Passwords Get Attacked](#2-how-passwords-get-attacked)
3. [Why Length Matters](#3-why-length-matters)
4. [How Passwords Should Be Stored](#4-how-passwords-should-be-stored)
   - [Plain Text: Don't](#plain-text-dont)
   - [One Key for Everyone: Also Don't](#one-key-for-everyone-also-dont)
   - [Hashing](#hashing)
   - [Hashing Algorithms](#hashing-algorithms)
   - [Salt and Pepper](#salt-and-pepper)
5. [Hardware Keyloggers](#5-hardware-keyloggers)
6. [Digital Investigations](#6-digital-investigations)
7. [Labs](#7-labs)

---

# 1. Passwords and Authentication

**Authentication** is about **proving who you are** (see [Week 12](Week-12-‐-Introduction-to-Computer-Security#authentication-who-are-you)). Common ways:

- **Password**
- **Fingerprint**
- **Facial recognition**

Each of these is still just **one proof**. If it's stolen or faked, the attacker is in. That's why a **second factor** is sometimes added (MFA): an attacker would then need to steal two different kinds of proof.

---

# 2. How Passwords Get Attacked

| # | Attack | How it works |
|:-:|---|---|
| 1 | **Phishing** | A fake email or link tricks the user into typing their password on a fake site. |
| 2 | **Social engineering** | Someone calls (or messages) and talks the user into revealing their password. |
| 3 | **Malware** | Software finds or logs passwords. A vulnerability must exist for it to get in. |
| 4 | **Brute-force attack** | Guess **every possible** password. |
| 5 | **Dictionary attack** | Guess using a **list of words** and common passwords. |
| 6 | **Mask attack** | Guess, but follow **known rules** (e.g., "one number, one capital letter"), which shrinks the number of guesses. |
| 7 | **Rainbow table attack** | Look up stolen hashes in a **list of pre-computed hashes** for common passwords ([section 4](#hashing)). |
| 8 | **Network analyzers** | Monitor network traffic for patterns that may be passwords, especially ones sent unencrypted. |
| 9 | **Hardware keylogger** or other trick | Physically record what's typed ([section 5](#5-hardware-keyloggers)). |

Attacks 1–3 trick **people**, 4–7 attack the **password itself**, and 8–9 **watch it being entered or sent**.

### Passwords sometimes reveal themselves

<img src="images/week-13/worn-keypad.jpg" alt="An alarm keypad where the buttons for the code are visibly more worn than the others" width="220">

On this keypad, the most-used buttons are worn down, which gives away which digits are in the code. No hacking required.

---

# 3. Why Length Matters

<img src="images/week-13/time-to-crack-md5.png" alt="Table of time to brute-force MD5-hashed passwords by length and character types, from instantly at 8 characters to septillions of years at 22" width="600">

This chart shows how long a brute-force attack would take against **MD5-hashed** passwords. Two things stand out:

- **Length beats complexity.** An 8-character password with numbers, upper- and lowercase, and symbols falls in **3 hours**. A 16-character **lowercase-only** password takes **2,136 years**.
- **Short, numbers-only passwords fall instantly**, up to 13 characters long.

<img src="images/week-13/password-length-chart.png" alt="Bar chart of the percentage of passwords by number of characters: 8 characters is most common at about 27%, then 6 at about 19%; very few are 11 or longer" width="450">

Yet most real passwords are short: **8 characters** is the most common length, followed by **6**. Very few people use 11 or more.

> **Tip:** A **passphrase** of several random words (like `correct-horse-battery-staple`) is long, so it's hard to crack, but still easy to remember. A **password manager** lets every account have its own long, random password.

---

# 4. How Passwords Should Be Stored

## Plain Text: Don't

**Plain-text passwords are a vulnerability.**
- A breach, even a harmless one, would expose **every** account, and **everyone** would need to change their password.
- "But the server is encrypted." **Administrators can still see the passwords**, so they're not secret anymore.
- A hack might reveal them.

## One Key for Everyone: Also Don't

What about encrypting everyone's password with the same key?
- Passwords stored this way can be **unlocked with a single key**.
- Once it's unlocked, anyone can see them all.
- **It doesn't solve the problem.**

## Hashing

**Hashing** is a **one-way function** that turns any input into a **fixed-size output**.
- A hashed password becomes a scrambled representation of itself that **cannot be reversed**.
- Basic hashing uses **no key**, just the password.
- The same input **always** gives the same hash, and even a **one-character change** gives a completely different one.

**Example (SHA-256):**

| Password | SHA-256 hash (64 hex characters) |
|---|---|
| `password` | `5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8` |
| `Password` | `e7cf3ef4f17c3999a94f2c6f612e8a888e5b1026878e4e19398b23bd38ec221a` |
| `password1` | `0b14d501a594442a01c6859541bcb3e8164d183d32937b851835442f69d5c94e` |

*(Hashes are written in hex, from [Week 2](Week-2-‐-Data-Representation-&-Computer-Hardware#hexadecimal-base-16).)*

**How logging in works with hashes:**

1. You type your password.
2. The system **hashes** it.
3. It **compares** that hash with the one stored on record.
4. If they match, you're in. The real password is never stored.

**But:** an attacker who steals the hashes can still try a **brute-force attack**: systematically guessing passwords, hashing each one, until a hash **matches**. That's what the time-to-crack chart above measures.

## Hashing Algorithms

| Algorithm | Year | Notes |
|---|---|---|
| **MD5** | 1992 | Has **extensive weaknesses** and is relatively easy to break. Don't use it for passwords. |
| **SHA-1** | 1995 | Secure Hash Algorithm 1, designed by the **NSA** (1993) and published in 1995. Also considered broken now. |
| **SHA-2** | 2001 | The successor to SHA-1. A **family** with longer hashes: **SHA-224, SHA-256, SHA-384, SHA-512** (the number is the length in bits). |
| **SHA-3** | 2015 | The newest SHA standard, released by **NIST** on August 5, 2015. Built **internally differently** from the MD5-style design of SHA-1 and SHA-2. |
| **Bcrypt, PBKDF2, scrypt** | — | Built **specifically for passwords**. There will probably be more as computers get faster or flaws are found. |

> **Clarification:** Bcrypt, PBKDF2, and scrypt aren't newer versions of SHA. They're **password-hashing functions** designed to be **deliberately slow** (PBKDF2, for example, runs SHA hashing thousands of times). Fast hashes like SHA-256 are great for checking files, but for passwords "fast" helps the attacker. Slow hashing makes each brute-force guess cost far more.

## Salt and Pepper

**The problem:** common passwords like `123456` produce the **same hash for every user**, which makes them easy targets for **rainbow tables**.

| | What it is | Where it's kept | Secret? |
|---|---|---|---|
| **Salt** | A **unique, random string** added to **each** password before hashing | Stored **alongside the hash** in the database | No. Its job is to make every hash unique. |
| **Pepper** | One **secret value** added to **all** passwords before hashing | Stored **separately** from the database (in application code or a secure vault) | Yes. It protects the hashes if the database is stolen. |

**Salting in action:** two users both choose `password`, but each gets a different random salt:

| User | Salt | Salt + password hashed (SHA-256) |
|---|---|---|
| Alice | `a1b2c3d4` | `909d7d54d258831feffe6e4fa906c966...` |
| Bob | `f9e8d7c6` | `7815e96ce647447912477bde3cbfe4ab...` |

Same password, completely different hashes. A rainbow table built for plain `password` matches neither.

---

# 5. Hardware Keyloggers

A **hardware keylogger** is a **physical device** that secretly records **every keystroke** typed on a computer.

### How it works

1. **Physical interception:** it connects **in-line** between the keyboard and the computer (a hidden adapter on a USB or PS/2 port), or it's **built inside** the keyboard or cable.
2. **Data storage:** as you type, it intercepts the electrical signals and saves the raw text in its **own memory chip**.
3. **Retrieval:** these devices usually **aren't connected to the internet**, so the attacker must **physically return** to unplug the device or pull out the data.

### Common types

| Type | Description |
|---|---|
| **Inline adapters** | Placed between the keyboard cable and the USB or PS/2 port, often disguised as a normal connector |
| **Internal modifications** | Circuit boards or chips soldered **inside the keyboard** housing |
| **Wireless sniffers** | Intercept **unencrypted radio (RF) signals** from wireless keyboards |

### Key characteristics

| Characteristic | Why it matters |
|---|---|
| **OS-independent** | Works purely in hardware, so it doesn't rely on or interfere with Windows, macOS, or Linux |
| **Invisible to antivirus** | There's no malicious software or process running, so security software can't detect it |
| **Early capture** | Records from the moment the computer turns on, including **BIOS passwords** ([Week 1](Week-1-‐-Introduction-&-Computer-Architecture#bios-and-firmware)) and **full-disk encryption keys** |
| **Requires physical access** | Unlike software keyloggers (installed remotely through phishing or malware), the attacker must be at the computer to install **and** retrieve it |

### How to protect against them

- **Physical inspection:** regularly check the back of the computer, the USB ports, and keyboard cables for unfamiliar adapters or dongles.
- **Secure environments:** restrict physical access to workstations in public areas, offices, and labs.
- **Encrypted peripherals:** use trusted wireless keyboards with strong encryption (like **Bluetooth with modern pairing**), not unencrypted RF keyboards.

This is why **physical security** matters ([Week 12](Week-12-‐-Introduction-to-Computer-Security#physical-security)): antivirus can't find something that isn't software.

---

# 6. Digital Investigations

### Forensic science

The **National Institute of Standards and Technology (NIST)** defines **forensic science** as *the use of scientific methods or expertise to investigate crimes or examine evidence that might be presented in a court of law.* It's used worldwide to resolve civil disputes, enforce criminal laws and regulations fairly, and protect public health.

### Digital forensic science

**Digital forensics** is the **recovery, investigation, examination, and analysis of digital evidence**: any evidence in **electronic form**.
- **Data is evidence**, but data can be **ephemeral** (it can disappear quickly, like the contents of RAM when the power goes off. See [volatile memory in Week 1](Week-1-‐-Introduction-&-Computer-Architecture#main-memory-ram)).
- The job is **making statements of fact about data**.

### Where is the evidence?

- Phones
- Data networks
- Servers
- Wi-Fi connections
- Cameras
- Everyday electronic devices (possibly anything with a switch?)

### Example: what a phone might hold

| Evidence | What it can show |
|---|---|
| **Browser and app history** | What the user looked at and did |
| **Email messages** | When they were sent, to whom, and what they said |
| **Call records** | Who was called, and when |
| **Text messages** | What they said, and who they went to |
| **GPS and cell tower data** | Where the phone probably was |

Evidence can point either way:
- **Circumstantial evidence** suggests a fact indirectly (the phone was near the bank at the time of the robbery).
- **Exculpatory evidence** helps show someone **didn't** do it (the phone was across town).

### Types of digital investigations

| Type | What it covers |
|---|---|
| **Incident response** (hacks) | Investigating system compromises and other cyberattacks |
| **Criminal investigations** | Crimes involving devices. Computing is everywhere in society, so it's everywhere in crime: computers, phones, tablets, and network traffic are increasingly common evidence. |
| **Civil investigations** ("I'll see you in court!") | Electronic communication and digital documents. **Litigation hold:** a court order to **preserve** data. **E-discovery:** a court order to **turn over** digital information. |
| **Internal investigations** ("You're fired!") | Personnel issues within an organization |

### The investigation process

| Step | What happens |
|---|---|
| **1. Collect** | Gather and **preserve** evidence: image copies of drives, logs, traffic data, network flows, and **hashing** |
| **2. Examine** | Identify and extract the relevant data |
| **3. Analyze** | Determine how the data relates to the case, and whether it **proves or disproves** theories |
| **4. Report** | Document the findings and provide expert statements |

> **Hashing shows up again here.** Investigators hash a drive image when they collect it. If the hash still matches later, it proves the evidence **hasn't been changed**, which is the same "any change gives a different hash" property from [section 4](#hashing).

---

# 7. Labs

### Password hacking lab

<img src="images/week-13/lab-crack-zip.png" alt="Kali Linux desktop with a file named crack.zip" width="400">

<img src="images/week-13/lab-john.png" alt="Terminal running John the Ripper against a password-protected ZIP hash" width="550">

Working in **Kali Linux**, you use **John the Ripper** (`john`), a password-cracking tool, against the hash of a password-protected ZIP file (`crack.zip`). The output shows John trying its modes in order: "single" rules first, then a **wordlist** (a **dictionary attack**), then **incremental** (a **brute-force attack**). This is attacks #4 and #5 from [section 2](#2-how-passwords-get-attacked) in action. The ZIP uses **PBKDF2-SHA1**, one of the slow password hashes from [section 4](#hashing-algorithms).

> **Only use these tools on files and systems you own or have permission to test**, like the lab files.

### Lab: analyzing network traffic using Wireshark

**Scenario:** Jane and John Doe were arrested for bank robbery.
- A **traffic capture file** (`investigation2.pcap`) was acquired from John's employer.
- A **thumb drive** with **password-protected recipes** (`chocolate-treat-recipes.zip`) was found in Jane's possession.

**Task:** review the evidence. What can you find?

As is often the case in digital forensics, you'll need to dig through **lots of irrelevant data** to find what matters, and do some guesswork. **Wireshark** is a **network analyzer** (attack #8 from [section 2](#2-how-passwords-get-attacked)), and the network concepts from [Week 9](Week-9-‐-Network-Communications) (packets, protocols, TCP/UDP) are what you'll be reading.

---

*Sources: SYS-140 "P@sswords" and "Digital Investigations" slides · "Understanding How a Hardware Keylogger Works" handout · Charts from the course slides*
