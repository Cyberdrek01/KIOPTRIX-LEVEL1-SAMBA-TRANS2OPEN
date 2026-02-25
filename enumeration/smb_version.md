# SMB_Version

## Command used:

run metasploit
```bash
msfconsole
```
Inside metasploit  
```bash
use auxiliary/scanner/smb/smb_version
set rhost <target ip>
run
```

## Output:

```bash
msf6 > use auxiliary/scanner/smb/smb_version
msf6 auxiliary(scanner/smb/smb_version) > set rhost 10.10.0.3
rhost => 10.10.0.3
msf6 auxiliary(scanner/smb/smb_version) > run
/usr/share/metasploit-framework/vendor/bundle/ruby/3.3.0/gems/recog-3.1.16/lib/recog/fingerprint/regexp_factory.rb:34: warning: nested repeat operator '+' and '?' was replaced with '*' in regular expression
[*] 10.10.0.3:139         -   Host could not be identified: Unix (Samba 2.2.1a)
[*] 10.10.0.3             - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```
