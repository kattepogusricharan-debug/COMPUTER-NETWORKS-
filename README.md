# Computer Networks Lab

Python implementations of core **Computer Networks** concepts using sockets — a **DNS resolver (TCP)** and a **UDP client–server chat/echo** program.

---

## 📁 Project Structure

```
COMPUTER-NETWORKS-/
│
├── DNS/                  # Domain Name System implementation (TCP)
│   ├── dns_server.py     # TCP server that resolves domain names to IP addresses
│   └── dns_client.py     # TCP client that sends a domain name query
│
├── UDP/                  # User Datagram Protocol implementation
│   ├── UDP_Server.py     # UDP server that echoes received messages
│   └── UDP_Client.py     # UDP client that sends messages to the server
│
├── Screenshots/          # Output screenshots of the programs
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.x
- No external libraries required (uses Python's built-in `socket` module)

### Running the DNS Program

**1. Start the DNS server** (Terminal 1):
```bash
cd DNS
python dns_server.py
```

**2. Run the DNS client** (Terminal 2):
```bash
cd DNS
python dns_client.py
```

The client asks for a domain name and the server responds with its resolved IP address(es).

### Running the UDP Program

**1. Start the UDP server** (Terminal 1):
```bash
cd UDP
python udp_server.py
```

**2. Run the UDP client** (Terminal 2):
```bash
cd UDP
python udp_client.py
```

Type messages in the client; the server echoes them back. Type `exit` to quit the client.

---

## 📖 Concepts Covered

| Program | Protocol | Transport | Description |
|---------|----------|-----------|-------------|
| DNS Resolver | DNS | TCP (port 5000) | Resolves a domain name to IP address(es) using `socket.gethostbyname_ex()` |
| UDP Echo | Custom | UDP (port 12345) | Client sends a message; server echoes an acknowledgment back |

---

## 🖼️ Screenshots

Output screenshots are available in the [`Screenshots/`](Screenshots/) folder.

---

## 📝 Notes

- Both programs use `127.0.0.1` (localhost) as the default host.
- The DNS server runs an infinite loop to handle multiple sequential clients.
- Error handling is included for connection failures, unresolvable domains, and invalid queries.
