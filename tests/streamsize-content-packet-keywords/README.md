# Description

Test that TCP rules combining `content` with `stream_size` still inspect
the packet payload when another keyword requires it.

- sid 1: `content` with `offset` + `stream_size`, matched on the packet
  and, as a fallback-capable pkt-stream rule, on the stream
- sid 2: `content` + `dsize` + `stream_size`, a packet rule, matched on
  the packet payload only, never on the stream

# PCAP

Same as streamsize-content-stream-only.

# Ticket

https://redmine.openinfosecfoundation.org/issues/7004
