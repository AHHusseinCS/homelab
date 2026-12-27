
# Lab setup: KVM, labnet and pfSense

Home lab rebuild (December 2026) of coursework labs from the Willis College Cybersecurity Analyst diploma.

## The network

`default` is the virtual network KVM provides, and it reaches the internet through my laptop. `labnet` is the network I created. Any machine on `labnet` has to go through pfSense to get online, so the admin decides what it can access.

## Why labnet is isolated

`labnet` has no internet access of its own because I want control over what the lab machines can reach and how.

## What went wrong and how I fixed it

1. KVM was only partly installed, so `virsh` wasn't found. I installed the missing packages.
2. `libvirt` was missing from my groups because Linux only reads groups at login. I logged out and back in, then confirmed it with `id -nG`.
3. While redoing this project I thought FW01's WAN address was produced by my modem/network. After sitting down and tracing the path, I remembered that it was produced by libvirt's virtual router (the `default` network).

## Versions

- libvirt: 11.3.0
- QEMU: 10.0.13
- pfSense: CE 2.9.2, installed with Netgate Installer v1.2

## Evidence

Both networks active:

```
 Name      State    Autostart   Persistent
--------------------------------------------
 default   active   yes         yes
 labnet    active   yes         yes
```

Network definition: [labnet.xml](labnet.xml)

![pfSense dashboard](screenshots/01-dashboard.png)
![Checksum offload disabled](screenshots/02-checksum-offload.png)
![Ping to example.com from pfSense](screenshots/03-ping-test.png)
![clean-base snapshot](screenshots/04-snapshot.png)
