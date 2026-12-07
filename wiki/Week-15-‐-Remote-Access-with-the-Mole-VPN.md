Week 15 covers **remote access to the Cyber.Local lab environment** through Champlain College's **Mole VPN**. It includes what a VPN is, installing the OpenVPN Connect client, importing your profile, editing the **hosts file** so `prox01.cyber.local` resolves, and checking the connection works. *(There is no Week 14.)*

*Source: the "SOP: Cyber.Local Mole VPN Access" document. SOP stands for Standard Operating Procedure.*

## Contents

1. [What Is a VPN, and Why Use One Here?](#1-what-is-a-vpn-and-why-use-one-here)
2. [Step 1: Install the VPN Client](#2-step-1-install-the-vpn-client)
3. [Step 2: Install Your User Profile](#3-step-2-install-your-user-profile)
4. [Step 3: Modify the Hosts File](#4-step-3-modify-the-hosts-file)
5. [Step 4: Verify the VPN Works](#5-step-4-verify-the-vpn-works)
6. [Quick Reference](#6-quick-reference)

---

# 1. What Is a VPN, and Why Use One Here?

A **VPN (Virtual Private Network)** creates an **encrypted tunnel** from your computer to another network over the internet. Once it's connected, your computer acts as if it's **plugged into that network**, so you can reach resources that are normally only available on-site.

**Why use the Mole VPN?**
- To reach **Cyber.Local** resources (like the Proxmox server `prox01.cyber.local`) when you're **working remotely**.
- As an **alternative to ViewPortal/VMware Horizon**. The VPN can perform **better**, because you aren't reaching the network through multiple virtual machines.

| | **Mole VPN** | **ViewPortal / VMware Horizon** |
|---|---|---|
| How it works | Your own computer joins the network through an encrypted tunnel | You remote into a virtual desktop that's already on the network |
| Performance | Usually better (one hop) | Can be slower (going through multiple VMs) |
| Setup | One-time install and profile import | Just log in through the browser or client |

The software is **OpenVPN**: the college runs an **OpenVPN Access Server** at `mole.champlain.edu`, and you install the **OpenVPN Connect** client.

> **Note:** This guide is written for **Windows**, but the process is similar on **macOS** and **Linux**.

---

# 2. Step 1: Install the VPN Client

**1. Sign in to the Access Server.** Go to **[https://mole.champlain.edu](https://mole.champlain.edu)** and sign in with your **Champlain College student credentials**.

<img src="images/week-15/mole-login.png" alt="OpenVPN Access Server user login page with username and password fields" width="320">

**2. Download the client.** Choose the VPN client that fits your device. On Windows, select the **"OpenVPN Connect"** Windows 10/11 installer.

<img src="images/week-15/download-openvpn-connect.png" alt="OpenVPN Access Server download page with the OpenVPN Connect installer for Windows highlighted" width="350">

**3. Install it.** After installing, you should see your VPN profiles in the **OpenVPN Connect** panel:

<img src="images/week-15/openvpn-connect-default.png" alt="OpenVPN Connect Profiles panel showing a disconnected Default Profile" width="380">

### If Windows blocks the installer

**The Microsoft Store blocks it:** you may need to allow apps from outside the Store.
- **Settings → Apps → Apps & features → "Choose where to get apps" → Anywhere**
- *(On Windows 11 this is under **Settings → Apps → Advanced app settings**.)*

<img src="images/week-15/apps-from-anywhere.png" alt="Windows Settings, Apps and features, with Choose where to get apps set to Anywhere" width="500">

**Windows Defender SmartScreen blocks it:** select **"More info"**, then click **"Run anyway."**

<img src="images/week-15/smartscreen-more-info.png" alt="Windows protected your PC dialog from Microsoft Defender SmartScreen, with the More info link highlighted" width="350">

> **Security note:** Only bypass these protections for an installer you downloaded yourself from **mole.champlain.edu**. They exist to stop unknown programs ([Week 12: unpatched software and malware](Week-12-‐-Introduction-to-Computer-Security#6-why-do-things-still-get-hacked)). Consider switching "Choose where to get apps" back afterward.

---

# 3. Step 2: Install Your User Profile

A **profile** (an `.ovpn` file) tells the client **which server to connect to** and holds the keys that identify you.

**1. Download your profile.** Go back to the OpenVPN Access Server portal and, under **Available Connection Profiles**, download **"Yourself (user-locked profile)."**

<img src="images/week-15/download-user-profile.png" alt="Access Server page with Yourself (user-locked profile) highlighted under Available Connection Profiles" width="300">

It downloads as a **`profile-##.ovpn`** file.

**2. Import it into OpenVPN Connect.**
- Click the orange **"+"** at the bottom of the panel.
- Choose **"Upload File"**.
- Select your downloaded `.ovpn` profile.

<img src="images/week-15/import-profile.png" alt="OpenVPN Connect Import Profile screen on the Upload File tab: drag and drop to upload an .OVPN profile, or browse" width="330">

**3. Rename it (optional).** Your new Cyber.Local profile now appears in the list. Feel free to rename it.

<img src="images/week-15/profile-list.png" alt="OpenVPN Connect Profiles list showing a renamed profile, The Cooler Cyber.Local VPN Profile, above the Default Profile" width="380">

> **Keep your profile private.** It's **user-locked**: tied to your account. Don't share the `.ovpn` file or post it anywhere, including in a repo.

---

# 4. Step 3: Modify the Hosts File

The **hosts file** resolves **hostnames into IP addresses** on your own computer. It's essentially your system's **local DNS**, and it's checked **before** asking a DNS server (step 2 of the lookup in [Week 9: IP Addresses and DNS](Week-9-‐-Network-Communications#9-ip-addresses-and-dns)). Adding an entry lets your computer find `prox01.cyber.local`.

### Where the hosts file is

| OS | Location |
|---|---|
| **Windows 10/11** | `C:\Windows\System32\drivers\etc\hosts` |
| **Linux** | `/etc/hosts` |
| **macOS** | `/private/etc/hosts` |

### Edit it (Windows)

1. Run **Notepad as Administrator** (right-click → Run as administrator). The file is protected, so a normal Notepad can't save it.
2. Open the hosts file at the location above. *(In the Open dialog, change "Text Documents" to **"All Files"**, since the file has no extension.)*
3. Add this line, then save:

```text
192.168.4.2     prox01.cyber.local     # Cyber.Local Proxmox Server
```

| Part | Meaning |
|---|---|
| `192.168.4.2` | The server's IP address. It's a **private** address, only reachable on the Cyber.Local network (that's why you need the VPN). |
| `prox01.cyber.local` | The hostname you'll type |
| `# Cyber.Local Proxmox Server` | A comment. Anything after `#` is ignored. |

The finished hosts file should look like this:

<img src="images/week-15/hosts-file-entry.png" alt="The Windows hosts file in Notepad with the new line 192.168.4.2 prox01.cyber.local highlighted" width="550">

On **Linux or macOS**, use `sudo` to edit it (see [Week 11](Week-11-‐-Introduction-to-Linux#6-linux-command-cheat-sheet)), for example `sudo nano /etc/hosts`.

---

# 5. Step 4: Verify the VPN Works

1. Open the **OpenVPN Connect** panel.
2. **Toggle on** your new Cyber.Local profile.
3. Enter your **Champlain student credentials** when asked.

A successful connection looks like this:

<img src="images/week-15/vpn-connected.png" alt="OpenVPN Connect showing the Cyber.Local VPN profile connected, with connection stats for bytes in and out" width="260">

You should now be able to connect to **`prox01.cyber.local`** through the VPN.

> **Not working?** Try `ping prox01.cyber.local` in Command Prompt. If it shows `192.168.4.2`, the hosts file is working. If the ping times out, check that the VPN is toggled on.

---

# 6. Quick Reference

| Step | What to do |
|:-:|---|
| 1 | Sign in at **mole.champlain.edu** with your Champlain credentials |
| 2 | Download and install **OpenVPN Connect** (allow it past the Store/SmartScreen if needed) |
| 3 | Download your **user-locked profile** (`profile-##.ovpn`) |
| 4 | Import it: **"+" → Upload File** |
| 5 | Edit the **hosts file** as Administrator: add `192.168.4.2 prox01.cyber.local` |
| 6 | **Toggle on** the profile and sign in |
| 7 | Browse to **prox01.cyber.local** |
