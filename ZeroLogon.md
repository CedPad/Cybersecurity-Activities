# TryHackMe - ZeroLogon Room

🗒️ Walkthrough on the Lab and how `ZeroLogon` vulnerability that allows an attacker to go from Zero to Domain Admin  without any valid credentials.

---

<details> <summary><strong>The Zero Day Angle</strong></summary>

# About the vulnerability

0️⃣ Zero Logon is purely statistics based attack that abuses a feature within Microsoft NetLogon Remote Protocol (MS-NRPC), a critical authentication components of `Active Directory` that handles authentication for User and Machine accounts.

📌 In short-- the attack mainly focuses on a poor implementation of Cryptography.

# Abusing the Vulnerability

🖥️ Machine accounts often hold system level `privileges` which we can use for variety of things.

🗒️ Use Zero Logon to bypass authentication on the Domain Controller's Machine Account ▶️ Run `Secretdump.py` to dump credentials ▶️ Crack/Pass Domain Admin Hashes ▶️ Goal?? ▶️Profit

# Analyzing the MS-NRPC Logon Process

  
</details>




