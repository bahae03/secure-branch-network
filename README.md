# secure-branch-network

A small company network with a head office and a branch, connected by an encrypted VPN. Built and tested in Cisco Packet Tracer, a network simulator.

![Network topology](tests/01-topology.png)

## The goal

- Staff at both sites can work together over the Internet.
- Guests can use the Internet and nothing else.
- Only administrators can log in to the routers.

## How it works

| Part | What I used |
|---|---|
| Separate networks at each site | VLANs, with one router port shared by all of them |
| Routes between the sites | OSPF |
| Internet access | NAT on each edge router |
| Encrypted link between the sites | GRE tunnel protected by IPsec (AES-256) |
| Control over who reaches what | Access lists |
| Router logins | SSH version 2 only, from the management networks only |

The ISP router plays the part of the Internet. It has no route to the private networks, so the two sites can only reach each other through the VPN.

### Addresses

| Network | Head office | Branch |
|---|---|---|
| Staff (VLAN 10) | 10.10.10.0/24 | 10.20.10.0/24 |
| Servers (VLAN 20) | 10.10.20.0/24 | None |
| Guests (VLAN 30) | 10.10.30.0/24 | 10.20.30.0/24 |
| Management (VLAN 99) | 10.10.99.0/24 | 10.20.99.0/24 |

The "public" addresses come from ranges reserved for documentation.

### Access rules

| From | To the server | To management | To the Internet |
|---|---|---|---|
| Staff | HTTPS only | Blocked | Allowed |
| Guests | Blocked | Blocked | Allowed |
| Management | Allowed | Allowed | Allowed |

## Security audit: before and after

I checked the three company routers with [netconfig-audit](https://github.com/bahae03/netconfig-audit), my own tool, before and after securing them.

| | Before | After |
|---|---|---|
| Original problems | 24 | 0 |
| Weak password storage | 0 | 6 |

All 24 original problems are fixed. They included Telnet being allowed, no limit on who could log in, and no remote logs.

The 6 new findings appeared because the routers had no passwords at first. The passwords I added are stored as type 5, which is a weak format. The IOS version in Packet Tracer (15.1) does not offer the stronger ones. On newer equipment, I would use type 8 or 9.

Full results: [before](audit-before.txt) and [after](audit-after.txt).

## Tests

| Test | Result | Proof |
|---|---|---|
| Head office staff to branch staff | Works | [Screenshot](tests/02-ping-hq-staff-to-branch-staff.png) |
| VPN is active | Yes | [Screenshot](tests/03-vpn-isakmp-active.png) |
| Traffic is encrypted | 93 packets encrypted, 89 decrypted, 0 errors | [Screenshot](tests/04-vpn-packets-encrypted.png) |
| Administrator logs in with SSH | Works | [Screenshot](tests/05-hq-admin-ssh-allowed-telnet-closed.png) |
| Administrator logs in with Telnet | Closed | [Screenshot](tests/05-hq-admin-ssh-allowed-telnet-closed.png) |
| Staff log in to a router | Refused | [Screenshot](tests/06-hq-staff-ssh-refused.png) |
| Login from the Internet side | Refused | [Screenshot](tests/07-internet-ssh-to-hq-edge-refused.png) |
| Branch staff open the server with HTTPS | Works | Tested, no screenshot |
| Branch staff open the server with HTTP | Blocked | Tested, no screenshot |
| Guests reach the Internet | Works | Tested, no screenshot |
| Guests reach the server | Blocked | Tested, no screenshot |

The last four tests were run before the encryption and the router security were added.

## Problems solved along the way

**The tunnel kept going down.** The head office was sharing its default route through the tunnel. The branch router then tried to reach the end of the tunnel through the tunnel itself, which is called recursive routing. I stopped sharing that route, so each site now uses its own Internet connection.

**I was locked out of the branch router.** A new login did not work after I had already closed my session. I got back in with a temporary user. Since then, I keep one session open and test a new login from another computer before I log out.

## What I would improve

- Harden the two switches. Only the routers were audited.
- Limit what the server can start by itself. It has no access list of its own.
- Use certificates instead of a shared VPN key, and a stronger key exchange than group 5.
- Manage router logins in one place with a RADIUS server.
- Test again on real equipment, because Packet Tracer simplifies some features.

## Open it yourself

Open `network.pkt` with Cisco Packet Tracer 8.2.2 or later. Give the network about a minute to start.

The passwords in the file are for this lab only. Passwords and keys were removed from the text versions in [`configs`](configs).

## Files

| Path | Content |
|---|---|
| `network.pkt` | The Packet Tracer lab |
| `configs/before` | Router configs before they were secured |
| `configs/After` | Router configs after they were secured |
| `audit-before.txt`, `audit-after.txt` | Results from netconfig-audit |
| `tests` | Screenshots of the tests |

## How this project was made

I built this lab with the help of Claude (AI). Claude planned the design with me and i configured the first version of the network: the VLANs, routing, tunnel and access rules. I then set up the VPN encryption and the router security step by step, with its guidance, and ran the security tests.

Made by [Bahaeddine Ghilali](https://github.com/bahae03).
