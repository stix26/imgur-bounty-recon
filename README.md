# Imgur.com Reconnaissance Summary

## Subdomain Enumeration
- **Tool:** subfinder
- **Subdomains discovered:** 34,670
- **Live hosts (HTTP response not empty):** 1,725

Widespread user-created vanity subdomains (`*.imgur.com`); many non-standard hostnames likely from DNS scraping.

## Live Hosts
- Most live hosts return **HTTP 301** (redirect to main site or user profile).
- Notable system subdomains that resolve: `api.imgur.com`, `auth.imgur.com`, `i.imgur.com`, `cdn.imgur.com`, `www.imgur.com`, `app.imgur.com`, `blog.imgur.com`, `account.imgur.com`, `mail.imgur.com`, `admin.imgur.com`.

## CORS Configuration
| Host | ACAO Header | Notes |
|------|-------------|-------|
| `api.imgur.com` | `*` | **Permissive wildcard** – any origin allowed |
| `i.imgur.com` | `*` | Image CDN; wildcard expected for embedding |
| `imgur.com` | `https://imgur.com` | Origin reflection restricted to self |
| `auth.imgur.com` | `https://imgur.com` | Self only |
| `www.imgur.com` | `https://imgur.com` | Self only |
| `app.imgur.com` | `https://imgur.com` | Self only |
| `account.imgur.com` | `https://imgur.com` | Self only |
| `admin.imgur.com` | `https://imgur.com` | Self only |
| `support.imgur.com` | `https://imgur.com` | Self only |
| `mail.imgur.com` | `https://imgur.com` | Self only |
| `blog.imgur.com` | `https://imgur.com` | Self only |
| `cdn.imgur.com` | `https://imgur.com` | Self only |
| `upload.imgur.com` | `https://imgur.com` | Self only |
| `help.imgur.com` | *(none)* | No CORS header |

## Exposed Endpoints (Main Domain)
| Endpoint | Status | Size | Notes |
|----------|--------|------|-------|
| `/.git/config` | 200 | 6,675 | Returns homepage HTML (catch-all 404), **not** actual `.git/config` |
| `/.env` | 200 | 6,675 | Same catch-all behavior |
| `/robots.txt` | 200 | 352 | Legitimate `robots.txt` – disallows `/account/`, `/delete/`, `/download/`, `/logout/`, `/removalrequest/`, `/search?`, `/1/`, `/2/`, `/3/` (except specific paths) |
| `/sitemap.xml` | 301 | 0 | Redirects to `https://imgur.com/` |

## Notes
- `api.imgur.com` wildcard CORS (`*`) should be reviewed – if sensitive/authenticated data is served, it could be accessed cross-origin by any site.
- Catch-all routing (200 on arbitrary paths) masks whether actual sensitive files exist.
- `robots.txt` is properly configured.
