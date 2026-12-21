# Description

Test that for a TCP rule combining `content` with `stream_size`, in IDS
mode `stream_size` is evaluated on the packet that triggers the stream
inspection, not on the packet carrying the content.

The content is in the first request, when the server has not sent any
data yet. The stream is inspected after the server replied, so
`stream_size:server,<,5` no longer matches.

- sid 1: `content` + `stream_size:server,<,5`, no alert
- sid 2: `content` only, alerts on the stream inspection packet

# PCAP

Same as streamsize-content-stream-only.

# Ticket

https://redmine.openinfosecfoundation.org/issues/7004
