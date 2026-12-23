# Packet Tracer Lab: The Client Interaction

Observe the client–server interaction when a PC requests a web page: the DNS lookup that resolves a name to an IP address, followed by the HTTP exchange that delivers the page. Traffic is traced in Simulation mode, layer by layer.

**Tools:** Cisco Packet Tracer · **Topics:** client/server model, DNS, HTTP, TCP/UDP, OSI model, Simulation mode and event filters

---

## Scenario

Clients such as desktop PCs request services from servers. This activity uses a simple network: a PC connected directly to a server that provides **DNS** and hosts a web page through **HTTP**. No device configuration is required. The goal is to track what happens when `www.example.com` is requested.

---

## Step-by-step guide

1. **Enter Simulation mode** with the Simulation button at the bottom right of the workspace.
2. **Set event list filters**
   - Click **Show All/None** to clear every filter.
   - **Edit Filters** → *IPv4* tab: select **DNS**. *Misc* tab: select **HTTP**.
   - Only DNS and HTTP events should now be visible.
3. **Request the web page**
   - PC → **Desktop → Web Browser**.
   - Enter `www.example.com` and click **Go**. Minimize the PC window.
4. **Run the simulation**
   - Click **Play** in the Simulation Panel.
   - If the buffer fills, click **View Previous Events** and continue.
5. **Check the result**: restore the PC window and confirm the web page is displayed.
6. **Inspect the PDUs**
   - In the Event List, click the colored box in the last column of the first row.
   - On the **OSI Model** tab, click **Next Layer >>** repeatedly and read the explanation for each inbound and outbound layer.
   - Repeat for the other events.

![Event list](screenshots/01-event-list.png)
![OSI model view of a PDU](screenshots/02-pdu-osi-model.png)
![Web page displayed on the PC](screenshots/03-web-page.png)

---

## What happens, in order

| # | Event | Meaning |
|---|---|---|
| 1 | DNS request, PC → server | The PC knows only the name and asks which IP address `www.example.com` has |
| 2 | DNS reply, server → PC | The server returns the IP address |
| 3 | HTTP request, PC → server | The PC requests the web page using that IP address |
| 4–5 | HTTP response, server → PC | The server sends the page in two segments |
| 6 | Acknowledgment, PC → server | The PC confirms it received the page |

The filters hide TCP and ARP events. In reality TCP carries the web page (which is why it is sent as segments) and guarantees delivery.

## Observations

- A client must **resolve the name through DNS first**, because it cannot contact a server using only a domain name.
- At each device the PDU is processed layer by layer: application (DNS/HTTP), transport (UDP/TCP), network (IP), data link (Ethernet).
- DNS uses **UDP**, while HTTP uses **TCP**. This can be seen in the transport layer of the OSI Model tab.
- The same server can provide several services (here DNS and HTTP) to the same client.

## Troubleshooting

| Problem | Fix |
|---|---|
| Event list is crowded with unrelated events | Click Show All/None to clear filters, then enable only DNS (IPv4 tab) and HTTP (Misc tab) |
| No DNS or HTTP events appear | The filters were not applied. Reopen *Edit Filters* and check both boxes |
| Simulation stops with a Buffer Full message | Click **View Previous Events** and press Play again |
| PC window is not visible | Double-click the PC in the topology to reopen it |

## What I learned

- The sequence of a web request: DNS resolution, then HTTP request and response, then acknowledgment
- How to use Simulation mode, event filters, and the OSI Model tab to follow a PDU
- Which transport protocol each application protocol uses (DNS over UDP, HTTP over TCP)
- How a single server can offer multiple services to a client

## Files

```
.
├── README.md
├── client-interaction.pka    # Packet Tracer activity file
└── screenshots/
    ├── 01-event-list.png
    ├── 02-pdu-osi-model.png
    └── 03-web-page.png
```

## Source

Based on the Cisco Networking Academy Packet Tracer activity *The Client Interaction*.
