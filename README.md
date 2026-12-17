# HTTP3 via SOCKS5 UDP Example

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/148-to-150-http3-via-SOCKS5-UDP.png)](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=gohttp3viasocks5udp&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=gohttp3viasocks5udp&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=gohttp3viasocks5udp&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=gohttp3viasocks5udp&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

An example on how to do an HTTP3 request via a SOCKS5 UDP proxy.

- [Why HTTP/3 needs SOCKS5 UDP](#why-http3-needs-socks5-udp)
- [Usage](#usage)
- [Installation](#installation)
- [Integration](#integration)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## Why HTTP/3 needs SOCKS5 UDP

HTTP/3 does not run on TCP. It runs on QUIC, which is carried in UDP datagrams, so every ordinary proxying route fails: an HTTP `CONNECT` tunnel and SOCKS5 over TCP both carry a byte stream, and a client asked to use one simply falls back to HTTP/1.1 or HTTP/2.

SOCKS5 can carry UDP, through the `UDP ASSOCIATE` command in RFC 1928 §7. The client opens a TCP control connection to the proxy, authenticates (RFC 1929 if the proxy requires it), and asks for an association; the proxy answers with the address of a UDP relay. From then on each datagram is sent to that relay with a short SOCKS5 header naming the real target, and replies come back with the same header to strip. Closing the control connection ends the association.

Few HTTP client libraries expose any of this, which is why the sample wires it by hand: a local UDP shim does the header wrapping, the HTTP/3 stack is pointed at that shim, and TLS SNI and the HTTP `:authority` are kept set to the real target so the origin sees a normal request.

The Oxylabs entry point for SOCKS UDP is `socks.pr.oxylabs.io:7777`; the [protocols documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=gohttp3viasocks5udp&groupid=877) covers it alongside MASQUE, the native HTTP/3 route.

## How it works

HTTP/3 uses UDP instead of TCP at the transport layer, 
which requires SOCKS5 UDP support, a feature not widely available 
in standard HTTP client libraries. This tool bridges that gap by:

- Implementing SOCKS5 UDP association
- Handling QUIC/HTTP3 connections over the proxy
- Providing a simple CLI interface

## Usage
```
  -body string
        optional request body
  -h string
        proxy host with port, i.e. host:port (default "socks.pr.oxylabs.io:7777")
  -p string
        proxy password
  -t string
        target host (default "echo-udp.oxylabs.io")
  -u string
        proxy username
```

i.e.
```bash
./http3viasocks5udp -h <proxy-host:port> -u <username> -p <password> -t <target-host>
```

real params example:
```bash
./http3viasocks5udp -h socks.pr.oxylabs.io:7777 -u myproxyusername -p myproxypassword -t echo-udp.oxylabs.io -body "Hello HTTP3"
```

## Installation

Clone and build the tool:

```bash
git clone https://github.com/oxylabs/gohttp3viasocks5udp.git
cd gohttp3viasocks5udp
go build -o http3viasocks5udp .
```
Or download a pre-built binary from the [releases page](https://github.com/oxylabs/gohttp3viasocks5udp/releases/latest).

## Integration

For programmatic usage, refer to `main.go` for implementation details on:

- Setting up SOCKS5 UDP dialers
- Configuring HTTP/3 transport
- Handling authentication

## Practical use cases

| Use case | What the tool shows |
| --- | --- |
| Confirming HTTP/3 through a proxy | One request to `echo-udp.oxylabs.io`, and the response |
| Authenticating | `-u` and `-p` against a SOCKS5 proxy requiring RFC 1929 auth |
| Choosing the entry point | `-h`, defaulting to `socks.pr.oxylabs.io:7777` |
| Sending a body | `-body` with an arbitrary request body |
| Building from source | `go build` after cloning, or a pre-built release binary |
| Reusing the code | `main.go` as a reference for SOCKS5 UDP dialers and HTTP/3 transport |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS, SOCKS5 over TCP and UDP, and HTTP/3 over MASQUE, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.95% success rate on residential traffic, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### How do I get the binary?

Build it with `go build` after cloning, or download a pre-built one from the [releases page](https://github.com/oxylabs/gohttp3viasocks5udp/releases/latest).

### Why can't I use a normal HTTP proxy for HTTP/3?

Because an HTTP `CONNECT` tunnel and SOCKS5 over TCP both carry a TCP stream, and QUIC needs UDP datagrams. A client offered only a TCP tunnel downgrades to HTTP/1.1 or HTTP/2.

### Which entry point handles UDP?

`socks.pr.oxylabs.io:7777`, the dedicated SOCKS UDP entry point. SOCKS TCP for ordinary web requests is `socks5h://pr.oxylabs.io:7777`.

### Is there an alternative to SOCKS5 for HTTP/3?

Yes — MASQUE, which tunnels UDP over HTTP/3 natively at `masque.oxylabs.io:50000` and is the recommended route for HTTP/3 requests. [masque-http3-go-example](https://github.com/oxylabs/masque-http3-go-example) shows it in Go.

### Are there restricted targets?

Google is a restricted target over UDP connections. The [documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=gohttp3viasocks5udp&groupid=877) lists the current restrictions.

### Can I select a country?

Not with a country-specific entry point — SOCKS5 does not support them. Use username-based location parameters such as `customer-USERNAME-cc-FR`.

## Learn more

- [csharphttp3viaSOCKS5UDP](https://github.com/oxylabs/csharphttp3viasocks5udp) and [javahttp3viaSOCKS5UDP](https://github.com/oxylabs/javahttp3viasocks5udp) — the same example in C# and Java
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=gohttp3viasocks5udp&groupid=877) — the pool behind the entry point
- [Protocols documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=gohttp3viasocks5udp&groupid=877) — SOCKS5 over TCP and UDP, and MASQUE
- [masque-http3-go-example](https://github.com/oxylabs/masque-http3-go-example) — the native HTTP/3 route
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=gohttp3viasocks5udp&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=gohttp3viasocks5udp&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
