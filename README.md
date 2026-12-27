# Hypnosis Studio

The code behind [hypnosisstudio.app](https://hypnosisstudio.app): a store that sells guided self-hypnosis audio
programs. A buyer picks one of five themes and a male or female voice, pays once through Stripe, and gets an
email with a link to download a four-track program (three 13-minute tracks and one of 7 minutes, about 46 minutes in all) made of narration, a whispered
suggestion layer and a tone bed.

The programs are relaxation and self-development audio. Nothing in this repo makes or tests a medical or
therapeutic claim.

> [!WARNING]
> **A push to `main` deploys to production**, and the site takes real payments. `.github/workflows/deploy.yml`
> deploys every push to `main`, merged pull requests included, with no path filter. See [Deploy](#deploy).

## How it works

1. **Catalog.** There are five themes (`polymath`, `golden_thread`, `inner_studio`, `open_gate`, `river`) and
   two voice sets, so ten programs. The scripts are written in advance and kept in `engine/scripts/` as segment
   JSON. Nothing generates them per buyer, and buyers don't type anything that gets voiced.
2. **Checkout.** `POST /api/checkout` opens a Stripe Checkout session at `PROGRAM_PRICE_CENTS` (default 3900, so
   $39). Stripe collects the buyer's email.
3. **Fulfilment.** On Stripe's signed `checkout.session.completed` webhook, the server delivers the pre-rendered
   catalog program when it has passed QA and been approved (`engine/catalog.json`). Otherwise it renders the
   program on the spot. That takes 15–20 minutes and buys about 16,000 characters of ElevenLabs speech.
4. **Refunds.** If a render fails, the server refunds the full amount through Stripe's API by itself. A sweep
   retries a refund that couldn't be issued, up to a limit.
5. **Delivery.** The server emails the buyer a `/program/<id>` link through Resend, then serves the files from
   it for as long as the retention window allows.

## Rendering (engine/)

`engine/render_program.py` renders all four tracks for one theme and voice set:
scripting → voicing → whisper layer → entrainment bed → mastering and QA.

- **Voices:** ElevenLabs `eleven_v3` text-to-speech, a soft narrator plus a whisper voice for the suggestion
  phase. Audio is cleaned and mastered locally with NumPy and SciPy, and laid over a 16-minute background pad.
- **The pads (`engine/pads/*.wav`) aren't in git.** They live only on the server, so a full render needs them.
  `--dry-run` checks the scripts and pad lengths without calling ElevenLabs.
- **Segment cache:** each spoken segment is cached by its content, so a retried job and identical segments
  across programs aren't paid for twice.
- **QA** measures loudness and the tone bed and, when `faster_whisper` is installed, transcribes the whisper
  layer locally. Production sets `HYPNO_SKIP_QA=1`.

[engine/README.md](engine/README.md) covers the two-stage track pipeline in detail.

## Services and costs

| Service | Used for | Cost |
|---|---|---|
| ElevenLabs | Text-to-speech for each render | Per character. A full program is about 16k characters. Capped by `MAX_JOBS_PER_DAY` (default 6) and `MONTHLY_CHAR_BUDGET` (default 500,000 characters), both checked before a render starts |
| Stripe | Checkout, and automatic refunds of failed renders (REST calls with `fetch`, no SDK) | Stripe's fees on each sale |
| Resend | The delivery email | Resend's sending plan |

There's no AI text generation. ElevenLabs receives only the fixed scripts, Stripe and Resend receive the buyer's
email address, and the server keeps an order record for each sale. [ENVIRONMENT.md](ENVIRONMENT.md) lists every
setting, the key scopes, and where each one is read.

## Layout

| Path | What it is |
|---|---|
| `server.js` | Zero-dependency Node server: serves `web/dist`, plus the API (`/api/checkout`, `/api/stripe/webhook`, orders, jobs, catalog and sample files, `/api/health`). Spawns render workers |
| `web/` | The storefront: React, TypeScript, Vite, shadcn/ui. Prices and copy shown here are display text, pinned to the server by tests |
| `engine/` | The Python render pipeline, the catalog manifest and QA |
| `deploy/` | The nginx site config and the deploy helper scripts (render-idle wait, catalog check, sample cutting) |
| `test/` | `npm test`: `node --test` against a real spawned server (checkout, webhook, refunds, quotas, retention, delivery) |
| `DESIGN.md`, `docs/design/` | Visual design |

## Run it locally

Node 24 (the server needs at least 20.12 for `process.loadEnvFile`).

```bash
npm test                         # server tests, no network
cd web && npm install && npm run build && cd ..
cp .env.example .env             # ELEVENLABS_API_KEY; see ENVIRONMENT.md for the rest
npm start                        # http://127.0.0.1:4100
```

Without Stripe settings the paid path is off. With a Stripe key, checkout creates real sessions on that account,
so use test-mode keys. The engine needs a Python venv with NumPy, SciPy, `soundfile` and PyAV; it calls ElevenLabs over plain HTTP
(there's no requirements file in the repo; see DEPLOYMENT.md), plus the pads, so a real render is a server job.

## Deploy

Every push to `main` runs `deploy.yml`. It joins the tailnet, connects to the server over SSH, updates
`/srv/hypnosis-studio`, and **waits until no render is in flight** before restarting the service, because a
restart would kill a render a buyer has paid for. If a render is still running after 25 minutes, the deploy
fails instead of restarting. A smoke test follows the restart. [DEPLOYMENT.md](DEPLOYMENT.md) has the full
picture, and [SETUP-REQUIRED.md](SETUP-REQUIRED.md) lists the values production needs.

## License

No license file. All rights reserved.
