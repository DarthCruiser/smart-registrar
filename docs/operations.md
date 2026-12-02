# Smart registrar: imports, Fusion updates and failover

Added 2 December 2026, alongside the design in [smart-registrar.md](smart-registrar.md).

## Imported domains for subscribers (built 1 December 2026)

This puts "Your own domain" in the design into practice for Twitch subscribers, and for names given free signing (the
operator's grant or the DNSSEC Academy). The eng.quest name stays the enabler: an account imports only while it has one.

- **Up to five per account** (a setting), at a registrar Steward has a connector for: eNom and Porkbun so far. The
  registrar is identified from public RDAP, never asked.
- **Proof first**: a TXT record at `_zone-reg-proof.<domain>` that the registry gives the registrant.
- **Records copied in**: by zone transfer where the current host allows it, otherwise the usual names are looked up
  and the registrant confirms them before anything moves.
- **The registrar key goes straight to Steward**, signed request to signed request, and is kept only in Steward's
  encrypted credential store, for that one domain. The registry never holds it.
- **Then, in order**: the zone is created on the cluster, Steward signs it, Steward moves the nameservers at the
  registrar, and Steward places the DS. Each step is read back before the next.
- **What an imported domain gets**: its DNS records, web forwarding, a default site with its own certificate, the
  contact form (messages only) and the DNSSEC status button. **Never a mailbox or a mailing list**: those stay with
  the eng.quest name, the one name the registry answers for.
- **When the sub or the grant ends**: the DS is removed first, the domain runs unsigned for a 14-day wind-down (a
  setting) so it can be moved, and then it is removed from the cluster.

## VMware Fusion on the cluster's Macs (built 2 December 2026)

Broadcom's download needs a sign-in, so one step stays with the operator: download the installer, and upload it on
the cluster screen with the SHA-256 Broadcom publishes beside it. The upload is refused unless they match. The rest
follows the same doctrine as everything else here: prepare everything with the machines running, keep the stop short.

- **Fetched days ahead**: every Mac on an older build fetches the installer at once and checks its SHA-256 itself, so
  its night needs nothing from the network, whichever node holds the lease.
- **One Mac a night**: in a window (02:00 London time, a setting), in the order set; the next Mac waits for a window at
  least 24 hours (a setting) after the one before finished, and never starts in daylight.
- **The lease moves first**: if the Mac holds the registry node that has the lease, the lease is handed to a standby on
  another Mac with a fresh copy, and the new holder carries on.
- **The stop itself**: the Mac's agent holds every running VM (vm-keeper keeps them stopped), installs Fusion through
  one small helper that is the only thing allowed to run as root without a password, and releases the VMs in
  vm-keeper's order. The helper takes the installer only from the agent's own folder, checks it again, and requires the
  app inside to carry the expected build, pass Apple's signature check and be signed by the same developer as the
  Fusion installed now. The previous Fusion is kept.
- **Proof, or back**: the update counts only when the Mac reports the new build and every VM that was running runs
  again. If they do not all return within 30 minutes, the agent goes back to the previous Fusion by itself. A failure
  stops the queue for the Macs after it.
- **Every change is recorded**: a change of Fusion on any Mac, by this or by hand, is noticed from the agent's reports
  and listed on the cluster screen.
- **Learnt the same night**: a scheduled job's leftover processes are stopped by macOS when the job ends, and the VMs
  vm-keeper starts were counted as its leftovers. Its job, and both agents', now leave the VMs they start alone.

## Site failover by DNS (designed 2 December 2026)

When a site goes down, every name served from both sites must resolve to the other within seconds, without the
signer and without a person. Today both nameservers serve the same presigned copy, so both always give both addresses.
The design, for review as a Steward release: a small edge zone served by ns1 and ns2 as their own copies, sharing one
key, in which each name is a PowerDNS LUA record that each nameserver answers from its own checks of both sites and
signs as it answers, with a 10-second TTL. The familiar names become pointers into it, so the addresses people type and
the certificates do not change. Every admin page also shows which node served it, with a link to the same page on the
other node.

## Status (2 December 2026)

- Imported domains are live for subscribers, with eNom and Porkbun.
- A registrant's first sign-in to the control panel opens their mailbox, and the welcome message says how to get back
  to it. The record of who wrote to each mailbox is kept for 12 months (privacy notice, version 5).
- Every name's site carries a DNSSEC status button.
- Fusion updates are installed on both nodes and both Macs; the remote site's Mac, still on the previous build, is the first to update.
