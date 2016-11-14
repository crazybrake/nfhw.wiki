# NFHW specifications

## Terminology

Most terms are taken from [rfc3954](http://www.ietf.org/rfc/rfc3954.txt).

1. Capturer aka Exporter: a device with the NetFlow services enabled, i.e. the NFHW device itself. The Exporter monitors packets entering an ethernet interfaces and creates Flows from these packets.  The information from these Flows is exported in the form of Flow Records to the NetFlow Collector.
2. The NetFlow Collector receives Flow Records from one or more Exporters.  It processes the received Export Packet(s); that is, it parses and stores the Flow Record information.  Flow Records can be optionally aggregated before being stored on the hard disk. (rfc3954, section 2)
3. Template Record: a Template Record defines the structure and interpretation of fields in a Flow Data Record.

## System specs

1. Netflow version: v9, with templates support
2. Operating system: Linux Debian
3. Ethernet interfaces: 2 x 1 Gigabit ethernet with optional passthrough mode
4. Time sync: ntp
5. Command line interface (serial console and ssh)
5. Hardware: see http://metrotek.spb.ru/ethond.html (sorry, russian version only)

