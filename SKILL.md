---
name: reeltor
description: Build and operate an automated real estate listing video outreach pipeline. Finds active listings from Zillow (US), Bayut (UAE), Rightmove (UK), Realtor.ca (Canada), and Domain (Australia), generates cinematic AI videos using Google Veo, uploads to Google Drive, and sends cold outreach emails to listing agents via AgentMail. Runs once daily via cron. Use when building or running an automated real estate video outreach operation.
---

# Reeltor — AI Real Estate Listing Video Outreach

Automated pipeline: find a listing → generate a cinematic Veo video → upload to Drive → email the agent.

**Stack:** Google Veo (video gen) · ElevenLabs (voiceover) · AgentMail (email delivery) · Google Drive (hosting) · Notion (pipeline tracking)

---

## ✅ Confirmed Approved Output — Reference Standard

### Gold Standard Run — Hinsdale IL
**$4,995,000 | 5bd/6ba | 15,000 sqft | Coldwell Banker Realty**
- Veo model: `veo-2.0-generate-001` (3.x quota-exhausted; 2.0 still excellent)
- Photo order: exterior → dining → living_room → kitchen → bedroom → bathroom
- **Overlay: glassmorphic pill overlay** — canonical reference for overlay quality
- Voice: Laura (`FGY2WhTYpPnrIDTdsKH5`), `eleven_v3`, 1.1x speed
- Final encode: CRF 20 master + CRF 26 delivery copy

**What made this run excellent:**
- Glassmorphic pills (address top-left, price+brokerage bottom-left, agent+email bottom-right)
- Gold agent email displayed in pill — tells recipient exactly who to follow up with
- Times New Roman throughout — luxury feel without being stiff
- 6 × 5s clips = 30s total — pacing lets each space breathe
- Laura voiceover at 1.1x — confident, not breathless

**Canonical parameters (confirmed across multiple runs):**
- 6 hero photos cropped to 16:9 (1920×1080) via PIL before Veo
- 6 clips × 5 seconds = 30 seconds total
- Overlay: PIL-generated transparent RGBA PNG composited POST-Veo via FFmpeg `overlay=0:0`
- Voice: Laura (`FGY2WhTYpPnrIDTdsKH5`), `eleven_v3`, stability 0.4, similarity 0.8, style 0.3, speaker_boost true, speed 1.1
- Master: libx264, CRF 20, 1920×1080, AAC 192k
- Delivery copy: libx264, CRF 26, 1920×1080, AAC 128k (~8-12MB) — this is what gets uploaded to Drive

**This is the canonical pipeline. Follow it exactly on every run.**

---

## ⚠️ Cost Guardrails — READ FIRST

Veo is billed per second of video generated. Getting this wrong is expensive.

**Before your first cron run, verify:**
- Model: `veo-3.1-fast-generate-preview` (NOT standard — 60% cheaper, same quality at real estate scale)
- `durationSeconds: 5` (NOT 8 — clips get trimmed to 5s anyway, billing 8s is pure waste)
- 1 run/day, 1 listing/run until you've verified costs are acceptable
- Check GCP billing after first 3 runs before scaling

**Cost math at correct settings:**
- 6 clips × 5s × $0.15/s = $4.50/listing
- 1 listing/day × 30 days = ~$135/month

**Cost math if you get this wrong:**
- 6 clips × 8s × $0.40/s × 3 listings × 2 runs/day = ~$115/day = $3,450/month

Get the config right before enabling the cron.

---

## Run Schedule

- **Cron:** `0 10 * * *` (your timezone)
- **Listings per run:** 1
- **Emails per run:** 1 confirmed delivery
- Do not scale to 3 listings/run without verifying cost and quality first

---

## Isolated Session Execution — TOKEN-CRITICAL

Each listing MUST be processed in its own isolated spawn. Never run listings sequentially in one session — context bloat inflates cost 2–3× by the third listing.

```
sessions_spawn(task="run Reeltor pipeline for [listing]", mode="run", cleanup="delete", model="haiku")
```

The orchestrator only handles:
- Discovery (find 4-6 candidate URLs, validate, pick first valid one)
- Spawning 1 isolated haiku subagent
- Logging result
- Posting ONE summary to your results channel when complete

---

## Listing Discovery

**Use `web_fetch` for discovery, browser only for listing detail pages.**

### Sources by Country

**US — Zillow:**
```
web_fetch("https://www.zillow.com/[city]-[state]/")
web_fetch("https://www.zillow.com/[city]-[state]/luxury-homes/")
```

**UAE — Bayut REST API:**
```
POST https://bayutapi.com/properties_search
Body: {"purpose": "for-sale", "locations_ids": [2]}
```

**UK — Rightmove / Zoopla:**
```
web_fetch("https://www.rightmove.co.uk/house-prices/[location].html")
```

**Canada — Realtor.ca | Australia — Domain / realestate.com.au**

**US Fallbacks:** Realtor.com, Redfin, web_search

### Validation Before Spawning

Zillow mixes active and stale listings. Validate before committing Veo quota:

1. Discover 4-6 candidate URLs
2. `web_fetch` each — must have active price, no "Off market/Sold/Pending", brokerage name visible, ≥3 photos
3. Pick first valid listing
4. Only THEN spawn the subagent

### DataDome Rules (hard-won)
- Zillow search pages via browser = always blocked
- Zillow listing detail pages via browser = clean IF navigated as first destination
- `web_fetch` on any Zillow page = bypasses DataDome
- Fix: `about:blank` → direct Zillow homedetails URL = clean every time

---

## Pipeline Stages — Exact Order

**EMAIL IS A HARD PREREQUISITE GATE. No email = no video. No exceptions.**

1. Discover listing via `web_fetch`
2. Navigate browser (blank reset first) → listing detail → extract agent name, brokerage, price, beds, sqft
3. **Find agent email BEFORE touching Veo or photos:**
   - Check `state/brokerage-email-patterns.json` for known patterns (cheapest — free)
   - Scan listing page DOM for email address (free)
   - Google `[agent name] [brokerage] email` (1 web_search)
   - Navigate brokerage agent directory (1 web_fetch)
   - If no email after full chain → skip, log to `state/skipped_listings.json`, pull next listing
4. Only after email confirmed → download 6 hero photos
5. Crop each photo to 16:9 (1920×1080) with PIL
6. Submit all 6 to Veo (cascade: 3.1-fast → 3.0 → 3.0-fast → 2.0 → halt)
7. Normalize each clip: 1920×1080, trim to 5s
8. Generate overlay PNG with PIL, composite via FFmpeg `overlay` filter
9. Generate ElevenLabs Laura voiceover
10. Concat 6 clips + voiceover → 30s master (CRF 20) → delivery copy (CRF 26)
11. Upload delivery copy to Google Drive, make public
12. Send outreach email via AgentMail
13. Log to Notion pipeline tracker
14. Post confirmation to your results channel

---

## Domain Deliverability (from real send data)

**✅ HIGH DELIVERABILITY:**
- `@compass.com` — best target, modern brokerage, no filtering
- `@sothebysrealty.com` — premium, accepts mail
- `@exprealty.com` — tech-forward, no filtering
- `@serhant.com` — modern boutique
- Personal Gmail/Outlook — always delivered
- Independent/boutique brokerage domains

**❌ CONFIRMED BOUNCE — skip these domains:**
- `elliman.com` (Douglas Elliman) — enterprise filtering
- `atproperties.com` (@properties) — enterprise filtering
- `cbrealty.com`, `cbnorcal.com` (Coldwell Banker variants)
- `coloradohomes.com`, `savills.com`

Bias listing selection toward Compass, Sotheby's, eXp, Serhant, and independents.

---

## Photo Selection — Diversity Required

**Goal:** 6 hero photos covering distinct spaces. Never 6 shots of the same thing.

**Priority order:** exterior → view → living_room → kitchen → bedroom → pool_or_spa (or dining)

**Zone-based download (token-optimized):**

| Zone | Position range | Target categories |
|---|---|---|
| A | 0 | `exterior` (always position 0) |
| B | 1–4 | `view` (check alt text) |
| C | 5–14 | `living_room`, `dining` |
| D | 14–22 | `kitchen`, `bedroom` |
| E | 22–35 | `bathroom`, `pool_or_spa` |

Run `image()` in batches of 4 per zone. Max 15 image() calls per listing.

**Pre-process to 16:9 before Veo:**
```python
img = Image.open(photo)
w, h = img.size
target_ratio = 16/9
if (w/h) < target_ratio:
    new_h = int(w / target_ratio)
    top = (h - new_h) // 2
    img = img.crop((0, top, w, top + new_h))
else:
    new_w = int(h * target_ratio)
    left = (w - new_w) // 2
    img = img.crop((left, 0, left + new_w, h))
img = img.resize((1920, 1080), Image.LANCZOS).save('photo_16x9.jpg', quality=90)
```

---

## Veo Generation

**Cascade (cheapest first):**
1. `veo-3.1-fast-generate-preview` — $0.15/s (start here)
2. `veo-3.0-generate-001` — if 429
3. `veo-3.0-fast-generate-001` — if 429
4. `veo-2.0-generate-001` — if 429
5. HALT if all exhausted — alert, wait for midnight PT quota reset

**Parameters:** `aspectRatio: "16:9"`, `durationSeconds: 5`, `sampleCount: 1`

**Prompt templates by category:**
- `exterior`: "Cinematic aerial drone shot pulling back from the [style] estate, golden hour lighting, ultra HD"
- `living_room`: "Cinematic slow dolly-in through the grand living room, warm interior lighting, ultra HD"
- `kitchen`: "Cinematic slow pan across the chef's kitchen, luxury finishes, soft natural light, ultra HD"
- `bedroom`: "Cinematic slow reveal of the master suite, elegant lighting, ultra HD"
- `pool_or_spa`: "Cinematic slow glide over the infinity pool, reflections, golden hour, ultra HD"
- `view`: "Cinematic aerial sweep of the mountain/water/landscape view, ultra HD"

**Drone shot rule:** If listing >$5M OR >10,000 sqft OR has aerial photos → use drone pull-back prompt for exterior.

---

## Text Overlay — Glassmorphic Pills

⚠️ `ffmpeg drawtext` requires libfreetype. If not compiled in, use PIL method below instead.
⚠️ NEVER pre-Veo. Veo corrupts text baked into source photos. Always composite POST-Veo.

```python
from PIL import Image, ImageDraw, ImageFont

def make_overlay(address, price_line, brokerage, agent_name, agent_email, out_path):
    W, H = 1920, 1080
    overlay = Image.new('RGBA', (W, H), (0,0,0,0))
    draw = ImageDraw.Draw(overlay)
    # Use a Times New Roman variant available on your system
    font_path = '/System/Library/Fonts/Times.ttc'  # macOS — adjust for Linux
    font_addr  = ImageFont.truetype(font_path, 32)
    font_price = ImageFont.truetype(font_path, 28)
    font_brok  = ImageFont.truetype(font_path, 22)
    font_agent = ImageFont.truetype(font_path, 24)
    font_email = ImageFont.truetype(font_path, 20)
    pad_x, pad_y, margin = 22, 12, 32

    def draw_pill(x, y, w, h, radius=None):
        r = radius or h//2
        draw.rounded_rectangle([x, y, x+w, y+h], radius=r, fill=(10,10,10,185))
        draw.rounded_rectangle([x, y, x+w, y+h], radius=r, outline=(212,175,55,120), width=1)

    # Pill 1: address top-left
    bb = draw.textbbox((0,0), address, font=font_addr)
    tw, th = bb[2]-bb[0], bb[3]-bb[1]
    pw, ph = tw + pad_x*2, th + pad_y*2
    draw_pill(margin, margin, pw, ph)
    draw.text((margin+pad_x, margin+pad_y), address, font=font_addr, fill=(255,255,255,255))

    # Pill 2: price + brokerage bottom-left
    pb = draw.textbbox((0,0), price_line, font=font_price)
    pw2, ph2 = pb[2]-pb[0], pb[3]-pb[1]
    bb2 = draw.textbbox((0,0), brokerage, font=font_brok)
    bw2, bh2 = bb2[2]-bb2[0], bb2[3]-bb2[1]
    bar_h = max(ph2, bh2) + pad_y*2 + 4
    bar_w = pw2 + bw2 + pad_x*4 + 32
    bar_y = H - margin - bar_h
    draw_pill(margin, bar_y, bar_w, bar_h)
    draw.text((margin+pad_x, bar_y+pad_y), price_line, font=font_price, fill=(255,255,255,255))
    dot_x = margin + pad_x + pw2 + 16
    draw.text((dot_x, bar_y+pad_y), '·', font=font_price, fill=(212,175,55,200))
    draw.text((dot_x+18, bar_y+pad_y+3), brokerage, font=font_brok, fill=(200,200,200,220))

    # Pill 3: agent name + email bottom-right
    nb = draw.textbbox((0,0), agent_name, font=font_agent)
    nw, nh = nb[2]-nb[0], nb[3]-nb[1]
    eb = draw.textbbox((0,0), agent_email, font=font_email)
    ew, eh = eb[2]-eb[0], eb[3]-eb[1]
    agent_pill_w = max(nw, ew) + pad_x*2
    agent_pill_h = nh + eh + pad_y*2 + 6
    agent_pill_x = W - margin - agent_pill_w
    agent_pill_y = H - margin - agent_pill_h
    draw_pill(agent_pill_x, agent_pill_y, agent_pill_w, agent_pill_h, radius=18)
    draw.text((agent_pill_x+pad_x, agent_pill_y+pad_y), agent_name, font=font_agent, fill=(255,255,255,255))
    draw.text((agent_pill_x+pad_x, agent_pill_y+pad_y+nh+6), agent_email, font=font_email, fill=(212,175,55,210))

    overlay.save(out_path, 'PNG')
```

Composite onto each clip:
```
ffmpeg -i clip_normalized.mp4 -i overlay.png -filter_complex "[0:v][1:v]overlay=0:0" -c:v libx264 -preset fast -crf 20 clip_overlaid.mp4
```

---

## Black Bar Prevention

Always use this FFmpeg filter — never scale naively:
```
scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,setsar=1
```

Verify output: `ffprobe` must confirm `width=1920, height=1080`. Re-encode if not.

---

## ElevenLabs Voiceover

- **Voice: Laura** — ID `FGY2WhTYpPnrIDTdsKH5`
- Model: `eleven_v3`
- Settings: `stability: 0.4`, `similarity_boost: 0.8`, `style: 0.3`, `use_speaker_boost: true`, `speed: 1.1`
- Generate voiceover FIRST, check duration, write video concat to match audio length
- **The video ends when the voiceover ends.** Never cut audio mid-sentence.
- Script narration must match the visual on screen at that moment

---

## Video Concat & Encode

```bash
# Concat 6 clips
ffmpeg -f concat -safe 0 -i clips.txt -c copy concat_raw.mp4

# Mix with voiceover
ffmpeg -i concat_raw.mp4 -i voiceover.mp3 -c:v copy -c:a aac -b:a 192k -shortest master.mp4

# Delivery copy (~8-12MB)
ffmpeg -i master.mp4 -c:v libx264 -preset fast -crf 26 -c:a aac -b:a 128k delivery.mp4
```

**Upload delivery copy to Drive** (not master). Smaller = faster transcoding, plays inline everywhere.

---

## Google Drive Upload

```python
import json
from pathlib import Path
from googleapiclient.discovery import build
from googleapiclient.http import MediaFileUpload
from google.oauth2.credentials import Credentials

# Load your OAuth token file
creds_data = json.loads(Path("YOUR_GOOGLE_DRIVE_TOKEN.json").read_text())
creds = Credentials(
    token=creds_data.get("access_token"),
    refresh_token=creds_data.get("refresh_token"),
    token_uri="https://oauth2.googleapis.com/token",
    client_id=creds_data.get("client_id"),
    client_secret=creds_data.get("client_secret"),
)
service = build("drive", "v3", credentials=creds)

file_metadata = {"name": "Reeltor_ADDRESS.mp4"}
media = MediaFileUpload(str(video_path), mimetype="video/mp4", resumable=True)
f = service.files().create(body=file_metadata, media_body=media, fields="id").execute()
file_id = f["id"]

# Make public
service.permissions().create(fileId=file_id, body={"type": "anyone", "role": "reader"}).execute()
drive_link = f"https://drive.google.com/file/d/{file_id}/view?usp=sharing"
```

**If Drive upload fails for ANY reason:** STOP the run. Do NOT send emails without a working Drive link. Do NOT use alternative hosting. Fix auth, then resume.

---

## Outreach Email Template

⚠️ Copy this template exactly. Every line is mandatory. Do NOT shorten or paraphrase.

**Subject:** `[FIRST NAME], I made an AI video of your [ADDRESS] listing`

**Body:**
```
Hi [FIRST NAME],

My name is [YOUR NAME] from [YOUR COMPANY]. We create high-quality AI-powered cinematic videos for real estate agents.

I made one for your listing at [ADDRESS] — watch it for free here:

[GOOGLE DRIVE LINK]

Post it on Instagram, send it to buyers, use it however you want. No strings, no invoice, it's yours.

If you want more of these for your other listings, just send us the address, we build a cinematic walkthrough with your branding and deliver it within 24 hours. We can also do vertical cuts for Reels and TikTok.

If you'd like to talk to us, you can book a quick call here: [YOUR CALENDLY LINK]

Or if you hate meetings — totally fine — just reply to this email and we'll get back to you.

And if you never want to hear from us again, one reply and we'll delete everything we made and remove you from our list permanently.

— [YOUR NAME]
[YOUR WEBSITE]
```

**Rules:**
- Use agent's first name only
- Drive link on its own line after "watch it for free here:"
- No pricing in first email. Ever.
- Opt-out line is mandatory

---

## Opt-Out Handling — Mandatory

If any reply contains opt-out intent ("stop", "remove me", "unsubscribe", etc.):

1. Add to `state/blocked_agents.json` (email + domain + reason + timestamp)
2. Delete all listing files and Drive folder
3. Reply: "Understood — you've been removed. We've deleted everything and won't reach out again."
4. Check blocklist at the START of every run before sending anything

---

## Video Quality Gates

- ❌ No Ken Burns — only Veo-generated motion clips
- ❌ No video without ElevenLabs voiceover
- ❌ No black bars
- ❌ No missing text overlay
- ❌ No voiceover cutoff mid-sentence
- ❌ No visual/narration mismatch (script must match what's on screen)

**Check each clip before concat:**
- Motion check: `ffprobe` nb_frames — must be ≥60 for 5s at 24fps
- Duration check: must be 5.0±0.1s

---

## State Files

- `state/seen_listings.json` — all listings ever discovered (dedup)
- `state/sent_listings.json` — all confirmed sends (dedup)
- `state/blocked_agents.json` — permanent opt-out list
- `state/skipped_listings.json` — listings skipped with reason
- `state/brokerage-email-patterns.json` — known email patterns by brokerage
- `state/scrape-failures.json` — scraping failures log

**Before sending ANY email:** check `state/sent_listings.json` for the agent email. Prevents double-sends.

---

## Required Per-Run Artifacts

```
runs/<run_id>/
├── run.json
├── listings.json
└── listings/<listing_id>/
    ├── listing.json
    ├── video_16x9_master.mp4
    ├── video_16x9_delivery.mp4
    ├── gdrive-link.txt
    ├── email-draft.txt
    └── send-result.json
```

---

## Configuration Placeholders

Replace these before running:

| Placeholder | Description |
|---|---|
| `YOUR_GOOGLE_DRIVE_TOKEN.json` | OAuth token file for Google Drive |
| `YOUR_GCP_PROJECT_ID` | GCP project with Vertex AI / Veo access enabled |
| `YOUR_AGENTMAIL_API_KEY` | AgentMail API key |
| `YOUR_AGENTMAIL_INBOX` | Your AgentMail inbox address |
| `YOUR_ELEVENLABS_API_KEY` | ElevenLabs API key |
| `YOUR_NOTION_API_KEY` | Notion integration key |
| `YOUR_NOTION_DATABASE_ID` | Notion database for pipeline tracking |
| `YOUR_NAME` | Sender name in outreach emails |
| `YOUR_COMPANY` | Company name in outreach emails |
| `YOUR_WEBSITE` | Company website in email signature |
| `YOUR_CALENDLY_LINK` | Booking link for agent calls |
