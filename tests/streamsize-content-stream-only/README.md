# Description

Test that a TCP rule combining `content` with `stream_size` only matches
on the reassembled stream and does not also alert on the packet payload.

A rule with `content` and `stream_size` used to fall back to the packet
payload when the stream did not match, so the same data could alert twice:
once on the packet carrying it and once when the stream was inspected.

- sid 1: `content` + `stream_size`, alerts once (stream)
- sid 2: `content` with `depth` + `stream_size`, still inspects the packet
  payload, alerts on the packet and on the stream
- sid 3: `content` only, alerts once (stream)

# PCAP

Crafted with scapy: an HTTP session where the first request carries
"suricata" in its URI, followed by a response and a second request.

# Ticket

https://redmine.openinfosecfoundation.org/issues/7004
