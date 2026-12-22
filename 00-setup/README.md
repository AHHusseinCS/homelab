
# Lab setup: KVM, labnet and pfSense

Home lab rebuild (December 2026) of coursework labs College.

## The network

`default` is the virtual network KVM provides, and it reaches the internet through my laptop. `labnet` is the network I created. Any machine on `labnet` has to go through pfSense to get online, so the admin decides what it can access.

## Why labnet is isolated

`labnet` has no internet access of its own because I want control over what the lab machines can reach and how.

## What went wrong and how I fixed it

1. KVM was only partly installed, so `virsh` wasn't found. I installed the missing packages.
2. `libvirt` was missing from my groups because Linux only reads groups at login. I logged out and back in, then confirmed it with `id -nG`.

## Versions

- libvirt: 11.3.0
- QEMU: 10.0.13
- pfSense: to add after the install

## Screenshots

To add: network list, pfSense dashboard, working ping.
