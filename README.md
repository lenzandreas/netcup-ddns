# netcup DDNS

A small PHP script that acts as a Dynamic DNS (DynDNS) endpoint for domains managed with **netcup CloudDNS**. A router (e.g. a Fritz!Box) or any other client calls the script with its current IP address, and the script updates the matching A and/or AAAA records through the netcup DynDNS API.

It can also keep the AAAA record of a **computer in your home LAN** up to date: the router sends its public IPv6 prefix, and the script combines it with the computer's fixed interface ID (see [LAN computers](#lan-computers-ipv6)).

## Requirements

- A web server with PHP 7+ and the `curl` extension, reachable over HTTPS
- A domain managed through **CloudDNS** (it shows a "CloudDNS" tab in the netcup CCP, not a "DNS" tab)
- A netcup API key from the CCP under *Master data > API > API-Keys* (a regular key, **not** a "Legacy API key")
- The A/AAAA records you want to update must already exist

## Setup

1. Copy `netcup-ddns.php` to your web server.
2. Edit the constants at the top of the file:

   | Variable          | Meaning                                                                  |
   |-------------------|--------------------------------------------------------------------------|
   | `$updateUser`     | Username callers must supply                                             |
   | `$updatePass`     | Password callers must supply. Choose a long, random value                |
   | `$apiKey`         | Your netcup API key                                                      |
   | `$allowedDomains` | Zones that may be updated. Subdomains of a listed zone are allowed too   |
   | `$lanHosts`       | Optional: LAN computers and their IPv6 interface IDs (see below)         |
   | `$maxNames`       | Maximum number of names per call (default 10)                            |

3. Serve the script over HTTPS only, since credentials are sent with each request.

## Usage

Call the script with these parameters:

| Parameter  | Description                                                                  |
|------------|------------------------------------------------------------------------------|
| `user`     | Username (or use HTTP Basic Auth instead)                                   |
| `password` | Password (or use HTTP Basic Auth instead)                                    |
| `domain`   | Fully qualified name to update. Separate several names with commas           |
| `ipv4`     | New IPv4 address (optional if `ipv6` is given)                               |
| `ipv6`     | New IPv6 address (optional if `ipv4` is given). Empty values are ignored     |
| `ipv6lanprefix` | Public IPv6 prefix of the home LAN, e.g. `2001:db8:1234:5600::/64`. Used for names in `$lanHosts`. Length defaults to `/64`. Empty values are ignored |

Parameters can be passed in the URL (GET) or as a form-encoded POST body.

### Example

```bash
curl "https://your.host/netcup-ddns.php?user=your-username&password=your-password&domain=ddns.example.com&ipv4=203.0.113.10"
```

With HTTP Basic Auth and several names:

```bash
curl -u your-username:your-password \
  --data "domain=ddns.example.com,www.example.com" \
  --data "ipv4=203.0.113.10" \
  --data "ipv6=2001:db8::1" \
  https://your.host/netcup-ddns.php
```

### Fritz!Box

Under *Internet > Shares > DynDNS*, choose a custom provider and set:

- **Update URL:**
  `https://your.host/netcup-ddns.php?user=<username>&password=<pass>&domain=<domain>&ipv4=<ipaddr>&ipv6=<ip6addr>`
- **Domain name:** your DDNS name, e.g. `ddns.example.com`
- **Username / Password:** the values of `$updateUser` and `$updatePass`

The Fritz!Box replaces `<username>`, `<pass>`, `<domain>`, `<ipaddr>` and `<ip6addr>` itself.

## LAN computers (IPv6)

With IPv6 there's no NAT: every computer in your home network has its own public IPv6 address. `<ip6addr>` only holds the Fritz!Box's **own** address, though, so a name like `pc.example.com` can't simply point there. Instead, the script builds the computer's address from two parts:

- the **prefix** (first 64 bits), which your provider assigns and may change; the Fritz!Box sends it as `<ip6lanprefix>`
- the **interface ID** or suffix (last 64 bits), which is fixed per device; you enter it once in `$lanHosts`

### 1. Find the computer's stable interface ID

Most operating systems give a device several IPv6 addresses. Use the **stable** one, not a temporary/privacy address (those change every day).

- **Windows:** `ipconfig /all` (or `netsh interface ipv6 show addresses`). Use the address listed as *IPv6 Address* / *Public*, not *Temporary IPv6 Address*.
- **Linux:** `ip -6 addr show scope global`. Use an address without `temporary`; if it says `mngtmpaddr`, that is the stable one.
- **macOS:** `ifconfig`. Use the `inet6 ... secured` address, not the one marked `temporary`.

The suffix is the last four groups. In `2001:db8:1234:5600:1a2b:3c4d:5e6f:7a8b` it is `::1a2b:3c4d:5e6f:7a8b`.

This suffix must not change. It is stable as long as the OS keeps it (EUI-64, or "stable privacy" addresses per RFC 7217, which stay the same within the same network). To be completely sure, set a fixed one:

- **Linux (NetworkManager):** `nmcli con mod "<connection>" ipv6.addr-gen-mode eui64` or set an `ipv6.token ::1a2b:3c4d:5e6f:7a8b`
- **Linux (systemd-networkd):** `Token=static:::1a2b:3c4d:5e6f:7a8b` in the `[Network]` section
- **Windows:** `netsh interface ipv6 set global randomizeidentifiers=disabled` makes the interface ID derive from the MAC address (EUI-64)

You can also check the Fritz!Box under *Home Network > Network > (device) > Edit*, which lists the device's IPv6 addresses and interface ID.

### 2. Configure the script

```php
$allowedDomains = array("example.com");

$lanHosts = array(
  "pc.example.com"  => "::1a2b:3c4d:5e6f:7a8b",
  "nas.example.com" => "::211:32ff:fe12:3456",
);
```

For these names the script sets:

- **AAAA** = `ipv6lanprefix` + suffix. The router's own `ipv6` is never used for them. If no prefix is sent, AAAA is left unchanged.
- **A** = `ipv4`, the router's public IPv4, like for every other name. That way the name also works over IPv4 if you set up port forwarding.

### 3. Fritz!Box update URL

List the router's name and the LAN names in `domain`, and add `ipv6lanprefix=<ip6lanprefix>`:

`https://your.host/netcup-ddns.php?user=<username>&password=<pass>&domain=<domain>,pc.example.com&ipv4=<ipaddr>&ipv6=<ip6addr>&ipv6lanprefix=<ip6lanprefix>`

Set *Domain name* to the router's name (e.g. `ddns.example.com`). One call then updates:

| Name               | A               | AAAA                                     |
|--------------------|-----------------|------------------------------------------|
| `ddns.example.com` | router's IPv4   | router's IPv6 (`<ip6addr>`)              |
| `pc.example.com`   | router's IPv4   | `<ip6lanprefix>` + `::1a2b:3c4d:5e6f:7a8b` |

The Fritz!Box sends an update whenever its IPv4 address or IPv6 prefix changes, so the computer's address stays current. A change to the computer's own suffix, however, is not noticed.

### 4. Open the Fritz!Box firewall

By default the Fritz!Box blocks incoming IPv6 connections to LAN devices. Under *Internet > Permit Access > Port Sharing* (*Internet > Freigaben > Portfreigaben*), add the device, add a sharing for the ports you need, and tick **IPv6** (and **IPv4** for a classic port forwarding). The device's own firewall (e.g. Windows Defender Firewall) must allow the connection too.

Note: if your connection uses DS-Lite, there's no public IPv4. Then only IPv6 (AAAA) is reachable from outside.

## Responses

The script answers in plain text, one line per domain:

| HTTP status | Meaning                                                            |
|-------------|--------------------------------------------------------------------|
| 200         | All records updated                                                |
| 400         | Missing or invalid parameter, or domain not in `$allowedDomains`   |
| 401         | Wrong username or password                                         |
| 500         | At least one update failed (the message says which and why)        |

## Security notes

- The script only updates names inside `$allowedDomains`, so callers cannot touch other domains in your netcup account.
- Credentials are compared in constant time.
- The API key is sent to netcup in a POST body, so it never appears in a URL or log.
- Don't commit your real credentials or API key to a public repository.
