# Home lab

Home lab rebuild (started December 2026) of coursework labs from the Willis College Cybersecurity Analyst diploma.

Rocky Linux stands in for the CentOS used in class, because CentOS Linux reached end of life in June 2024.

## Planned topology

Everything runs in KVM on one laptop. The lab network is isolated, and pfSense is its only way out.

```
Internet -- KVM NAT network -- [WAN] FW01 pfSense [LAN] -- labnet 10.10.10.0/24
                                                             |-- DC01   Windows Server
                                                             |-- WS01   Windows 11 Enterprise
                                                             |-- UBU01  Ubuntu Server
                                                             |-- RKY01  Rocky Linux
                                                             `-- KALI01 Kali Linux
```

Lab domain: `lab.internal`

## Labs

| Lab | Status |
| --- | --- |
| [Lab 1: Traffic analysis with Wireshark](01-wireshark/) | Not started |
| [Lab 2: Windows hardening with Group Policy](02-gpo-hardening/) | Not started |
| [Lab 3: Active Directory](03-active-directory/) | Not started |
| [Lab 4: DNS and DHCP on Windows Server](04-dns-dhcp/) | Not started |
| [Lab 5: Subnets and VLANs](05-vlans-pfsense/) | Not started |
| [Lab 6: Linux administration and log reading](06-linux-admin/) | Not started |
| [Lab 7: Bash and PowerShell scripts](07-scripts/) | Not started |
| [Lab 8: AWS S3 and CloudFront](08-aws-s3-cloudfront/) | Not started |
| [Lab 9: Desktop setup and printer troubleshooting](09-desktop-printers/) | Not started |
