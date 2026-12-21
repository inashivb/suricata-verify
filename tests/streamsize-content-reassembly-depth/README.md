# Description

Test that a TCP rule combining `content` with `stream_size` does not
inspect packets that were not added to the stream, here because they are
past `stream.reassembly.depth`, while a plain `content` rule still falls
back to the packet payload for them.

- sid 1: `content` + `stream_size`, no alert
- sid 2: `content` only, alerts on the packet past the depth

# PCAP

Crafted with scapy: the client sends 200 bytes, then a packet with
"suricata", which is past the reassembly depth of 100 bytes.

# Ticket

https://redmine.openinfosecfoundation.org/issues/7004
