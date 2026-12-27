# 04 · Networking Fundamentals

**Beginner · Editable outline**

## Topics to cover

- [ ] LAN and WAN and WLAN
- [ ] OSI and TCP/IP
- [ ] IPv4 and IPv6
- [ ] Subnetting
- [ ] MAC addresses
- [ ] Routing and switching
- [ ] DNS and DHCP and ARP
- [ ] TCP and UDP
- [ ] Ports
- [ ] NAT and VPNs
- [ ] Firewalls and troubleshooting

## Worked section · Domain Name System

A domain name is easier to remember than a numeric address. A DNS resolver looks up records for that name. A cached answer can save a trip to the servers responsible for the domain. An A record gives an IPv4 address, an AAAA record gives an IPv6 address and an MX record identifies a mail server.

Read [MDN on domain names](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_domain_name) for the naming hierarchy or [Cloudflare on DNS](https://www.cloudflare.com/learning/dns/what-is-dns/) for the lookup process. Both articles are free.

On your own computer, identify the configured resolver in network settings. If available, run `nslookup -type=A example.com` and `nslookup -type=AAAA example.com`. Record the result of each query, including any missing answer. Do not publish local network details.

**Check yourself** · Why might a working network connection still leave a website unreachable by name? How does an MX record differ from an A record?

## First exercise

Draw the journey from your phone through a router to a website. Mark where a name becomes an address.

Record your result and one question you still have.

[Previous · IT Support and Troubleshooting](03-it-support.md) · [Roadmap](README.md) · [Next · Windows and Linux](05-operating-systems.md)

<!-- Expand each concept using the topic template. Add free readings, a worked solution and a review date. -->
