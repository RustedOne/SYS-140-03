Week 12 introduces **computer security**: what vulnerabilities are, what happens when one is exploited (the CIA triad), how attackers work, how authentication and authorization keep people out, and why systems still get hacked anyway.

*Source: the "Introduction to Computer Security" slides.*

## Contents

1. [What Is Computer Security?](#1-what-is-computer-security)
2. [Vulnerabilities](#2-vulnerabilities)
3. [The CIA Triad](#3-the-cia-triad)
4. [How a Hack Happens](#4-how-a-hack-happens)
5. [Stopping Unwanted Access](#5-stopping-unwanted-access)
   - [Authentication: Who Are You?](#authentication-who-are-you)
   - [Authorization: What Are You Allowed to Do?](#authorization-what-are-you-allowed-to-do)
6. [Why Do Things Still Get Hacked?](#6-why-do-things-still-get-hacked)
7. [Layers of Defense](#7-layers-of-defense)
8. [Summary](#8-summary)

---

# 1. What Is Computer Security?

**Computer security** (also called **cybersecurity**) is protecting computer systems, software, networks, and related devices from **threats**: threats that **exploit vulnerabilities**.

| Term | Meaning |
|---|---|
| **Vulnerability** | A weakness in a system |
| **Threat** | Someone or something that could take advantage of a weakness |
| **Exploit** | The method or code that actually takes advantage of it |
| **Hacked** | Having a vulnerability **exploited** |

---

# 2. Vulnerabilities

A **vulnerability** is a **weakness**: a hacker's **foot in the door**. It can come from many directions.

| Vulnerability | What it means |
|---|---|
| **Misconfigurations** | Mistakes were made in how something was set up |
| **Unsecured access to back ends** | Servers or APIs reachable without proper protection |
| **Outdated or unpatched software** | Known bugs that were fixed in an update you didn't install, including operating systems |
| **Zero-day exploits** | Flaws that are **unknown or not fixed yet**. The vendor has had "zero days" to patch them. |
| **Weak credentials** | Bad password choices |
| **Stolen credentials** | Passwords taken by attackers, often through **phishing** |
| **Improper access control** | Users allowed to do more than they should ([section 5](#authorization-what-are-you-allowed-to-do)) |

---

# 3. The CIA Triad

<img src="images/week-12/cia-triad.png" alt="The CIA triad: a triangle with Confidentiality, Integrity, and Availability on its sides" width="260" align="right">

Exploiting a vulnerability can compromise any of three things. Together they're called the **CIA triad**:

| | Compromised means... | Examples |
|---|---|---|
| **Confidentiality** | Data is **seen by the wrong people** | Leaked documents, stolen records, breaking doctor-patient confidentiality |
| **Integrity** | Data is **altered** without permission. Any unauthorized change counts. | As simple as editing one file, or as bad as destroying drives or archives |
| **Availability** | A system **can't be reached** by the people who should control it | Can't log in (authenticate). Can't open a file. Ransomware, denial-of-service attacks. |

<br clear="right">

> Earlier weeks connect here. **RAID** ([Week 5](Week-5-‐-Secondary-Storage-&-RAID#7-raid)) protects **availability** when a drive fails, and **backups** like System Restore ([Week 7](Week-7-‐-System-Utilities-&-IO#the-tool-of-last-resort-backups)) help recover **integrity** after data is damaged.

---

# 4. How a Hack Happens

When a hacker hacks, they will:

1. **Find a vulnerability** in the target system
2. **Develop or obtain an exploit** that targets that vulnerability
3. **Deliver** the exploit to the target
4. **Execute** the exploit to gain access
5. **Achieve their objective:** steal data, install malware, or **escalate privileges** (gain more access) for the future

*(The slides' joke: Jacob Hacker, a Yale political science professor, is "completely unrelated to hacking.")*

---

# 5. Stopping Unwanted Access

<img src="images/week-12/authentication-vs-authorization.png" alt="Authentication asks who are you; authorization asks what are you allowed to do, where a user can edit but an admin can edit and delete" width="500">

| | Question | Example |
|---|---|---|
| **Authentication** | **Who are you?** | Logging in with a username and password |
| **Authorization** | **What are you allowed to do?** | A user can edit a file. An admin can edit **and** delete it. |

Authentication always comes first: the system has to know who you are before it can decide what you're allowed to do.

## Authentication: Who Are You?

**Authentication = name + secret.** How do you know who's using a machine? There are three kinds of secret, called **factors**:

| Factor | Examples |
|---|---|
| **Something you know** | Passwords, PINs, secret questions |
| **Something you have** | Key cards, password generators (authenticator apps), a code sent to your email account or phone |
| **Something you are** | **Biometrics:** fingerprints, iris scans, facial recognition |

**MFA (multi-factor authentication)** requires **two or more different factors**, like a password **plus** a code from your phone. A stolen password alone isn't enough to get in.

> **Note:** Two passwords is still just *one* factor (both are something you know). MFA means combining different kinds.

## Authorization: What Are You Allowed to Do?

Which user is allowed to access or modify which resources?

- Which **files** can a user **open? Modify? Delete? Execute?**
- Can a user **add devices**?
- Can a user **modify the operating system**?

A good rule is **least privilege**: give each user only the access they need for their job. That's why Windows asks before something runs as **Administrator**, and Linux uses **`sudo`** ([Week 11](Week-11-‐-Introduction-to-Linux#step-1-update-ubuntu-from-the-terminal)).

---

# 6. Why Do Things Still Get Hacked?

Passwords are set. MFA is on. Authorization is correct. **Bad actors still win!** Why?

### Operating system flaws and unpatched software

<img src="images/week-12/windows-update.png" alt="Windows update screen: Configuring update for Windows 10, 5% complete, do not turn off your computer" width="380">

- Missed updates
- **Unpatched software is the source of MANY hacks.**
- **Update everything, always!** At least install the **security updates**.

### Misconfigurations

- Settings **not compatible** with the environment
- Changes made, but configurations **not updated** to match
- **Permissions** set incorrectly
- **Encryption** not set correctly
- **Defaults not changed!!** (Default passwords and settings are publicly known.)

---

# 7. Layers of Defense

No single protection is enough, so security is built in **layers**.

### Network security: firewalls

<img src="images/week-12/firewall.png" alt="A firewall standing between a local network (LAN) of computers and the wider network (WAN)" width="450">

A **firewall** sits between your network (**LAN**) and the outside (**WAN**). It:

- **Filters and monitors** network traffic based on **rules**
- **Blocks unauthorized access** attempts from outside the network
- **Controls** what traffic enters and leaves the network
- Is an **essential security layer, but not foolproof**

(See [Network Hardware](Week-9-‐-Network-Communications#7-network-hardware) and [Types of Networks](Week-9-‐-Network-Communications#1-types-of-networks) in Week 9.)

### Physical security

If someone can touch the machine, many other protections can be bypassed.

- **Locked doors**
- **Cameras**
- **Attack dogs**
- **Intrusion Detection Systems (IDS):** programs that monitor your systems for bad behavior

> **Clarification:** The slides list IDS under physical security. The IDS they describe ("programs that monitor your systems") is a **software/network** defense. Physical security has its own intrusion detection too, like **door sensors and alarm systems**.

### Extra security software

**Anti-malware programs** monitor your system for malware and send **alerts**. Examples include **Windows Defender** (built into Windows) and third-party tools like ESET. Windows also has the **Malicious Software Removal Tool** ([Week 7](Week-7-‐-System-Utilities-&-IO#security--maintenance)).

### Defenses at a glance

| Layer | Protects against | Examples |
|---|---|---|
| **Authentication** | Strangers getting in | Passwords, MFA, biometrics |
| **Authorization** | Users doing too much | File permissions, admin rights |
| **Software security** | Known bugs being exploited | Updates and patches, anti-malware |
| **Configuration** | Mistakes and defaults | Changing default passwords, correct permissions and encryption |
| **Network security** | Attacks over the network | Firewalls, IDS |
| **Physical security** | Hands-on access | Locks, cameras, alarms, (dogs) |

---

# 8. Summary

| How hackers get in | How it's avoided |
|---|---|
| **Vulnerabilities** and **exploits** are the ways hackers compromise the **confidentiality**, **integrity**, and **availability** of data. | **Authentication**, **authorization**, **network security**, **software security**, and **physical security** are how exploitation is avoided. |
