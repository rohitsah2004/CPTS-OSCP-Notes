# Lab 003 — FTP Enumeration (InFreight FTP v1.1)

| Field | Details |
|---|---|
| **Track** | CPTS / OSCP practical |
| **Service** | FTP on TCP/21 |
| **Banner/software** | InFreight FTP v1.1 |
| **Status** | ✅ Enumeration steps reported complete; flag identified, **not confirmed retrieved** |
| **Scope** | Authorized practice system |
| **Detailed theory** | [FTP Enumeration](../Topics-for-Studies/FTP-Enumeration.md) |
| **Cheatsheet** | [FTP commands](../Cheatsheets/ftp-enumeration-commands.md) |

[← Labs index](README.md) · [← Home](../README.md)

## 1. Objective

Enumerate an FTP service, identify the server and access controls, test anonymous authentication, inspect directory listings and identify potentially interesting files.

## 2. Evidence and completed steps

Based on the provided practice summary:

| Step | Reported result | Confidence / evidence |
|---|---|---|
| Identify service | FTP listening on port `21` | Reported completed |
| Fingerprint FTP daemon | InFreight FTP v1.1 | Reported identified |
| Manual banner grabbing | Performed | Reported completed |
| Troubleshoot Nmap connectivity | Performed | Reported completed; exact errors not supplied |
| Test anonymous authentication | Successful login | Reported completed |
| List files and permissions | Hidden files and permissions examined | Reported completed |
| Locate target file | `flag.txt` located | Filename reported; file contents not supplied |

**Important distinction:** The notes say `flag.txt` was **located**, not that its contents were downloaded, read, or submitted. The document therefore does not claim flag capture.

## 3. Relevant enumeration commands

The accompanying study notes supply the following examples. They are retained as **study reference commands**; exact commands executed in this practice session were not included in the recorded results.

### Initial service discovery

```bash
nmap -p21 -sV -sC TARGET
nmap -p21 --script ftp-anon TARGET
nmap -p21 --script ftp-syst TARGET
nmap -p21 -sV -sC --script-trace TARGET
```

### Manual greeting and connection checks

```bash
nc -nv TARGET 21
telnet TARGET 21
```

### FTP session and file listing

```text
ftp TARGET
user anonymous
status
debug
trace
ls
ls -alh
ls -R
pwd
cd
get flag.txt
bye
```

**Do not confuse the reference command `get flag.txt` with observed proof that this command was run.**

## 4. Interpretation

- Anonymous authentication succeeded, indicating the service permitted access without a named account in the reported session.
- File and permission listings can reveal data exposure and whether directory access is broader than intended.
- The server identified as `InFreight FTP v1.1` despite Nmap connectivity/fingerprinting difficulties; manual service checks were valuable.
- Discovering a file named `flag.txt` is an enumeration milestone but not the same as retrieving and verifying its contents.

## 5. Not yet tested / not supplied

- [ ] Exact target IP address and full terminal transcript
- [ ] Anonymous login response codes and detailed directory listing
- [ ] Actual contents or verification of `flag.txt`
- [ ] Controlled upload permission test using `put`
- [ ] Recursive bulk download, only if permitted
- [ ] FTP explicit TLS certificate probe

These are missing evidence or unperformed checks, **not presumed failures**.

## 6. Lessons learned

1. Use both automated enumeration and manual network interaction when a tool has trouble identifying a service.
2. Never assume anonymous login grants write permission.
3. Distinguish server access, directory listing, file discovery and verified file retrieval.
4. FTP can have separate network paths for the control and data channels, which explains some connection issues.
5. Save exact commands and evidence next time so errors and outcomes can be reproduced.

## 7. Related material

- [Complete FTP Enumeration study guide](../Topics-for-Studies/FTP-Enumeration.md)
- [FTP command cheatsheet](../Cheatsheets/ftp-enumeration-commands.md)
- [File Transfer methods](../Topics-for-Studies/File-Transfers.md)
