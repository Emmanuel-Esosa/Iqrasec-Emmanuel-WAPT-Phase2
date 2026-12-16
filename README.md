# WAPT Internship Phase 2: Vulnerable Machine Deployment & Practical Penetration Testing

| Field | Detail |
|---|---|
| Intern | Emmanuel-Osagie Esosa Ifeoluwa |
| Program | IqraSec Academy: WAPT Internship, Phase 2 |
| Target | Metasploitable 2 |
| Assessment date | 7 December 2026 |
| Report date | 13 December 2026 |

## Disclaimer

This assessment was performed entirely within an isolated, personally owned virtual lab environment against Metasploitable 2, a machine intentionally built and distributed for penetration-testing practice. No systems outside this lab were accessed, scanned, or tested at any point. This report and its contents are for educational purposes as part of the IqraSec Academy WAPT Internship and must not be used against any system without explicit written authorization.

## 1.  Project Overview and Objective

For Phase 2 of the WAPT Internship, the task was to deploy an intentionally vulnerable machine in an isolated virtual lab, perform reconnaissance and enumeration, identify vulnerabilities, exploit the target to gain unauthorized access, and document the full process in a professional VAPT report.

The target selected was **Metasploitable 2**. The lab reused an existing VirtualBox environment originally built for a separate cybersecurity training, re-validated for this engagement.

## 2. Lab Setup and Network Configuration
The lab was configured using Oracle VirtualBox, with Kali Linux and Metasploitable 2 connected through a dedicated NAT Network named TSAcademyNet.

Kali Linux was configured with two active network adapters to support separate cybersecurity training environments. Adapter 1 (eth0) remained connected to the existing NatNetwork, while Adapter 2 (eth1) was connected to TSAcademyNet for this assessment. This allowed the existing training network configuration to remain unchanged while establishing connectivity with the Metasploitable 2 target, which was connected exclusively to TSAcademyNet with its second adapter disabled.

Both NAT Networks used the same IPv4 prefix (10.0.2.0/24), a configuration that could introduce routing ambiguity on the dual-homed Kali machine. During testing, the correct assessment interface was selected to establish connectivity with the target.

| Component | Detail |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Attacker machine | Kali Linux |
| Kali Adapter 1 (eth0) | NAT Network- NatNetwork |
| Kali Adapter 2 (eth1) | NAT Network- TSAcademyNet |
| Kali assessment IP | 10.0.2.4 (eth1, during Samba testing) |
| Target machine | Metasploitable 2 |
| Target IP | 10.0.2.10 (static) |
| Target Adapter 1 | NAT Network- TSAcademyNet |
| Target Adapter 2 | Disabled |


**Evidence 1: VirtualBox Network Settings (TSAcademyNet):**

<img width="1434" height="739" alt="TSacademy net" src="https://github.com/user-attachments/assets/d89375f5-c545-431b-afb0-de33494ce29a" />

<img width="1440" height="807" alt="NAT Network" src="https://github.com/user-attachments/assets/c400c36c-f942-4cf0-8e2d-ad34e586351a" />


## 3. Target Machine Details

| Attribute | Value |
|---|---|
| Name | Metasploitable 2 |
| IP address | 10.0.2.10 |
| Operating system | Ubuntu-based Linux, kernel 2.6.24 |
| Purpose | Intentionally vulnerable training target (VulnHub) |


**Evidence 2: Metasploitable Network Configuration:**
<img width="1440" height="743" alt="Metasploit net" src="https://github.com/user-attachments/assets/7af1d321-975f-4e85-95f0-d302738e5602" />


## 4. Scope and Methodology

**Scope:** Metasploitable 2 at 10.0.2.10, within the isolated TSAcademyNet NAT Network only. No host outside the lab was tested.

**Approach:** Reconnaissance → Enumeration → Exploitation → Post-exploitation / Reporting.

**Tools used:**

| Tool | Purpose |
|---|---|
| nmap | Service discovery (-sV) and vulnerability scripting (--script vuln) |
| ftp (CLI client) | Manually triggering the vsFTPd 2.3.4 backdoor |
| netcat (nc) | Manual exploitation of the resulting backdoor and bindshell listeners, outside of Metasploit |
| Metasploit Framework (msfconsole)  | Exploit execution (Samba usermap_script) |

## 5. Reconnaissance and Enumeration

An nmap service-version scan (nmap -sV 10.0.2.10) identified 23 open ports and services on the target, a number consistent with Metasploitable 2's intentionally insecure default build. A follow-up vulnerability scan (nmap --script vuln 10.0.2.10) flagged several of these services as having known, scriptable weaknesses, including an explicit VULNERABLE (Exploitable) result against the vsFTPd service.

**Evidence 3: Connectivity check (ping):**
<img width="1270" height="177" alt="ping -c" src="https://github.com/user-attachments/assets/5249d633-2b54-401d-879f-673d588ac94b" />


```
ping -c 3 10.0.2.10
```

**Evidence 4: nmap -sV full service scan (23 open ports identified):**
<img width="1434" height="658" alt="nmap sv" src="https://github.com/user-attachments/assets/ef576304-bf3b-42e7-8aa8-31cc47e3abe0" />


```
nmap -sV 10.0.2.10
```

**Evidence 5: nmap --script vuln scan (vsFTPd flagged VULNERABLE (Exploitable)):**
<img width="1440" height="743" alt="vuln scan" src="https://github.com/user-attachments/assets/bc9b52cf-c759-41e7-a695-239266fd4925" />



```
nmap --script vuln 10.0.2.10
```

> Raw scan output was saved to metasploitable_scan.txt and vuln_scan.txt for evidence and reference during write-up

## 6. Vulnerabilities Identified

14 reportable findings were identified in total.

| # | Finding (port / service) | CVE | Severity | Status |
|---|---|---|---|---|
| 1 | vsFTPd 2.3.4 backdoor (21/ftp) | CVE-2011-2523 | Critical | **Confirmed** |
| 2 | Root bindshell (1524/tcp) | No CVE (backdoor) | Critical | **Confirmed** |
| 3 | UnrealIRCd backdoor (6667/irc) | CVE-2010-2075 | Critical | Assessed |
| 4 | Java RMI default config RCE (1099) | RMI default config | Critical | Assessed |
| 5 | Samba usermap_script RCE (139, 445) | CVE-2007-2447 | High | **Confirmed** |
| 6 | Exposed MySQL and PostgreSQL (3306, 5432) | Weak/default creds | High | Assessed |
| 7 | World-readable NFS export (2049) | Misconfiguration | High | Assessed |
| 8 | VNC weak authentication (5900) | Weak credentials | High | Assessed |
| 9 | Tomcat default manager login (8180) | Default credentials | High | Assessed |
| 10 | Cleartext services: Telnet, rlogin, rsh, rexec | Insecure protocol | Medium | Assessed |
| 11 | Outdated software (OpenSSH, Apache, BIND, ProFTPd, Postfix) | Multiple | Medium | Assessed |
| 12 | Weak TLS/SSL (CCS Injection, POODLE, weak DH) | CVE-2014-0224/3566/4000 | Medium | Assessed |
| 13 | Web app issues (CSRF, phpinfo, phpMyAdmin, directory listing) | Misconfiguration | Medium | Assessed |
| 14 | Weak password hashing (MD5 in /etc/shadow) | Misconfiguration | Medium | Assessed |

## 7. Exploitation Methodology and Evidence
Three vulnerabilities were successfully exploited during the assessment, demonstrating three independent paths to root access. Each confirmed exploitation path is documented below, together with the method used and supporting evidence.

### Paths To Root Access

### 7.1 vsFTPd 2.3.4 Backdoor (CVE-2011-2523)

The vulnerability scan flagged the FTP service on port 21 as VULNERABLE (Exploitable). This version of vsFTPd contains a backdoor; sending a username ending in the sequence `:)` to the FTP service opens a listener on port 6200 that spawns a root shell to any client that connects to it.This was triggered manually, independently of nmap's own scripted check, as follows:

•    ftp 10.0.2.10: connect to the FTP service

•    Username: user:): the trailing smiley is the trigger

•    Password: (left blank / any value): the backdoor does not depend on authentication succeeding

**Evidence 6: FTP session with the trigger username submitted**
<img width="1426" height="278" alt="ftp" src="https://github.com/user-attachments/assets/2812f1d7-8193-444c-ab56-327057e91cff" />


With the trigger sent, a second terminal was used to connect to the resulting listener on port 6200 and confirm root access:

```
nc 10.0.2.10 6200
id
```

**Evidence 7: id executed through the backdoor shell, returning uid=0(root)**
<img width="1417" height="191" alt="nc id" src="https://github.com/user-attachments/assets/4a5f9e91-60f1-4e88-b518-1e4eb5494d37" />



### 7.2 Root Bindshell on Port 1524/tcp

Port 1524 was identified in the nmap scan as an open bindshell service, with nmap's service-detection banner identifying it as **"Metasploitable root shell"** (Evidence 4). This service provided a separate, unauthenticated root shell, independent of the vsFTPd backdoor discussed in Section 7.1.
The service was accessed directly using netcat:

```
nc 10.0.2.10 1524
```

The connection established an interactive root shell without requiring authentication. The resulting 'root@metasploitable:/#' prompt indicated that root access had been obtained. The commands id, whoami, and hostname were executed which confirmed full root control of the target system.

**Evidence 8: successful netcat connection and command outputs confirming root privileges on the Metasploitable target**

<img width="1440" height="263" alt="nc 1524" src="https://github.com/user-attachments/assets/edfa4937-9b93-434b-94a6-c56243cd55c9" />


### 7.3 Samba usermap_script RCE (CVE-2007-2447)

Samba services were identified on ports 139 and 445 during reconnaissance and service enumeration. Further investigation established that the Metasploitable 2 target had the vulnerable username map script configuration associated with CVE-2007-2447.

The vulnerability was tested using the Metasploit Framework's exploit/multi/samba/usermap_script module within the isolated lab environment.

During the initial attempt, the reverse connection was unsuccessful because the callback address was configured to an interface on a different network. After correcting the callback address to Kali's IP address on the shared TSAcademyNet interface (10.0.2.4), the exploit successfully established a command shell on the target (10.0.2.10).

The resulting shell was verified using identity-checking commands. The output confirmed:

* id: uid=0(root) gid=0(root)
* whoami: root

**Result**: The Samba vulnerability was successfully exploited, resulting in remote command execution with root privileges on the target.

**Evidence 9: Metasploit module configured: RHOSTS, RPORT and LHOST confirmed via show options before running** 

<img width="1440" height="743" alt="samba 1" src="https://github.com/user-attachments/assets/1933298a-3471-4add-8b09-2d87af5a3b5c" />

**Evidence 10: Command shell session opened; id returns uid=0(root) gid=0(root), whoami returns root**


<img width="1440" height="743" alt="samba 2" src="https://github.com/user-attachments/assets/cd7ab0e8-3d68-4b41-bdbc-43d9d4e05e90" />


### Post-Exploitation
This activity was conducted after obtaining root access and is documented as a post-exploitation observation, not as an additional path to root access.

### 7.4 Credential Disclosure via /etc/shadow

From the root shell obtained via the vsFTPd backdoor (7.1), `whoami` and `hostname` were run to confirm the session belonged to the target, followed by `cat /etc/shadow` to confirm the full extent of the compromise. The hashes are stored using the legacy, weak MD5 format (`$1$` prefix), which is itself reported separately as finding #14.

```
whoami
hostname
cat /etc/shadow
```

**Evidence 11: whoami, hostname, and the start of the /etc/shadow dump:**
<img width="1427" height="731" alt="etc shadow screensjot" src="https://github.com/user-attachments/assets/839d36e0-ce28-424a-b9db-5af1a012bede" />


**Evidence 12: /etc/shadow continued, showing password hashes for every local account:**
<img width="1432" height="746" alt="etc shadow continued" src="https://github.com/user-attachments/assets/fdd9e4ac-646d-4d03-89ab-c248e9b82b07" />


**Together, these findings demonstrate a complete, realistic attack chain: an unauthenticated attacker on the local network can reach root access through at least three independent paths (the vsFTPd backdoor, the port 1524 bindshell, and the Samba misconfiguration), and from root, disclose every credential stored on the host.**
 


## 8. Proof of Successful Compromise

| Command | Result |
|---|---|
| id | uid=0(root) gid=0(root): confirmed via vsFTPd backdoor, port 1524 bindshell and Samba usermap_script |
| whoami | root : confirmed via vsFTPd backdoor shell, port 1524 bindshell and Samba usermap_script shell |
| hostname | metasploitable |
| cat /etc/shadow | Returned password hashes for every local account |

## 9. Risk Assessment and Impact

**Overall risk rating: Critical.**

| Finding | Likelihood | Impact | Risk Rating |
|---|---|---|---|
| vsFTPd 2.3.4 backdoor | High | Full root compromise | Critical |
| Root bindshell (1524/tcp) | High | Full root compromise | Critical 
| Samba usermap_script RCE (139, 445)  | High | Full root compromise | Critical 
| /etc/shadow credential disclosure | High | Full credential exposure, offline cracking | Critical |

An unauthenticated attacker with network access to this host can obtain full root control in minutes, using at least two independent, trivially automatable methods. The practical impact of this level of access includes:

•    Complete read/write/execute control over the target system and all data stored on it.

•    Disclosure of every local account's password hash, enabling offline cracking and potential credential reuse against other systems.

•    Use of the compromised host as a pivot point to attack other systems reachable from it, extending the impact beyond the single host.

•    No audit trail or authentication barrier for any of the three backdoor/misconfiguration paths exploited, meaning compromise would likely go undetected without dedicated monitoring.

Likelihood is rated High for all four confirmed findings: each requires only network reachability and no credentials, authentication bypass, or user interaction.

## 10. Remediation Recommendations

1. **Patch Management**: Remove or upgrade all backdoored and outdated services (vsFTPd, UnrealIRCd, Samba, OpenSSH, Apache, BIND, ProFTPd).
2. **Secure Configuration / System Hardening** : Disable unneeded services (IRC, Java RMI, Telnet, rsh/rlogin/rexec); remove the port 1524 backdoor; rebuild from a known-clean baseline.
3. **Access Control** : Bind MySQL/PostgreSQL to localhost; lock down NFS exports; strong VNC authentication; remove default Tomcat credentials.
4. **Encryption** : Disable SSLv3 and weak ciphers; enforce modern TLS with 2048-bit+ Diffie-Hellman.
5. **Identity and Password Management** : Migrate password hashes to SHA-512; enforce complexity and rotation.

## 11. Conclusion and Lessons Learned

This assessment confirmed that Metasploitable 2 at 10.0.2.10 is critically exposed: an unauthenticated attacker on the same network segment can reach full root control through at least three independent paths in a matter of minutes, and from there disclose every credential on the system. The immediate priority for remediation is removal of the two outright backdoors (vsFTPd, port 1524) followed by the configuration and patch-management fixes above.


This was my first time manually triggering the vsFTPd backdoor via FTP and connecting to the resulting shell with netcat, rather than relying on an automated Metasploit module. Doing it by hand made it clearer what the module is actually doing under the hood, sending a crafted username to trigger the listener, then connecting to it separately to get the shell. It was also the first time exploiting a target end-to-end using the Metasploit Framework itself, via the Samba usermap_script module. That exploit taught a different lesson: automation doesn't remove the need to understand the network. The module defaulted LHOST to the wrong interface (10.0.0.2, a network Metasploitable couldn't reach), so the exploit "completed" without opening a session. Checking my own interface configuration with ifconfig and correcting LHOST to the shared network address was what actually got the shell open.


**Limitations:**
- Findings marked Confirmed were exploited live; the remainder are based on service version and configuration evidence and were not individually exploited.
- A small number of nmap vulnerability scripts errored during scanning (SQL injection, SMB regsvc-dos) and were treated as untested.
- Testing was confined to a single host within an intentionally vulnerable VirtualBox training environment. The target was connected to the TSAcademyNet NAT Network, and its outbound internet connectivity was not independently verified during the assessment. No external systems were included in the testing scope

## 12. AUTHOR

**Emmanuel-Osagie Esosa Ifeoluwa**

- **LinkedIn:** [https://www.linkedin.com/in/esosa-ifeoluwa-emmanuel-4b2364349](https://www.linkedin.com/in/esosa-ifeoluwa-emmanuel-4b2364349)


---




