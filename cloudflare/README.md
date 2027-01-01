# Cloudflare: the domain, DNS and email

## 1. Buy the domain

Cloudflare dashboard → **Domain Registration → Register Domains**. Cloudflare sells at cost (a `.com` is about
$10 a year) and the domain's DNS is set up in the same account automatically.

Before buying: search the name on the web and in the app stores for anything similar.

## 2. Point a name at the server

Your domain → **DNS → Records → Add record**:

| Type | Name | IPv4 address | Proxy status | TTL |
|---|---|---|---|---|
| A | `api` | `<server-ip>` | **DNS only** (grey cloud) | Auto |

That makes `api.<your-domain>` reach the server. Check from the Mac after a minute:

```bash
dig +short api.<your-domain>      # prints <server-ip>
```

> **Snag: leave the proxy off (grey cloud).** With the orange cloud, Cloudflare sits in front of the server, and
> Caddy's automatic Let's Encrypt certificate and long-lived WebSocket connections need extra settings. "DNS
> only" sends traffic straight to the server, and Caddy handles https on its own.

No domain yet? For testing, `<server-ip-with-dashes>.sslip.io` (e.g. `1-2-3-4.sslip.io`) resolves to the server
and works with Caddy's certificates too.

## 3. Using the domain elsewhere

- **More names on the same server:** another A record (e.g. `app2`), and another block in the
  [Caddyfile](../server-stack/Caddyfile).
- **Email from the domain** (sign-in codes and the like): email services such as Resend or Brevo give you DNS
  records (SPF, DKIM) to add here to verify the domain. Check DMARC first (section 5).
- **Receiving mail at the domain:** section 4.
- **R2 storage** lives in the same Cloudflare account: [../r2/](../r2/).

## 4. An address at your domain that forwards to your inbox (Email Routing)

Free, receiving only: mail to `hello@<your-domain>` lands in your own inbox (Gmail or similar). Good for a contact
address on a website or an app store page.

1. Your domain → **Email → Email Routing → Get started**.
2. **Destination address:** your own inbox. Cloudflare emails it a link; click it to verify.
3. **Custom address:** `hello` → action **Send to an email** → the destination above. Save.
4. Cloudflare offers to add the DNS records it needs: **MX** records, an **SPF** TXT record and a **DKIM** record.
   Let it add them (**Add records and enable**). If the domain already has MX records from another mail service,
   it asks you to remove them first.
5. **Catch-all address** (Routing rules): set it to **Drop**, so mail to any other name at the domain goes nowhere
   instead of piling up in your inbox.
6. Test: send a mail to `hello@<your-domain>` and check it arrives.

> **Snag: test from a different account.** A mail sent from the same inbox it forwards to may never show up
> (Gmail, for one, hides its own mail coming back), so the routing looks broken when it isn't. Send the test from
> another address.

Good to know:
- **Replying as `hello@`** needs a sending service (Resend, Brevo or similar) with its own DNS records. A reply
  from your inbox comes from your own address, so it shows the sender the personal address the forwarding was
  hiding.
- **Privacy policy:** mail to that address now passes through Cloudflare and sits in your own mailbox. Say so if
  your policy lists who handles data.

## 5. Stop others sending mail as your domain (DMARC)

Until your domain says otherwise, anyone can send mail that claims to be from `hello@<your-domain>` (a classic way
to phish people). A DMARC record tells receiving mail servers what to do with mail that fails the checks.

1. Your domain → **Email → DMARC Management**, and turn it on. It's free and gives you a report address that collects
   the daily reports from the big mail providers and shows them as a dashboard.
2. It offers a **TXT** record named `_dmarc`. Start gentle:

   ```
   v=DMARC1; p=none; sp=reject; rua=mailto:<the report address Cloudflare gives>
   ```

   `p=none` only watches; `sp=reject` already refuses fakes from subdomains. It also refuses a subdomain's real
   mail if that mail fails the checks: if a service already sends from a subdomain (e.g. `mail.<your-domain>`),
   make sure its DKIM is set up for that subdomain first, or leave `sp` out until it is.
3. Check it's live: `dig +short TXT _dmarc.<your-domain>`.
4. **After one or two weeks** of reports showing no real sender failing: change it to `p=reject; sp=reject`.

> **Snag: don't send the reports to your contact address.** The reports are daily machine-readable files from
> every big provider; sent to `hello@` they bury real mail. Use the report address Cloudflare gives.

> **Before you start sending mail from the domain** (a sign-in code service, a newsletter): add that service's
> DKIM record (and its SPF include) and check in the reports that its mail passes, **before** the first real
> mail. With `p=reject`, mail from a service that isn't set up yet is thrown away, your own included.
