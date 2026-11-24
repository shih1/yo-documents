# How the Internet Serves `chris-shih.com`
*A flight-friendly guide to DNS, nameservers, Cloudflare Pages, custom email, and API-token security — in plain English.*

---

## 1. The Big Picture: 4 Separate Jobs

When you own a website like `chris-shih.com`, four different jobs have to happen behind the scenes. People get confused because companies often bundle them together, even though they are completely separate layers:

| Job | Real-World Analogy | Who Does It for `chris-shih.com` |
|---|---|---|
| **1. Domain Registrar** | The DMV / deed office that says *you own the name* | **Porkbun** |
| **2. DNS Host** | The phonebook that turns `chris-shih.com` into a server address | **Cloudflare DNS** |
| **3. Web Host / CDN** | The building (actually 300+ mini buildings worldwide) holding your HTML files | **Cloudflare Pages** |
| **4. Email Routing** | The mailroom that forwards letters addressed to `mail@chris-shih.com` | **Cloudflare Email Routing → Gmail** |

> [!TIP]
> You don't have to transfer your domain away from Porkbun to use Cloudflare. Porkbun keeps holding the deed (you renew the domain there once a year), and you just tell Porkbun: *"Hey, let Cloudflare answer all phonebook questions for my domain."*

---

## 2. What Is DNS?

Computers on the internet don't actually know what `chris-shih.com` means. They only talk to each other using **IP addresses** — numeric coordinates like `172.67.154.82` (IPv4) or `2606:4700:3034::ac43:9a52` (IPv6).

**DNS (Domain Name System)** is the global, hierarchical phonebook that translates human names (`chris-shih.com`) into machine addresses (`172.67.154.82`).

### How a DNS lookup actually works
When your friend types `chris-shih.com` on their phone, their phone asks a chain of servers (usually in under 30 milliseconds):

```mermaid
flowchart LR
    Phone["Friend's Phone"] -->|"1. Where is chris-shih.com?"| Resolver["Recursive Resolver (ISP / 1.1.1.1 / 8.8.8.8)"]
    Resolver -->|"2. Who handles .com?"| Root["Root Server (.)"]
    Resolver -->|"3. Who handles chris-shih.com?"| TLD[".com TLD Server"]
    TLD -->|"Ask Cloudflare's nameservers"| Resolver
    Resolver -->|"4. Give me the IP for chris-shih.com"| Auth["Authoritative Nameserver (*.ns.cloudflare.com)"]
    Auth -->|"172.67.x.x"| Resolver
    Resolver -->|"172.67.x.x"| Phone
```

### What are "Nameservers"?
Notice step 3 above! The `.com` registry needs to know **which company holds the official, authoritative phonebook page** for `chris-shih.com`. That's your **Authoritative Nameservers**.

- **Right now:** Porkbun's default nameservers (`curitiba.ns.porkbun.com`, etc.) are listed at the `.com` registry. When anyone asks for `chris-shih.com`, Porkbun answers.
- **After you paste Cloudflare's 2 nameservers into Porkbun:** Porkbun updates the `.com` registry to point to something like `ada.ns.cloudflare.com` and `bob.ns.cloudflare.com`. From that point on, Cloudflare answers all DNS lookups for your domain.

### What is "DNS Propagation" and TTL?
Every DNS answer comes with a **TTL (Time To Live)** — a countdown timer (e.g., 300 seconds = 5 minutes, or 3600 seconds = 1 hour) that tells resolvers: *"Remember this answer for X minutes so you don't have to ask again."*

When you switch nameservers at Porkbun, resolvers around the world slowly let their old cached answers expire and fetch the new Cloudflare ones. That's **propagation** — usually 5–30 minutes in practice, though registries say "up to 48 hours" to be safe.

---

## 3. DNS Records Decoded

Inside Cloudflare DNS, your domain's "phonebook page" is just a small table of **records**. You only need to know 5 types:

| Record Type | What It Means | Example for `chris-shih.com` |
|---|---|---|
| **A** | Maps a name to an **IPv4** address | `chris-shih.com` → `172.67.x.x` |
| **AAAA** | Maps a name to an **IPv6** address | `chris-shih.com` → `2606:4700:...` |
| **CNAME** | An **alias** — points one name to another name | `www.chris-shih.com` → `chris-shih.pages.dev` |
| **MX** | **Mail Exchanger** — tells the world which servers accept email for your domain | `chris-shih.com` → `route1.mx.cloudflare.net` |
| **TXT** | Arbitrary **text notes** — used to prove ownership and prevent email spoofing | `v=spf1 include:_spf.mx.cloudflare.net ~all` |

> [!NOTE]
> When you attach `chris-shih.com` in **Cloudflare Pages → Custom domains** and turn on **Cloudflare Email Routing**, Cloudflare automatically creates the `CNAME`, `MX`, and `TXT` records for you — you won't have to type them by hand!

---

## 4. What Happens When Someone Visits `/yap/galaxy-piano`

Here's the entire journey from tapping a link to hearing Web Audio and seeing 65,536 WebGL2 particles:

```mermaid
sequenceDiagram
    participant B as Browser (iPhone/Laptop)
    participant DNS as Cloudflare DNS
    participant Edge as Nearest Cloudflare Edge Server
    B->>DNS: What is the IP of chris-shih.com?
    DNS-->>B: Nearest Cloudflare Anycast IP
    B->>Edge: TLS Handshake (HTTPS encryption)
    Edge-->>B: Valid SSL Certificate for chris-shih.com
    B->>Edge: GET /yap/galaxy-piano
    Edge-->>B: dist/yap/galaxy-piano/index.html (tiny HTML + inline CSS)
    B->>Edge: GET /demos/galaxy-piano/
    Edge-->>B: dist/demos/galaxy-piano/index.html (WebGL2 + Web Audio synth)
    Note over B: Browser runs WebGL2 & Web Audio locally on the visitor's GPU/CPU
```

Notice something cool: **no server is running code** when someone visits your blog. Your Mac already compiled your Markdown into plain HTML files (`dist/`), and Cloudflare just hands those static files out from whichever of its ~300+ global data centers is physically closest to the visitor.

---

## 5. Static Sites, CDNs & Cloudflare Pages

### Dynamic vs. Static Sites
- **Dynamic site** (like WordPress or a traditional web app): Every time someone loads a page, a backend server wakes up, queries a database, stitches HTML together, and sends it back. More moving parts, slower, costs money to keep running, and can get hacked or crash under traffic.
- **Static site** (your `chris-shih` setup): You run `node build.mjs` once on your Mac. It reads `home.md`, `about.md`, and `posts/*.md`, turns them into plain `.html` files + `rss.xml` inside `dist/`, and copies `public/demos/galaxy-piano/index.html` right alongside them.

### What is a CDN?
**CDN = Content Delivery Network.** Instead of storing your `dist/` folder on one computer in Virginia (which would feel sluggish to someone in Tokyo), Cloudflare Pages copies `dist/` to servers all over the world. That's why static sites on Cloudflare Pages load almost instantly and cost **$0/month** on the free tier.

### Why `--branch main`?
Cloudflare Pages has two concepts:
- **Production branch** (`main`) → live at `https://chris-shih.com` and `https://chris-shih.pages.dev`.
- **Preview branches** (anything else) → temporary URLs like `https://abc123.chris-shih.pages.dev`.

By always running `wrangler pages deploy dist --project-name chris-shih --branch main`, every `pnpm run publish` updates your live site directly — no GitHub required.

---

## 6. HTTPS & TLS (The Lock Icon)

When a URL starts with `https://` instead of `http://`, two things happen automatically:
1. **Encryption:** Nobody on airport Wi-Fi or your ISP can read or tamper with the traffic between the visitor and your site.
2. **Identity:** A **TLS/SSL Certificate** cryptographically proves that the server responding really owns `chris-shih.com`.

Years ago, setting up SSL certificates was painful and expensive. Today, Cloudflare automatically issues and renews a free TLS certificate for `chris-shih.com` and `www.chris-shih.com` the moment your DNS points to them.

---

## 7. How Custom Email Works (`mail@chris-shih.com`)

Email uses the exact same DNS phonebook, just with **MX** and **TXT** records instead of **A/CNAME**.

### Forwarding vs. Full Email Hosting
- **Full email hosting** (Google Workspace, Fastmail, Proton): You pay ~$3–$6/month for an actual inbox and storage at `@chris-shih.com`.
- **Email Routing / Forwarding** (Cloudflare Email Routing — **free**): Cloudflare doesn't store your emails. When someone emails `mail@chris-shih.com`, their mail server looks up your **MX** record, delivers the message to Cloudflare, and Cloudflare immediately forwards it into your existing Gmail (`chrisshih2@gmail.com`).

### The 3 Anti-Spam Acronyms (SPF, DKIM, DMARC)
Email was invented in the 1970s with zero security — anyone could claim to be `ceo@google.com`. Three `TXT` records in DNS fix that:
- **SPF** (*Sender Policy Framework*): A list of servers allowed to send/forward mail for your domain.
- **DKIM** (*DomainKeys Identified Mail*): A cryptographic signature stamped on each email proving it wasn't altered in transit.
- **DMARC**: The policy telling receiving servers (like Gmail) what to do if SPF or DKIM fail (e.g., send to spam or reject).

Cloudflare sets up the required MX + SPF records automatically when you enable Email Routing. *(Note: Cloudflare Email Routing is for **receiving** mail. If you later want to **send** replies as `mail@chris-shih.com` from Gmail, you can add a free SMTP relay or upgrade to a hosted mailbox anytime.)*

---

## 8. Running Your Own Email Server (And Why Email ≠ Texting)

People often assume email works like texting (SMS / iMessage) or like hosting a website. It's actually a completely different beast.

### Why email is fundamentally different from texting
- **Texting (SMS / iMessage / WhatsApp)** is a **walled garden**. Your phone talks to a single central company (Apple, Meta, or your cell carrier). You cannot spin up your own SMS server on a laptop and text a stranger's iPhone.
- **Email** is an **open, federated protocol** from the 1970s–80s. There is no central "Email Company." Gmail, Outlook, Proton, and a Raspberry Pi in your closet are all peers speaking the exact same open rules — anyone can run a mail server and exchange mail with anyone else on Earth.

### How an email server actually works (2 protocols, not 1)
A web server only speaks one protocol (HTTP). A full email server has to speak **two completely different protocols** for two different jobs:

1. **SMTP (*Simple Mail Transfer Protocol* — ports `25`, `465`, `587`):** The **postal truck** that moves mail *between servers* (and accepts outgoing mail from your phone).
   - It is **store-and-forward**: if your server goes offline for an hour, Gmail doesn't immediately bounce the email — it queues it and keeps retrying for 48–72 hours.
2. **IMAP (*Internet Message Access Protocol* — port `993`):** The **mailbox reader** that lets your iPhone's Mail app sync folders, read/unread flags, and drafts from your server. *(The older version was POP3, which just downloaded mail and deleted it off the server.)*

```mermaid
flowchart LR
    Friend["Friend on Gmail"] -->|"1. SMTP (port 25)"| MTA["Your MTA (e.g. Postfix / Stalwart)"]
    MTA -->|"2. Spam check"| Spam["Spam Filter (Rspamd)"]
    Spam -->|"3. Save to disk"| Store["Mailbox Storage (Maildir)"]
    Store <-->|"4. IMAP (port 993)"| Phone["Your iPhone Mail App"]
    Phone -->|"5. Submit outgoing (port 587)"| MTA
    MTA -->|"6. Sign DKIM + SMTP (port 25)"| Gmail["Gmail's MX Server"]
```

### The 4 pieces inside a self-hosted mail server
If you run your own mail server on a Linux VPS (virtual private server), it's usually made of four pieces — or a modern all-in-one bundle that installs them together:
- **MTA (Mail Transfer Agent):** Talks SMTP to the internet (e.g., **Postfix**).
- **MDA / IMAP Server:** Stores messages on disk and serves them to your phone/laptop (e.g., **Dovecot**).
- **Spam & Signing Engine:** Blocks incoming spam and stamps outgoing mail with your **DKIM** signature (e.g., **Rspamd**).
- **Webmail (optional):** Browser inbox like **Roundcube** or **SnappyMail**.

> [!TIP]
> Nobody wires these up by hand anymore unless they're learning Linux for fun. Modern all-in-one stacks like **Stalwart** (single Rust binary), **Mail-in-a-Box**, **Mailcow**, or **Mailu** set up all four pieces automatically.

### The catch: why self-hosting email is famously hard
Running the software takes 20 minutes. **Getting Gmail and Outlook to trust your server** is the real boss fight:

1. **Port 25 is blocked almost everywhere:** Outbound server-to-server email uses port `25`. Home ISPs (Comcast, AT&T, etc.) and many cloud providers block port `25` by default to stop hacked devices from blasting spam. You need a VPS host that allows port `25` (like Hetzner, BuyVM, or Vultr/Linode after a support ticket).
2. **Reverse DNS (PTR record):** For websites, DNS only goes forward (`chris-shih.com → 1.2.3.4`). For email, Gmail checks **backwards** too: *"Does `1.2.3.4` point back to `mail.chris-shih.com`?"* You have to configure this **PTR record** inside your VPS provider's dashboard — if it doesn't match, Gmail often rejects your mail immediately.
3. **IP Reputation:** A brand-new VPS IP has zero history (or worse, a spammer rented it last month). Even with perfect SPF, DKIM, and DMARC, Microsoft and Gmail may silently drop your first emails into Spam until your IP builds a clean track record.
4. **You're now on call:** Unlike your static blog (which Cloudflare keeps online forever for $0), if your VPS disk fills up or crashes, your inbox stops receiving mail until you fix it.

### The 3 realistic tiers for `mail@chris-shih.com`

| Tier | How It Works | Cost | Effort / Deliverability |
|---|---|---|---|
| **1. Forwarding (our plan)** | Cloudflare Email Routing → Gmail | **$0/mo** | Zero maintenance; receive-only |
| **2. Self-host + SMTP Relay** | Run your own inbox (Stalwart/Mailcow), but send outgoing mail through a trusted relay (Amazon SES, Postmark, Resend) | **~$5/mo** | Great learning project; skips the Gmail spam-folder nightmare |
| **3. Full Self-Hosted** | Your own VPS with port `25` open, PTR record, SPF/DKIM/DMARC, backups | **~$5/mo** | Maximum sovereignty & fun to learn, but you manage deliverability & uptime |

> [!IMPORTANT]
> If you ever want to try self-hosting email as a weekend project, **Tier 2 (self-host + SMTP relay)** is the sweet spot: you own your entire inbox and learn how SMTP/IMAP/DKIM work, without fighting Gmail's spam filters on a fresh VPS IP.

---

## 9. API Tokens, OAuth & Your Airgap

This is the part you intuited with *"for the airgap"*:

- **Your Cloudflare login** is the master key to your entire account — it can change DNS, redirect your email, delete domains, or change billing. Keeping that login **only on your iPhone** is great security hygiene.
- **A Scoped API Token** follows the **Principle of Least Privilege**: instead of giving your laptop the master key, you mint a single-purpose key that says *"Holder may ONLY upload files to Cloudflare Pages."*
  - Even if someone stole that token from your Mac, they **cannot** touch Porkbun, **cannot** edit your DNS records, **cannot** hijack `mail@chris-shih.com`, and **cannot** log into your Cloudflare dashboard.
  - And you can revoke that token in one tap on your iPhone anytime.

---

## 10. Quick Glossary

- **Registrar:** Company where you buy/renew a domain name (Porkbun).
- **DNS:** Phonebook mapping domain names to IPs/services (Cloudflare).
- **Nameserver:** The server that officially answers DNS questions for a domain.
- **TTL:** How long other servers cache a DNS answer before re-checking.
- **CDN:** Worldwide network of edge servers serving your files close to users.
- **Static Site:** Pre-built HTML/CSS/JS files with no backend server or database.
- **Wrangler:** Cloudflare's command-line tool that uploads `dist/` to Cloudflare Pages.
- **TLS / HTTPS:** Encryption + identity certificate for secure web traffic.
- **MX / TXT / PTR:** DNS records for mail routing (MX), anti-spam rules (TXT), and reverse IP-to-domain checks (PTR).
- **SMTP / IMAP:** The two email protocols — SMTP moves mail between servers; IMAP syncs your inbox to your phone/laptop.
- **Scoped API Token:** A restricted password that only grants one narrow permission (like Pages deploy).

---

## 11. Post-Flight iPhone Checklist (4 Steps)

Whenever you're back online and ready to go live:
1. **Cloudflare API Token (iPhone):** Create a Custom Token with just **Account → Cloudflare Pages → Edit** and paste it to me so I deploy `chris-shih`.
2. **Porkbun → Cloudflare (iPhone):** Add `chris-shih.com` in Cloudflare (Free plan), copy the 2 `*.ns.cloudflare.com` nameservers, and paste them into Porkbun under **Authoritative Nameservers**.
3. **Custom Domains (iPhone):** In Cloudflare → **Workers & Pages → `chris-shih` → Custom domains**, add `chris-shih.com` and `www.chris-shih.com`.
4. **Email Routing (iPhone):** In Cloudflare → **`chris-shih.com` → Email → Email Routing**, route `mail@chris-shih.com` → `chrisshih2@gmail.com` and tap the verification link in Gmail.
