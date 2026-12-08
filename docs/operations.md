# Smart registrar: imports, Fusion updates, failover and websites

Added 2 December 2026, alongside the design in [smart-registrar.md](smart-registrar.md); websites, game sites and the
failover of 8 December added that day.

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

## Websites for subscribers (built 7 and 8 December 2026)

A subscriber's free site can grow into a full website without leaving the registry, and without PHP or WordPress.
Each account gets one website editor (Wagtail, a Python CMS), holding every site the account chooses.

- **One editor per account, any number of sites**: the eng.quest name, the account's own and imported domains and
  their subdomains can each be a site in it, sharing one sign-in, one image and document library and one set of
  designs. Opened from the control panel with the registry account (single sign-on); the editor has no password of
  its own.
- **The Website page** in the control panel: *Build your website* on any address (a designed home page and a contact
  page, written to explain themselves), then for every other address one of three choices: **the main address of a
  site** (the site moves there and the old address shows it, naming the original for search engines), **another
  address for a site**, or **a new site** (a fresh start, or a copy of one the account already has).
- **Published as plain files**: pressing Publish bakes that site's pages, with only the images and styles they use,
  and the forwarding servers serve them like any other site, so a visitor never reaches Python. The contact page's
  enquiry form goes to the registry's leads, behind the same proof-of-work challenge as the free sites.
- **Room to run**: each registry VM has its own data disk for websites, and the content lives in PostgreSQL with
  pgvector, ready for AI features.
- **Kept at both sites**: every change to a site's content is copied to the standby within the minute, so a site
  carries on wherever the lease goes. On a standby, the editor's address passes to the lease holder's editor, the
  same way the control panel's does, so either site's address opens it.
- **Kept up to date**: the editor's security patches go in by themselves at night. Feature and major releases wait for
  the operator's Apply on the cluster screen, after a rehearsal on copies of every site's database (migrate, check,
  bake, compare) has passed; an update that fails on the live sites goes back by itself.
- **Raw files for administrators**: an administrator's account can serve a domain from its own files instead, managed
  in Site files, with domain mapping for aliases and subdomains.

## Game sites and portfolios (built 8 December 2026)

- **Game connectors**: EVE Online, Twitch and Kick, alone or in any combination. A pilot's site is built from public
  ESI data (portrait, corporation and alliance, service record, recruitment for a CEO, EVE mail), with the Twitch or
  Kick player while live.
- **Upgrade to an editable site**: a subscriber's game site becomes a site in their website editor at the same
  address, with the same look. Its parts become blocks to arrange beside their own panels, pictures and YouTube
  videos, and they stay live: the registry's parts are read again every minute, and a site whose parts changed (a new
  corporation, going live, recruitment opened) is published again by itself.
- **Portfolios**: connect YouTube once (Google's sign-in, read-only; the channel is read and Google's access dropped,
  nothing kept), tick videos from the channel or any of its playlists, name the portfolio (Kills, Tutorials, Vlog),
  and place it in the menu or on the home page. Tiles animate on hover; each video gets its own page with YouTube's
  description, editable, and chapters from its timestamps.
- **Kills, on an EVE site**: the pilot's last ten kills, listed from zKillboard, with each killmail read from ESI and
  kept, and paired with a video where the title names the ship or system. zKillboard settles its labels hours after a
  kill, so each kill is read again 1, 3, 6, 12, 24 and 72 hours after it happened; when a Gank badge or a new value
  arrives, the site publishes again. The owner's own words are never rewritten. Kill data is credited to zKillboard
  and CCP.

## Failover proven (8 December 2026)

At 02:09 the home site's broadband dropped for about seven minutes. The registry at home saw it could not reach the
internet and stopped everything that writes; the node at the other site, finding home silent while the internet
answered, took the lease two minutes later and ran everything, holding back outside calls for ten minutes in case home
was only cut off. Monitoring outside saw the outage end at 02:17-02:20.

Learnt the same night: on its return, home started writing again 25 seconds before it noticed the other node's newer
lease. A node coming back after being cut off (or starting) now writes nothing until every other node has answered,
and steps down at once if one holds a newer lease; a node silent for 15 minutes (a setting) while the internet answers
is treated as down. The lease was handed back to home by hand, as home has the faster line.

## Status (2 December 2026)

- Imported domains are live for subscribers, with eNom and Porkbun.
- A registrant's first sign-in to the control panel opens their mailbox, and the welcome message says how to get back
  to it. The record of who wrote to each mailbox is kept for 12 months (privacy notice, version 5).
- Every name's site carries a DNSSEC status button.
- Fusion updates are installed on both nodes and both Macs; the remote site's Mac, still on the previous build, is the first to update.
