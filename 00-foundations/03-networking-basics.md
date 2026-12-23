# Networking basics cheat sheet

**Date:** December 22, 2026
**Machine:** Kali Linux on my HP EliteBook 845 G8
**Result:** I captured my own web traffic in Wireshark and saw the difference between HTTP and HTTPS.

## Goal

I wanted to understand what happens when a computer visits a website, and what someone watching the network can see. This page is also my quick reference for the commands and terms.

I only captured traffic on my own network. Capturing on any other network needs permission.

## Key terms

| Term | What it means |
|---|---|
| **IP address** | A device's address on a network |
| **Gateway** | The way out of the local network, usually the router |
| **DNS** | Looks up the IP address for a name, like a phone book |
| **Hop** | A router that passes traffic along on its way |
| **Port** | A number that points to one service. If the IP address is a building, the port is a door |
| **TLS** | The encryption that HTTPS uses |
| **SNI** | The site name a computer sends when it starts a TLS connection |

## Common ports

| Port | Used for |
|---|---|
| 22 | SSH (remote login) |
| 53 | DNS |
| 80 | HTTP (web, not encrypted) |
| 443 | HTTPS (web, encrypted) |

A port number is a clue to the service, not proof. The Bandit game runs SSH on port 2220 instead of 22, for example.

## Commands

| Command | What it does |
|---|---|
| `ip route` | Shows the gateway, after `default via` |
| `nslookup github.com` | Asks DNS for a name's IP address |
| `traceroute github.com` | Lists the hops on the way to a site. `* * *` means that hop didn't answer |
| `ss -tn` | Lists current TCP connections, with IP addresses and port numbers |
| `curl http://example.com` | Fetches a web page in the terminal |
| `sudo wireshark` | Opens Wireshark, which records network traffic |

## Wireshark filters

| Filter | What it shows |
|---|---|
| `dns` | Name lookups and their answers |
| `http` | Unencrypted web traffic |
| `tls` | Encrypted connections, including HTTPS |
| `tls.handshake.extensions_server_name` | Connections that include the site's name (SNI) |

To read a whole conversation, right-click a line and choose **Follow**, then **HTTP Stream** or **TCP Stream**.

## What I did

1. Found my gateway with `ip route`.
2. Opened a website in Firefox and saw that my web connections used port 443.
3. Started a Wireshark capture on `wlan0`, my Wi-Fi card.
4. Ran `nslookup github.com` and `curl http://example.com`, then filtered by `dns` and `http`. The site's reply was `HTTP/1.1 200 OK`, which means the request worked.
5. Captured `curl https://example.com` and followed the stream. All I could see was unreadable data, because it was encrypted.

## Problems and fixes

### "Server can't find curl: NXDOMAIN"

**Cause:** `nslookup` took the word `curl` as a name to look up. NXDOMAIN means that the name doesn't exist.

**Fix:** I ran `nslookup` and `curl` as two separate commands.

**What I noticed:** the failed lookup was in my capture too, marked "No such name".

### The `tls` filter showed nothing

**Cause:** I had typed `http://` instead of `https://`. Plain HTTP isn't encrypted, so there was no TLS traffic to show.

**Fix:** I captured again with `curl https://example.com`.

## What HTTPS hides

| Someone watching can usually see | They can't see |
|---|---|
| Both IP addresses | What's on the page |
| The site's name, from DNS and SNI | The exact page address |
| When it happened and how much data moved | Passwords and anything else typed in |

It's like a sealed envelope: the address is on the outside, but the letter is hidden.

## Practice question: a large upload at 3 AM

This was a thought exercise, not a real incident. A work computer sends 5 GB to an unknown website at 3 AM over HTTPS. Why is that suspicious, and what comes first?

**My answer:** the size stands out, especially going to an unknown website. I can't read what was sent, because it's encrypted, but I can find out which computer sent it and where it went.

**The full checklist I'm keeping:**

1. **Who:** which computer is it, and who uses it?
2. **Where:** what is the website, and does anyone else at work use it?
3. **What sent it:** which program made the connection?
4. **Is it normal:** has it happened before at this time and size? It could be a nightly backup.
5. **Act:** if it still looks wrong, escalate it. Keep the computer powered on to preserve evidence.

Secretly sending data out of a network is called **data exfiltration**.

## Why this matters for SOC work

- **Encrypted traffic:** analysts often can't read it, so they look at who talked to whom, when, and how much.
- **Failed DNS lookups:** one is usually a typo, like mine. Many from one computer can be malware trying made-up names to find its server.
- **Unusual ports:** a service on an unexpected port may be harmless, but it's worth a look.
- **Empty results:** when a filter shows nothing, check what was captured before blaming the filter.
