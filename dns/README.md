# DNS records for kevinnanakdewa.com

- `kevinnanakdewa.com-bluehost-backup-2026-12-15.txt` — full zone file exported from Bluehost **before** the GitHub Pages migration. Reference copy. Do not import this unless rolling back.
- `kevinnanakdewa.com-new.zone` — zone file that was imported into Bluehost on 2026-12-15 to move the website to GitHub Pages while preserving Resend (Crux) email sending. Contains only: GitHub Pages A records, www CNAME, Resend records, DMARC, NS.

## Records that MUST stay (Resend / Crux login emails)

- `rsend.mail` CNAME → `rsend.forge.rmta.net.`
- `send.mail` CNAME → `send.forge.rmta.net.`
- `resend._domainkey.mail` TXT (Resend DKIM key)

## Website records (GitHub Pages)

- Apex A records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- `www` CNAME → `kevin-627.github.io.`
