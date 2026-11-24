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

## 8. API Tokens, OAuth & Your Airgap

This is the part you intuited with *"for the airgap"*:

- **Your Cloudflare login** is the master key to your entire account — it can change DNS, redirect your email, delete domains, or change billing. Keeping that login **only on your iPhone** is great security hygiene.
- **A Scoped API Token** follows the **Principle of Least Privilege**: instead of giving your laptop the master key, you mint a single-purpose key that says *"Holder may ONLY upload files to Cloudflare Pages."*
  - Even if someone stole that token from your Mac, they **cannot** touch Porkbun, **cannot** edit your DNS records, **cannot** hijack `mail@chris-shih.com`, and **cannot** log into your Cloudflare dashboard.
  - And you can revoke that token in one tap on your iPhone anytime.

---

## 9. Quick Glossary

- **Registrar:** Company where you buy/renew a domain name (Porkbun).
- **DNS:** Phonebook mapping domain names to IPs/services (Cloudflare).
- **Nameserver:** The server that officially answers DNS questions for a domain.
- **TTL:** How long other servers cache a DNS answer before re-checking.
- **CDN:** Worldwide network of edge servers serving your files close to users.
- **Static Site:** Pre-built HTML/CSS/JS files with no backend server or database.
- **Wrangler:** Cloudflare's command-line tool that uploads `dist/` to Cloudflare Pages.
- **TLS / HTTPS:** Encryption + identity certificate for secure web traffic.
- **MX / TXT:** DNS records used for email delivery (MX) and anti-spam verification (TXT).
- **Scoped API Token:** A restricted password that only grants one narrow permission (like Pages deploy).

---

## 10. Post-Flight iPhone Checklist (4 Steps)

Whenever you're back online and ready to go live:
1. **Cloudflare API Token (iPhone):** Create a Custom Token with just **Account → Cloudflare Pages → Edit** and paste it to me so I deploy `chris-shih`.
2. **Porkbun → Cloudflare (iPhone):** Add `chris-shih.com` in Cloudflare (Free plan), copy the 2 `*.ns.cloudflare.com` nameservers, and paste them into Porkbun under **Authoritative Nameservers**.
3. **Custom Domains (iPhone):** In Cloudflare → **Workers & Pages → `chris-shih` → Custom domains**, add `chris-shih.com` and `www.chris-shih.com`.
4. **Email Routing (iPhone):** In Cloudflare → **`chris-shih.com` → Email → Email Routing**, route `mail@chris-shih.com` → `chrisshih2@gmail.com` and tap the verification link in Gmail.
