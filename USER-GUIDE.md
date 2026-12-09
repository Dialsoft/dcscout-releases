# DC Scout user guide

DC Scout checks a Windows domain controller for signs of compromise. It reads the DC's event logs, its settings and Active Directory, then looks for the traces attackers leave behind. Each finding comes with a plain-English explanation and what to do about it.

**DC Scout only reads. It never changes anything on the server.**

## Quick start

1. Copy `DCScout.exe` to the domain controller, into any folder (for example `C:\Tools\DCScout`). There is nothing to install. It uses the .NET Framework 4.5 that is already built into Windows Server 2012 R2 and newer.
2. Right-click it and choose **Run as administrator**. The Security log needs administrator rights.
3. Leave **This computer** selected and press **Scan** (or F5).
4. Read the colored verdict, then click each finding, starting at the top (worst first).
5. Press **Save report** to keep an HTML copy and a CSV you can email or file.

Press **Demo** at any time to see what a real attack looks like in DC Scout, using made-up data.

## Where to read events from

| Source | When to use it |
|---|---|
| **This computer** | Run DC Scout on the DC itself. This is the fullest check: logs, server settings and backdoors, Active Directory and audit policy. |
| **Remote DC** | Run DC Scout on your own PC while logged on as a Domain Admin, and type the DC's name. It reads the DC's logs over the network and checks AD. The DC's firewall must allow *Remote Event Log Management*. Server settings are not checked in this mode. |
| **Saved .evtx files** | Analyze log files copied off a DC, for when you'd rather not run anything on a server that may be compromised. To export them on the DC: `wevtutil epl Security C:\temp\Security.evtx` (repeat for System, Application, Directory Service, DNS Server). The look-back window is counted from the newest event in each file. |

## What the colors mean

| Severity | Meaning |
|---|---|
| **Critical** | Clear signs an attacker has been here: logs cleared, DCSync, a brand-new account made Domain Admin, attack tools, a sticky-keys backdoor, RDP from the internet. **Act today**, and consider isolating the DC and calling in incident-response help. |
| **High** | Suspicious activity, or a serious weakness that attackers use: password spraying, Kerberoastable admin accounts, unknown password-filter DLLs, out-of-support Windows. |
| **Medium** | Things to confirm (new accounts, services or tasks) and weaknesses worth fixing soon. |
| **Low** | Hardening advice and minor items. |
| **Info** | Lists to review: who the admins are, what starts automatically, recently created accounts, RDP logons. |

## A clean result is only as good as the logs

After every scan, check these two tabs:

- **Log Coverage** shows how far back each log goes. Busy DCs often keep only hours or a few days in the Security log, so an attack from last month is invisible if the log starts yesterday. Raise the Security log size to 1-4 GB.
- **Audit Policy** lists, in red, the event types the DC isn't recording. For example, DCSync can only be detected if *Directory Service Access* is audited.

DC Scout adds to your EDR (SentinelOne, Huntress); it doesn't replace it. Their consoles keep history after the server's own logs have rolled over.

## What DC Scout looks for

- **Covering tracks:** cleared logs, audit policy changes, security services stopped or disabled, clock changes.
- **Password attacks:**
  - spraying (one source trying many accounts) and brute force
  - failed and successful logons from internet addresses
  - a successful logon right after spraying
  - lockouts
- **Kerberos attacks:** Kerberoasting (many RC4 service tickets), AS-REP roasting, weak RC4 tickets.
- **Account changes:**
  - new accounts, and members added to admin groups (Critical when the account is brand new)
  - re-enabled accounts
  - computer accounts renamed to drop the `$` (the noPac attack)
  - SID history, the DSRM password, trusts and domain policy
- **Directory attacks:**
  - DCSync, and changes to AdminSDHolder
  - delegation (RBCD) and shadow-credential changes
  - GPO edits, and DnsAdmins loading a DLL into DNS
  - copies of the AD database (ntds.dit), and unsigned LDAP
- **Execution:**
  - new or suspicious services (PsExec and similar tools) and scheduled tasks
  - attack tools in command lines, and suspicious PowerShell
  - programs reading LSASS memory (needs Sysmon), and Defender detections
- **Netlogon:** Zerologon attempts.
- **Remote access:** RDP logons, RDP from the internet, logons outside business hours, pass-the-hash style logons.
- **Server checks:**
  - Windows support status and how long since the last patch
  - password-stealing settings: WDigest, and unknown LSA / password-filter packages
  - sticky-keys backdoors, plus Winlogon and Run-key start-up entries
  - services and tasks that run from odd places
  - network hardening: Print Spooler, SMBv1, Zerologon settings, LDAP signing, NTLM level
  - logging: command-line and PowerShell logging, audit policy
- **Active Directory:**
  - who is in the admin groups
  - accounts that can be AS-REP roasted, and admin accounts that can be Kerberoasted
  - risky account settings: SID history, reversible encryption, the blank-password flag, an enabled Guest account
  - delegation risks: unconstrained delegation, and delegation configured on a DC
  - who can join computers to the domain (machine account quota), and the krbtgt password's age
  - recently created accounts, and accounts holding unexpected DCSync rights
  - recent AdminSDHolder and GPO changes

## Tuning

Every threshold and list is on the **Settings** tab, with an explanation for each one. Changes save instantly to `DCScout.ini` next to the program and apply to the next scan. The most useful ones:

- **Trusted service / task keywords** – your RMM and security tools, so their services show up as Info.
- **Trusted networks** – your own public IP ranges (remote offices, VPN exits), so they aren't reported as internet addresses.
- **Ignored rules** – after you've reviewed a finding, right-click it and choose **Ignore this rule**.

## Running it on a schedule (no window)

```
DCScout.exe /scan /days 1 /out D:\DCScoutReports
```

Other options are `/remote DC01`, `/evtx C:\Logs`, `/set SprayAccounts=15` and `/demo`. The exit code tells a scheduled task or RMM script what was found, so it can alert on it:

| Exit code | Meaning |
|---|---|
| 2 | Critical findings |
| 1 | High findings |
| 0 | Nothing serious |
| 3 | Error |

## If you find something Critical

1. Don't panic, and don't reboot. Memory and logs are evidence.
2. Save the report.
3. Check your EDR console for the same time period.
4. Disable the accounts involved and isolate any source computers.
5. For DCSync, copies of ntds.dit or unknown admins, assume every password has been stolen. Plan a krbtgt double reset and a full password reset, and consider professional incident response.

## Updates

DC Scout checks `github.com/Dialsoft/dcscout-releases` at start-up (you can turn this off on the Settings tab). When a newer version exists, a yellow bar offers **Update now**. The download's SHA-256 fingerprint is verified before it replaces the program. Domain controllers often have no internet access; in that case, download the new `DCScout.exe` on another PC and copy it over.
