# Mission 07 — How computers communicate

## 1. Mission title
Mission 07 — How computers communicate.

## 2. Task / objective
Explain basic network concepts, observe connectivity and DNS lookup, and describe what happens when a website opens.

## 3. Work completed
### Task 7.1 — Network concepts

| Concept | Explanation | Example |
|---|---|---|
| LAN | A network covering a small local area. | Home Wi-Fi or a computer lab |
| MAN | A network spanning a city or a large campus area. | A city-wide institutional network |
| WAN | A network covering a large geographical area and connecting smaller networks. | The internet |
| DNS | The Domain Name System translates a domain name into network address information, commonly an IP address. | Looking up `example.com` |
| Router | Connects networks and forwards packets between them. | A home broadband router |
| Protocol | Agreed rules that devices use to communicate. | HTTP, HTTPS, TCP and IP |
| Packet switching | Breaks data into packets that can travel through a network and be reassembled. | Loading a web page |
| Client-server | A client requests a service or resource and a server provides it. | A browser requesting a web page |

### Task 7.2 — Connectivity and DNS observations
On macOS, use these example commands:

```bash
ping -c 4 example.com
nslookup example.com
```

- A connectivity test helps check whether a destination can be reached and gives an indication of response time or packet loss. A failed ping does not always mean a website is down because some networks block ping traffic.
- A DNS lookup displays DNS records returned for a domain, such as associated IP addresses.
- DNS lets a browser find the network address associated with a human-readable website name.

**Actual observation:** `[Record whether the commands succeeded, and summarise the output. Do not publish your own IP address, Wi-Fi name or private network details.]`

### Task 7.3 — What happens when a website opens?
1. The user enters a website address in the browser. The browser acts as the client.
2. The browser checks whether it already has useful cached information; if needed, it asks DNS to resolve the domain name.
3. DNS returns an address that can be used to contact the destination server.
4. The computer sends network packets through its local network and router toward the server.
5. The client and server communicate using network protocols. For a secure website, HTTPS protects the HTTP exchange using TLS.
6. The server processes the request and sends a response, such as HTML, CSS, JavaScript, images or data.
7. The browser interprets the response and displays the web page to the user.

## 4. Commands / tools used
- `ping -c 4 example.com` — sends a limited number of connectivity test packets.
- `nslookup example.com` — performs a DNS lookup.
- Web browser — acts as a client when requesting web pages.

## 5. My understanding
A network allows devices to exchange information. DNS helps translate readable domain names into addresses. Routers forward packets between networks, and protocols define how devices format and exchange data. In the client-server model, a browser requests content and a server responds.

## 6. Difficulties faced
`[Record the actual command result or difficulty, or “No major difficulties”.]`

## 7. How I resolved them
`[Record the actual troubleshooting step, or “Not applicable”.]`

## 8. Evidence / files
- Network concept table
- Redacted connectivity-test and DNS observations
- Website request sequence

## 9. Commit details
Suggested message: `Explain networking concepts and website communication`  
Actual commit/push status: `[Update after GitHub verification]`
