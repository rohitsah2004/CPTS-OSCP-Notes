# FTP Enumeration — Command Cheatsheet

[← Cheatsheets](README.md) · [Detailed FTP guide](../Topics-for-Studies/FTP-Enumeration.md) · [Practice report](../Labs/003-ftp-enumeration-infreight.md)

## Connect and list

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

| Command | Explanation |
|---|---|
| `ftp TARGET` | Open interactive FTP connection (TCP/21 by default) |
| `user anonymous` | Try anonymous login if the server allows it |
| `status` | Current FTP client settings |
| `debug` | Show FTP command exchanges, if supported by client |
| `trace` | Show protocol tracing, if supported |
| `ls` | List directory contents |
| `ls -alh` | Request detailed/hidden entries; Unix options are server-dependent |
| `ls -R` | Attempt recursive listing; may be unsupported |
| `pwd` | Current remote directory |
| `cd` | Change remote directory |
| `get filename` | Download a file |
| `put filename` | Upload a file (only when authorized) |
| `bye` | Close session |

## Nmap FTP scripts

```bash
nmap -p21 -sV -sC TARGET
nmap -p21 --script ftp-anon TARGET
nmap -p21 --script ftp-syst TARGET
nmap -p21 -sV -sC --script-trace TARGET
find / -type f -name 'ftp*' 2>/dev/null | grep scripts
sudo nmap --script-updatedb
```

- `-p21`: target port 21.
- `-sV`: version detection.
- `-sC`: default script checks.
- `--script ftp-anon`: assess anonymous FTP access.
- `--script ftp-syst`: query FTP system information.
- `--script-trace`: show NSE network communication.
- `find / ... | grep scripts`: identify local script files.
- `--script-updatedb`: rebuild local NSE script database.

## Banner and TLS checks

```bash
nc -nv TARGET 21
telnet TARGET 21
openssl s_client -connect TARGET:21 -starttls ftp
```

- `nc -n` skips DNS; `-v` is verbose.
- Telnet can display a plaintext FTP greeting.
- `openssl s_client -starttls ftp` attempts explicit TLS on FTP.

## Files and verification

```text
get flag.txt
```

```bash
wget -m --no-passive ftp://anonymous:anonymous@TARGET
tree .
touch testupload.txt
```

Then, if explicitly permitted:

```text
put testupload.txt
```

- `wget -m`: mirror accessible content recursively; use only within scope.
- `--no-passive`: use active mode, which may fail across NAT/firewalls.
- `tree .`: show downloaded local directory hierarchy.
- `touch`: create a harmless local file for upload testing.

## FTP status codes

| Code | Interpretation |
|---|---|
| 200 | Command accepted |
| 150 | Data connection/transfer beginning |
| 220 | Service ready |
| 221 | Closing control session |
| 226 | Transfer complete |
| 229 | Extended passive mode |
| 230 | Logged in |
| 331 | Need password |
| 500 | Unrecognized command |
| 530 | Not logged in |
| 550 | File unavailable/access denied |

## vsFTPd settings worth recognizing

```ini
anonymous_enable=YES
anon_upload_enable=YES
anon_mkdir_write_enable=YES
no_anon_password=YES
write_enable=YES
hide_ids=YES
ls_recurse_enable=YES
ssl_enable=NO
chroot_local_user=YES
```

Common files: `/etc/vsftpd.conf`, `/etc/ftpusers`.

## References

- [Nmap FTP anonymous script](https://nmap.org/nsedoc/scripts/ftp-anon.html)
- [Nmap FTP system-info script](https://nmap.org/nsedoc/scripts/ftp-syst.html)
- [Nmap NSE guide](https://nmap.org/book/nse.html)
- [OpenSSL client manual](https://docs.openssl.org/master/man1/openssl-s_client/)
- [Complete study notes](../Topics-for-Studies/FTP-Enumeration.md)
