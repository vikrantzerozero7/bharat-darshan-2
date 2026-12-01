# Bharat Darshan 2 — public

Naya parallel system. **Original `bharat-darshan` repo ko kuch nahi kiya gaya** — wo waise hi hai.

## Structure

| Path | Kya hai |
|---|---|
| `.github/workflows/` | 4 refresh workflows + Cloudflare Pages deploy |
| `tourism/` | Site (HTML/CSS/JS/data) — Cloudflare Pages yahan se deploy hoti hai |
| `state/` | Discovery seed, cache, progress aur reports (public data) |

## Private code

Asli code is repo me **nahi** hai. Har workflow runtime me is repo ko checkout karti hai:

```
vikrantzerozero7/bharat-darshan-2-private
```

Secret: `PRIVATE_CODE_TOKEN` (already set). Ye token sirf private code repo ko read karne ke liye hai.

## Cloudflare deploy

Deploy workflow: `.github/workflows/cloudflare-pages-deploy.yml`

Aapko 2 secrets add karne honge:

- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

Project name: `bharat-darshan-2`

## Workflows

- `Tourism data refresh` — discovery + build, 50-place checkpoints, chain signal
- `Alive refresh` — mojibake repair + agla Tourism run dispatch
- `Complete refresh` — manual full rebuild
- `Watermark OCR refresh` — alag se OCR/crop work
- `Cloudflare Pages deploy` — `tourism/**` badlate hi deploy
