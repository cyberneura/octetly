# What Octetly can do

Octetly is a LAN scanner for macOS. Click **Scan** (⌘R) and it lists the devices on your network with their
addresses, hardware maker, names and open ports. This page shows what you can do with it.

The screenshots scan a few public addresses (`1.1.1.0/29`) instead of a real home or office network.

![Looking up a name and an address, then searching a range for a name, from the terminal](images/demo.gif)

- [See every device with its address, maker, name and ping](#see-every-device-with-its-address-maker-name-and-ping)
- [Find devices that do not answer ping](#find-devices-that-do-not-answer-ping)
- [Find devices by name through a VPN](#find-devices-by-name-through-a-vpn)
- [Give a device a name and a note](#give-a-device-a-name-and-a-note)
- [Search by name, address, MAC address or maker](#search-by-name-address-mac-address-or-maker)
- [Save the ranges you scan often](#save-the-ranges-you-scan-often)
- [Export the list as CSV or JSON](#export-the-list-as-csv-or-json)
- [Look up names and addresses from the terminal](#look-up-names-and-addresses-from-the-terminal)

## See every device with its address, maker, name and ping

![The device list with names, IP addresses, open ports 80 and 443 and ping times, and the details of the selected device on the right](images/results.png)

Rows appear while the scan runs, not at the end. A `/24` on a LAN takes about ten seconds. For each device you see:

- IPv4 and IPv6 addresses
- MAC address and the maker that owns it (from a copy of the IEEE list inside the app). A MAC address that a
  phone made up for privacy is shown as `Randomized`
- the time a ping takes
- names from DNS, mDNS (`.local`) and SMB (Windows file sharing)
- whether SSH (22), HTTP (80), HTTPS (443) and Screen Sharing / VNC (5900) are open

Select a device to see all of this in the pane on the right. By default the ports are checked only for the device
you select; you can change this to every device after the scan, or to never.

A MAC address and maker are only known for devices on the same network segment as your Mac. A device reached
through a router or a VPN has none, as with any scanner on the Mac.

## Find devices that do not answer ping

Some devices block ping. Octetly still lists them when the Mac's address table shows that they answered during the
scan. The **Seen by** line in the details tells you how a device was found (ping, IPv6 ping, the address tables),
so you know why a device without a ping time is in the list.

Octetly also sends one IPv6 ping to every device on the segment at once. This finds devices that ignored the IPv4
pings and devices that have no IPv4 address at all.

## Find devices by name through a VPN

`.local` names normally do not reach across a router or a VPN. Octetly asks each device for its name directly, so
a scan of a network on the other side of a VPN can still show names (it works with most devices, but not
all). Scans of a network behind a router
or a VPN are sent more slowly, because a fast burst there loses replies.

## Give a device a name and a note

![The first device is named "Cloudflare DNS" and has the note "Public DNS resolver. The office router forwards to it."](images/names-and-notes.png)

Click the pencil in the Name column to give a device your own name, and write a note in the details pane. Both are
kept across scans and launches. They are stored under the device's MAC address, so they follow the device when its
IP address changes. A device without a MAC address (behind a router or a VPN) keeps them under its IP address; the
pane says which one is used.

## Search by name, address, MAC address or maker

![Typing "cloudflare" in the search field leaves three rows](images/search.png)

The search field in the title bar filters the list by name, IP address, MAC address and maker at the same time.
The names you gave are searched too.

## Save the ranges you scan often

![The Scan Ranges window with three saved ranges: 10.8.0.0/24, 172.16.0.1 – 172.16.3.255 and 1.1.1.0/29](images/ranges.png)

**Automatic** scans the network your Mac is on (up to 1,024 addresses, so a large office or VPN network does not
turn into a long scan). **Edit Ranges…** saves other ranges to choose from. You can write a network
(`192.168.0.0/24`), a span (`192.168.0.1 - 192.168.31.255`) or one address, up to 65,536 addresses.

## Export the list as CSV or JSON

![The Export Devices window with CSV and JSON, Copy to Clipboard and Save to File](images/export.png)

Export (⇧⌘E) saves the selected devices, or every device shown, as CSV or JSON, to a file or the clipboard. You can
also copy one value from the list with the button that appears when the pointer is over a cell.

## Look up names and addresses from the terminal

![The terminal: "octetly lookup example.com 1.1.1.1" prints the addresses of example.com and the name of 1.1.1.1, and "octetly search cloudflare --range 1.1.1.0/29" prints two matching hosts](images/cli.png)

The same app answers two questions without opening the window. **Octetly → Install Command-Line Tool…** puts the
`octetly` command in `/usr/local/bin`.

```sh
octetly lookup nas.example.com            # name → IPv4 and IPv6 addresses
octetly lookup 10.8.0.23                  # address → names
octetly search nas --range 10.8.0.0/24    # scan a range and print the hosts whose name, address, MAC or maker has "nas"
octetly search --range 10.8.0.0/24 --json
```

`search` is for a `.local` name that the normal lookup cannot reach, such as one across a VPN. It runs the same scan
as the window and also searches the names you gave in the window. `--json` prints JSON instead of a table.

Octetly does not send scan results anywhere.
