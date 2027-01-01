<h2> ⚔️ Common Attacks </h2>

<details>  <summary ><strong>✉️🪝Social Engineering: Phishing.</strong></summary> 

# 1. Social Engineering

🔸 Social engineering is the term used to describe any cyberattacks where a human is the target. Social engineering is a vast topic, encompassing any attack that relies on tricking humans into giving the attacker access, rather than attacking the technology directly.

## Staying Safe from Social Engineering Attacks

📍 Always make sure to set up `multiple forms of authentication`, and ensure that providers respect these.

📍 Never plug external media (e.g USBs/CDs,etc) into a computer that you care about or that is connected to any other device.

📍 Always insist on proof of identity when a stranger calls or messages you claiming to work for a company whose services you use.

# 2. Phishing

🔸 Phishing is one of the most common cyber attack types employed by scammers and bad actors, targeting individuals and businesses indiscriminately.

📍 **Phishing** specifically describes attacks whereby a scammer or other attacker tricks a victim into opening a malicious webpage by `sending` them a text messages, **emails**.

| | |
|---|---|
|**Smishing**| phishing over `SMS`|
|**Vishing**| phishing over `voice chat`|

## There are three primary types of phishing attacks:

| | |
|---|---|
|**General Phishing** | A simple, mass phishing attack which doesn't target anyone in particular, although they may aim for large groups (e.g. PayPal users, or Amazon customers). |
|**Spear-phishing** | Spear-phishing aims for an individual or small group (e.g. employees of a specific company). |
|**Whaling** | Whaling targets high-value individuals (e.g. CEO, Executives in a target company).

## Identifying Phishing Attacks

🔸 The best way to identify a phishing email is simply keep your eyes open and look for anything suspicious.

📍 Domain name for malicious site will usually be similar (**but never idenetical**) to the domain used by the legitimate website. 

|||
|---|---|
|**Suspicious Domain Name** | https://royalmai`1`.co.uk |
|**Supposed Domain Name** | https://royalmail.co.uk |

📌 By exchanging the final `l` for number `one`, the scammers were able to successfully register a domain that looked almost identical to the domain name of their cloned website.

📍**Hovering** your mouse over the link in a desktop application - the real link should appear at the bottom of the screen. https://tryhackme.com 

## Staying Safe from Phishing Attacks

|||
|---|---|
|Delete `unkown` or `untrusted` emails without opening them. |
|`Never` open **attachments** from untrusted emails. | 
|`Do not click` on embedded `links` in emails or messages. |
|`Always` make sure that your device and antivirus software are up-to-date. |
|Avoid making your `personal information` public if possible. |

</details>

---

<details><summary><strong>💻🔒 Ransomware </strong> </summary>

🔸**Malware** can be defined as any software designed to perform malicious actions on behalf of an attacker. 

📌 Malware is often used to perform a set of tasks referred to as `Command and Control` or C2. C@ malware connects back to a waiting server and allows an attacker to control the infected system remotely (e.g. keylogging).

---

# Ransomware

🔸A specialized class of malware: `ransomware` is used to infect as many system as possible, `encrypting` the data on the devices and holding it to `ransom`.

📌 The goal of a ransomware attack is make data inaccessible as possible by encrypting it with a key known only to the attacker.

## Delivery Methods

🏖️ An attacker may send an email containing a Microsoft file that contains a malicious macro. This will not run by default unless the user clicks the `Enable Content` button.

<p align="center">
  <img width="600" height="178" alt="image" src="https://github.com/user-attachments/assets/b883c623-8c2b-4024-a914-93ce84b595e0" />

</p>

📍 The attacker may send the file as a compiled `.exe`, a `PDF`, a `.ps1` PowerShell Script or `.bat` Batch script. There are `many different ways` and formats in which attackers can send code to a victim.

⚠️ Once the code is executed the infection begins.

## 🧷 Staying Safe

|||
|---|---|
|Always accept `updates` and patches when offered | Software like `Operating System Updates` |
|`Never` click on suspicious links | Emails, file attachments, and messages that looks suspicious. |
|Always be on the `lookout` for people trying to get you to download or run files ||
|Never `plug unknown` media devices (USB devices) into computers ||
|Always `back-up` important data | |
|Make sure your antivirus software is always `up-to-data` and `activated` ||

</details>

---

<details> <summary><strong> 🔐 Passwords and Authentication </strong></summary>

# What makes a Strong Password?

🔸 A commonly used `pattern` use a name/location, followed by a year, followed by an exclamation mark. For example: `Gaereth2012!`

🔸 By using a `passphrase` rather than a traditional password, the password is significantly longer while still retaining some of the more complex elements. 

📌 Current best practices lean more towards length than complexity. For example: Vim_is_obviously_thebest_texteditor.

# What makes a Weak Password?

🔸 A password is weak if it relies on personal details, short length, or reuse across multiple accounts—even if it meets standard complexity rules (like mixing uppercase letters, numbers, and symbols). 

Example: `Gareth2012!`

# Password Attacks

|Local Attacks (Offline)|Remote Attacks (Online)|
|---|---|
| **Brute Force**: Testing every possible `random character` combination until one `matches` the stolen hash.| **Online Brute Force**: `Repeatedly guessing` passwords for known usernames directly on the `login page`.|
|**Dictionary Attacks**: Testing a pre-made list (wordlist) of common passwords. | **Credential Stuffing**: Taking leaked `username-and-password` pair from one `data breach` and testing them on other websites to `exploit password reuse`. |
|**Hybrid Attack**: Taking a wordlist and modify words, like changing `password` to `P@ssword1` ||


  
</details>

---

<h2>🛡️ Staying Safe</h2>

<details> <summary><strong>🛡️🔑 Multi-Factor Authentication and Password Managers</strong></summary>

# Multi-Factor Authentication (MFA)

🔸`MFA` is a term used to describe any authentication process where you need more than one thing to login. 

## There are three main factors implementing MFA:

|||
|---|---|
|**Something you have**| A `smart card`, your bank asking to insert your card and enter PIN before allowing access - this is the same principle|
|**Something you know**| A password|
|**Something you are** | `Biometric data` such as fingerprint |

# Password Managers and Generating Strong Passwords

🔸 `Password managers` provide a safe space to store your passwords. They store passwords in **vaults**: encrypted storage either locally on your own device, or as an online service.

🔸These vaults are accessed using a `master password` - the only password you need to remember - or biometric data.

📌 Some common password managers include:<br> 🔸`1Password`<br>🔸LastPass<br>🔸`KeePass`<br>🔸Bitwarden


</details>

---

<details> <summary><strong>🛡️🏘️ Public Network Safety </strong></summary>

# The Problem 

🔸 Public Wi-Fi, while incredibly handy, also gives an attacker ideal opportunities to attack other users device or simply intercept and record traffic to steal sensitive information.

# The Solution

🔸 `V`irtual `P`rivate `N`etwork (VPNs) encrypt all traffic leaving and re-entering your machine, rendering any interception techniques useless as the intercepted data will simply look gibberish.

⚠️ **Free** VPNs tend not to provide the best security and often `harvest` your **data** themselves to make a `profit`.

# Website Connectivity Security

🔸 Websites should always use encrypted connection (HTTPS) so attackers cannot spy on or alter your data. Most Browsers is represented by a `padlock` to the left of the `search bar`.

<p align="center">
  <img width="268" height="38" alt="image" src="https://github.com/user-attachments/assets/6473add0-199a-46eb-b9d0-10884fa70545" />

</p>

📌 **Note**: The presence of the `padlock` indicates that the `connection` is secure; it does **not** guarantee that the website itself is `safe`.

📌 In other words: if the icon is anything other than a regular padlock, **do not trust that connection is secure**.
  
</details>

---

<details> <summary><strong>:☁️🔄 Backup</strong></summary>

🔸Backups are arguably the single most important defensive measure you can take to protect your data. There are also many software solutions available to help automate backups and take the pain out of restoration.

# The Golden 3,2,1 Rule

|||
|---|---|
| 3️📄 | You should always keep at least `three` **up-to-date** copies of your data; this can include the original copy. |
|2️ 💾 | Backups should be stored on at least `two` **different storage mediums**; for example: a cloud backup and a USB device.|
|1 ☁️ | One (or more) backups should be stored `"off-site"`. Cloud services such as Google Drive are ideal for personal use in this regard. |

  
</details>

---

<details> <summary><strong>💻🔄 Update and Patches</strong></summary>

# Software Updates

🔸 Updates are an essential parts of a software development lifecycle; they allow developers to add new features, fix bugs and otherwise simply alter aspects of the product. 

🩹 Developers usually release special updates called `patches` that contain a **fix for a vulnerability** on the security issue.

🗒️ A software patch is an official, permanent fix released by the vendor to resolve a specific bug or security vulnerability in existing code.


# Antivirus Updates

📌 When new malware is discovered, it gets sent around antivirus vendors who generate a `signature` that identifies this particular piece of malicious software. These signatures are then distributed to every device on the planet that uses the antivirus software, ensuring that your installed antivirus solution is `kept up-to-date` on all the latest (known) malware.

🗒️ if the antivirus wants to update, let it!

</details>

---

<h2> ℹ️ Conclusion</h2>

🗒️ To conclude: there are many different options for a malicious attacker to target both individuals and sweeping groups; however, there are remediations for every attack. 

















