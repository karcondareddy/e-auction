# e-Auction

A live auction site. People list things to sell, bid against each other in
real time, and message sellers with end-to-end encryption.

**Live:** [auction.karconda.com](https://auction.karconda.com). Use **Try the
demo account** to bid straight away. Money on the site is simulated, so
nothing is ever charged.

Built with Node.js, Express, Socket.IO, SQLite and plain JavaScript. The
source code is not public; this repository holds screenshots and a
description of how it works.

![The home page, with a lot taking bids live](screenshots/home.png)

## What it does

- **Live bidding.** Prices, clocks and bid lists update in every open browser
  the moment someone bids.
- **Auto-bid.** Set the most you'd pay, and the site bids for you one step at
  a time, only as much as it takes to keep you ahead.
- **No sniping.** A bid in the last two minutes keeps the lot open for two
  minutes more, so others get a chance to answer.
- **A wallet with escrow.** Your money is held while you lead and returned the
  moment you're outbid. When you win, it waits until you confirm the item
  arrived. Buyers can report a problem, and the admin settles disputes.
- **Encrypted chat.** Messages and photos between buyer and seller are
  encrypted in the browser. The server only ever stores ciphertext.
- **Selling tools.** Photos are resized and stripped of location data in the
  browser, drafts save themselves, and unsold lots can be relisted in two
  clicks. Reserve and Buy Now prices are optional.
- **An admin panel.** Users, lots, payouts, disputes, an audit log the
  database won't let anyone edit, site settings that apply without a restart,
  and encrypted backups.

| A lot | Browsing |
| --- | --- |
| ![A lot with its price, clock and auto-bid](screenshots/lot.png) | ![Browsing live lots](screenshots/browse.png) |

![The admin overview](screenshots/admin.png)

## How it works

```mermaid
flowchart TB
    B[Browser] --> C[Cloudflare]
    C --> T[Cloudflare Tunnel] --> A[Linux server<br/>Node.js + Socket.IO]
    A --> D[(SQLite)]
```

- **Every rupee is exact.** Money is stored as whole paise, and every change
  happens inside one database transaction under a lock, so two bids can
  never interleave and a failed step leaves nothing half done. Every balance
  change writes a statement entry, and the tests check that each statement
  adds up to its balance.
- **One address for everything.** Pages, the API and live updates come from
  the same address, which keeps sign-in cookies and the cross-site checks
  simple and strict.
- **No open web ports.** The server connects out to Cloudflare through a
  tunnel, so its IP address isn't public and it doesn't accept web traffic
  directly.
- **Fast from far away.** Each page's scripts arrive as one file, versioned by
  its contents, so browsers and Cloudflare keep it near the visitor until a
  new release changes it.

## Security

- **A+** on Mozilla Observatory and securityheaders.com: a strict Content
  Security Policy with nothing inline, HSTS, and no third-party scripts,
  fonts or trackers.
- Passwords are hashed with bcrypt. Ten wrong passwords lock an account for
  15 minutes, whatever address they come from. Admin sessions end after 30
  minutes without activity.
- Emails, phone numbers, bank details and addresses are encrypted at rest
  with AES-256-GCM, and the key can be rotated.
- Uploaded photos are checked by their actual bytes, and their hidden
  metadata (GPS location, camera details) is removed twice: in the browser
  and again on the server.
- Sign-in, sign-up, bids, listings, messages and payouts are rate limited,
  and Cloudflare adds its own limit on sign-in and sign-up.

## Limits worth knowing

- Money is simulated. Deposits are pretend top-ups and payouts never reach a
  bank.
- The demo account is shared by every visitor, so you may see other people's
  demo bids. Its password, details and bank account can't be changed.
- End-to-end encryption on the web means trusting the site to send honest
  code, and it hides message content, not who talked to whom. Bids and
  prices are not end-to-end encrypted, because the server has to see them to
  run auctions.
- The server is a small one in the US, so pages take a moment longer from
  far away.

## Contact

Sai Harshith Reddy Karconda · [karconda.com](https://karconda.com) ·
contact@karconda.com

---

© 2026 Sai Harshith Reddy Karconda. All rights reserved. See [LICENSE](LICENSE).
