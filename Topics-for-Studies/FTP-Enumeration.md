# FTP Enumeration — Complete Study Notes

| Field | Details |
|---|---|
| **Category** | Network Service Footprinting |
| **Protocol** | FTP (TCP/21), contrasted with TFTP (UDP/69) |
| **Core tools** | Nmap, FTP client, Netcat, Telnet, OpenSSL, wget |
| **Study status** | Concepts documented; FTP enumeration practiced |
| **Related lab** | [FTP enumeration — InFreight FTP v1.1](../Labs/003-ftp-enumeration-infreight.md) |

[← All topics](README.md) · [FTP commands cheatsheet](../Cheatsheets/ftp-enumeration-commands.md) · [Lab report](../Labs/003-ftp-enumeration-infreight.md)

## Quick navigation

1. [Fundamentals](#1-ftp-fundamentals)
2. [Interactive FTP enumeration](#2-ftp-enumeration-commands)
3. [vsFTPd configurations](#3-vsftpd-configurations-and-security)
4. [Nmap footprinting](#4-footprinting-with-nmap)
5. [Manual banner grabbing and TLS](#5-manual-banner-grabbing-and-tls)
6. [Downloading and uploading](#6-file-transfer-and-write-permission-checks)
7. [FTP response codes](#7-ftp-response-codes)
8. [Repeatable workflow](#8-ftp-penetration-testing-methodology)
9. [Observed practice](#9-practical-outcomes-and-limitations)
10. [Troubleshooting](#10-troubleshooting-and-exam-lessons)

## 1. FTP fundamentals

FTP is a file transfer protocol that uses a **control channel** for commands, authentication and server responses and a separate **data channel** for directory listings and file contents.

| Feature | FTP | TFTP |
|---|---|---|
| Transport | TCP | UDP |
| Standard service port | 21 | 69 |
| Authentication | Supported | Not built in |
| Encryption | Not enabled by default; FTPS may add TLS | No built-in encryption |
| Directory listing | Supported | No standard directory-listing operation |

### Active vs passive FTP

- **Active mode:** The client requests a data connection and the server initiates that connection to a client-specified address/port. Historically, the server's data connection originates from TCP port 20.
- **Passive mode:** The client initiates both the control and data connections; the server advertises a port for the data connection. This usually works better through NAT and client-side firewalls.

**Why it matters:** FTP control login may succeed even when directory listings or downloads fail if the data channel is blocked.

## 2. FTP enumeration commands

Use an FTP client against an authorized target:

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
get filename
put filename
bye
```

| Command | Purpose | Interpretation / caveat |
|---|---|---|
| `ftp TARGET` | Connect to FTP service | Uses default port 21 unless specified otherwise |
| `user anonymous` | Attempt anonymous login | Anonymous login only works if enabled |
| `status` | Print client session settings | Client-specific output |
| `debug` | Display FTP command exchanges | Availability varies by client |
| `trace` | Display protocol trace if supported | Not universal |
| `ls` | List available files | Requires working data channel and permissions |
| `ls -alh` | Ask for detailed/hidden file listing | Arguments are server-dependent; not all servers support Unix-style options |
| `ls -R` | Try recursive listing | Might be disabled or unsupported |
| `pwd` | Print current remote directory | Response normally indicates server-side working path |
| `cd` | Change remote directory | Requires permission |
| `get filename` | Download a permitted file | Verify bytes/contents |
| `put filename` | Upload a file | Only test with authorization |
| `bye` | Exit session | Closes control session |

## 3. vsFTPd configurations and security

The typical configuration file is `/etc/vsftpd.conf`. The file `/etc/ftpusers` is commonly used to list accounts denied FTP access, subject to server/PAM configuration.

| Option | Effect and security significance |
|---|---|
| `anonymous_enable=YES` | Permits anonymous FTP login |
| `anon_upload_enable=YES` | Allows anonymous file uploads, subject to additional write permissions |
| `anon_mkdir_write_enable=YES` | Allows anonymous directory creation, subject to permissions |
| `no_anon_password=YES` | Skips the anonymous password prompt |
| `write_enable=YES` | Enables FTP commands that modify the filesystem, subject to other controls |
| `hide_ids=YES` | Masks original user/group ownership in listings |
| `ls_recurse_enable=YES` | Allows recursive directory listings |
| `ssl_enable=NO` | FTPS/TLS is disabled |
| `chroot_local_user=YES` | Jails local users to their configured FTP root; not a complete security boundary by itself |

**Important:** A permissive setting alone is not proof of access. Filesystem ownership, mount permissions, other server settings and account restrictions still apply.

## 4. Footprinting with Nmap

### Service and version checks

```bash
nmap -p21 -sV -sC TARGET
```

- `-p21`: select TCP port 21.
- `-sV`: detect service/version; may identify an FTP daemon or custom banner.
- `-sC`: run default NSE scripts, which may include service-relevant checks.

### Anonymous login test

```bash
nmap -p21 --script ftp-anon TARGET
```

### FTP system details

```bash
nmap -p21 --script ftp-syst TARGET
```

### See script requests/responses

```bash
nmap -p21 -sV -sC --script-trace TARGET
```

`--script-trace` prints network traffic sent/received by NSE scripts, useful for debugging and validating what was queried.

### Find local scripts and update script database

```bash
find / -type f -name 'ftp*' 2>/dev/null | grep scripts
sudo nmap --script-updatedb
```

The `find` search locates files with names starting with `ftp`; `2>/dev/null` hides permission errors; `grep scripts` filters paths. `--script-updatedb` rebuilds Nmap's local script index; it does **not** download new scripts.

## 5. Manual banner grabbing and TLS

```bash
nc -nv TARGET 21
telnet TARGET 21
```

`nc -nv`: `-n` skips hostname resolution; `-v` prints connection details. Reading a `220` FTP greeting may reveal an advertised product or version when automatic service identification fails.

### Explicit FTPS/TLS probe

```bash
openssl s_client -connect TARGET:21 -starttls ftp
```

This requests an FTP `AUTH TLS` upgrade before TLS negotiation. If the server supports explicit FTPS, inspect the certificate's subject, issuer and names; they may provide service context. **Failure is not proof FTP is absent** — the server may simply not support TLS.

## 6. File transfer and write permission checks

From an authenticated FTP session:

```text
get flag.txt
```

For an authorized FTP server where bulk retrieval is permitted:

```bash
wget -m --no-passive ftp://anonymous:anonymous@TARGET
tree .
```

- `-m`: mirror recursively, downloading accessible directory content.
- `--no-passive`: disable passive FTP; this requires an active-mode data connection and may not work across NAT/firewalls.
- `tree .`: inspect the local downloaded directory hierarchy.

Bulk retrieval may trigger monitoring, overload a service, or copy sensitive data. Prefer narrow, scoped transfers.

### Test write permission (only when authorized)

Create a harmless local marker file:

```bash
touch testupload.txt
```

Then use the FTP client's upload command:

```text
put testupload.txt
```

A successful upload indicates that this session could write at that location. It does not mean other directories are writable, or that uploaded content is web-executable. Remove test artifacts according to the lab's rules.

## 7. FTP response codes

| Code | Meaning |
|---|---|
| `200` | Command accepted / successful |
| `150` | Opening a data connection or transfer starting |
| `220` | Service ready |
| `221` | Service closing control connection |
| `226` | Transfer complete |
| `229` | Extended passive mode response |
| `230` | User authenticated |
| `331` | Username accepted; password needed |
| `500` | Command not recognized / syntax unrecognized |
| `530` | Not logged in |
| `550` | File unavailable / permission denied / path unavailable |

Response meanings depend on context; read the **full server message** instead of interpreting the number in isolation.

## 8. FTP penetration testing methodology

1. **Discover:** Check TCP/21 and any nonstandard advertised FTP services.
2. **Fingerprint:** Capture the server greeting, version and `ftp-syst` output.
3. **Check authentication:** Test anonymous login only when authorized; record results.
4. **Enumerate:** List files and directories, check hidden entries, permissions and accessible paths.
5. **Read access:** Download only permitted files and verify what was actually retrieved.
6. **Write access:** Test a harmless upload only when the rules allow it.
7. **Assess security implications:** Identify unnecessary anonymous access, disclosure, unsafe write access, and software vulnerabilities.
8. **Document:** Save commands, full outputs, errors, deviations and verified findings.

## 9. Practical outcomes and limitations

The accompanying practice report records: FTP on TCP/21, **InFreight FTP v1.1**, manual banner grabbing, Nmap connectivity troubleshooting, successful anonymous authentication, listing hidden entries/permissions and locating `flag.txt`.

**Not demonstrated in the supplied notes:** `put` upload testing, recursive bulk downloads, FTPS certificate enumeration, or a transcript showing `flag.txt` contents. Do not present these as completed.

[Read the practical report](../Labs/003-ftp-enumeration-infreight.md)

## 10. Troubleshooting and exam lessons

| Symptom | What it suggests | Next authorized check |
|---|---|---|
| Nmap cannot identify FTP | Custom or uncommon banner | Compare a direct Netcat/Telnet greeting and `-sV` output |
| Anonymous login fails | Anonymous disabled or restricted | Read status and server response; don't assume credentials |
| Login works, listing fails | Data channel/firewall problem or permissions | Confirm active/passive mode and server messages |
| `550` on file access | Missing path or insufficient permissions | Check exact filename, current directory and allowed access |
| Recursive listing rejected | Server does not support `-R` | Enumerate accessible subdirectories individually |
| TLS handshake fails | TLS unsupported, disabled, or negotiation issue | Record exact result instead of assuming encryption |

**Exam takeaway:** The open port starts the investigation. A useful assessment determines **what access exists, what can be listed/read/written, what was verified, and why it matters**.

## Resources

- [Nmap FTP anonymous-access script](https://nmap.org/nsedoc/scripts/ftp-anon.html)
- [Nmap FTP system-information script](https://nmap.org/nsedoc/scripts/ftp-syst.html)
- [Nmap NSE documentation](https://nmap.org/book/nse.html)
- [OpenSSL s_client](https://docs.openssl.org/master/man1/openssl-s_client/)
- [File Transfers study topic](File-Transfers.md)
