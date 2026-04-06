---
name: reeltor
description: Build and operate an automated real estate listing video outreach pipeline. Finds active listings from Zillow (US), Bayut (UAE), Rightmove (UK), Realtor.ca (Canada), and Domain (Australia), generates cinematic AI videos using Google Veo 2, uploads to Google Drive, and sends cold outreach emails to listing agents via AgentMail. Runs once daily via cron. Use when building or running an automated real estate video outreach operation.
---

# Reeltor — AI Real Estate Listing Video Outreach

Automated pipeline: find a listing → generate a cinematic Veo video → upload to Drive → email the agent.

**Stack:** Google Veo 2 (video gen) · ElevenLabs (voiceover) · AgentMail (email delivery) · Google Drive (hosting) · Notion (pipeline tracking)

**Cost per video: ~$5.00** (Veo $4.50 + ElevenLabs $0.30 + tokens $0.20)

---

## 🚀 First Run — Setup Check

**Before doing anything else, ask the user for these values. Do not proceed until all are confirmed.**

Say exactly this when the skill loads for the first time (no config files present):

> "To run the Reeltor pipeline I need a few things set up. Let me walk you through it:
>
> **Required:**
> 1. **GCP Project ID** — with Vertex AI API enabled and Veo access. Get it at console.cloud.google.com
> ⚠️ **Veo requires separate access approval** — enabling the Vertex AI API alone is not enough. Request access at: cloud.google.com/vertex-ai/generative-ai/docs/video/overview — approval typically takes 1–3 business days.
> 2. **Google Drive OAuth token** — a JSON file with access_token, refresh_token, client_id, client_secret. Run the OAuth flow at console.cloud.google.com → APIs & Services → Credentials
> 3. **AgentMail API key + inbox address** — sign up at agentmail.to, create an inbox, grab the API key
> 4. **ElevenLabs API key** — sign up at elevenlabs.io, get key from Profile → API Keys
> 5. **Your outreach identity** — the name, company name, website URL, and Calendly booking link that will appear in emails to agents
>
> **Optional but recommended:**
> 6. **Notion API key + database ID** — for pipeline tracking. Create an integration at notion.so/my-integrations
>
> Once you have these, tell me and I'll write the config file and set up the cron."

Store config in `config.json` in the working directory:
```json
{
  "gcp_project_id": "YOUR_GCP_PROJECT_ID",
  "google_drive_token_path": "path/to/YOUR_GOOGLE_DRIVE_TOKEN.json",
  "agentmail_api_key": "YOUR_AGENTMAIL_API_KEY",
  "agentmail_inbox": "YOUR_AGENTMAIL_INBOX",
  "elevenlabs_api_key": "YOUR_ELEVENLABS_API_KEY",
  "notion_api_key": "YOUR_NOTION_API_KEY",
  "notion_database_id": "YOUR_NOTION_DATABASE_ID",
  "sender_name": "YOUR_NAME",
  "sender_company": "YOUR_COMPANY",
  "sender_website": "YOUR_WEBSITE",
  "calendly_link": "YOUR_CALENDLY_LINK"
}
```

**After config is written:** do a quick sanity check before the first cron fires:
1. Test Drive upload with a dummy 1MB file — verify it uploads and the public link plays
2. Test AgentMail send to your own email — verify it arrives
3. Test ElevenLabs with a 5-word TTS call — verify audio returns
4. Only after all 3 pass: enable the cron

---

## ⚠️ Cost Guardrails — READ BEFORE ENABLING CRON

Veo is billed per second of video generated. One wrong config parameter = thousands of dollars.

**Mandatory settings — verify these before every first run:**

| Parameter | Correct | Wrong | Why |
|---|---|---|---|
| Veo model | `veo-2.0-generate-001` | `veo-3.1-fast-generate-preview` | Veo 2 costs 50% less, same quality for real estate b-roll |
| durationSeconds | `5` | `8` | Clips trim to 5s anyway — 8s is 37% pure waste |
| Runs per day | `1` | `2` | 2× cost, 2× quota burn |
| Listings per run | `1` | `3` | 3× cost immediately |

**Cost math at correct settings:** 6 clips × 5s × $0.15/s = $4.50/video = ~$135/month

**Cost math if you get it wrong:** 6 × 8s × $0.40/s × 3 listings × 2 runs/day × 30 days = **$6,912/month**

**GCP billing check:** After your first 3 runs, open GCP Console → Billing → check the Vertex AI line item. If it's more than $15 for 3 listings, something is wrong. Stop the cron and review model/duration settings before continuing.

---

## ✅ Gold Standard Output — Reference

**Example of an excellent run (luxury estate, $5M+, 5bd/6ba, 15,000 sqft):**
- Veo model: `veo-2.0-generate-001` ← always use this
- Photo order: exterior → dining → living_room → kitchen → bedroom → bathroom
- Overlay: glassmorphic pills (see Text Overlay section)
- Voice: Laura (`FGY2WhTYpPnrIDTdsKH5`), `eleven_v3`, 1.1x speed
- 6 × 5s clips = 30s total
- Final: CRF 20 master + CRF 26 delivery copy for Drive

**What made it excellent:**
- Glassmorphic pills — address top-left, price+brokerage bottom-left, agent email bottom-right
- Gold email address visible in pill — recipient knows exactly who the email is from
- Times New Roman — luxury without being stiff
- 5s per clip — spaces breathe, not rushed
- Laura at 1.1x — confident, not breathless

---

## Run Schedule

- **Cron:** `0 10 * * *` (your timezone)
- **Listings per run:** 1
- **Emails per run:** 1 confirmed delivery
- **Cron timeout:** 60 minutes (`timeoutSeconds: 3600`) — Veo alone takes up to 30 min (6 clips × 2-5 min each waiting on Google's generation queue). Never set this below 3600 or the pipeline will time out mid-generation and produce nothing.
- Scale to 3 listings/run ONLY after: (1) verifying costs on your first week, (2) GCP billing looks correct

## Failure Alerting — REQUIRED

If the 10 AM cron fires but no confirmed email appears in `state/sent_listings.json` by 11 AM, something failed silently. Add a watchdog cron to catch this:

```
Schedule: 0 11 * * * (your timezone)
```

Watchdog payload:
```
Check today's date. Read state/sent_listings.json — if no entry exists with today's date, the pipeline didn't produce a send.
Also check the last Reeltor cron run: if lastRunStatus is "error" OR lastDurationMs < 300000 (ran less than 5 min — stalled early), it definitely failed.
If either condition is true: post to your results channel:
"⚠️ Reeltor pipeline failed today — no confirmed send. Check cron logs and re-run manually."
If everything looks fine, post nothing.
```

This ensures you always know when a day is missed.

---

## Isolated Session Execution — MANDATORY

Each listing MUST run in its own isolated subagent. Never process multiple listings in one session — context from listing 1 bloats cost 2-3× for listing 2.

```
sessions_spawn(task="run Reeltor pipeline for [address]", mode="run", cleanup="delete", model="haiku")
```

Orchestrator handles: discovery → validate → spawn 1 subagent → log result → post summary.
Subagent handles: everything else (photos, Veo, overlay, voiceover, Drive, email, Notion).

---

## Listing Discovery

**Rule:** `web_fetch` for discovery. Browser only for listing detail pages. Never browser on Zillow search pages.

### Sources by Country

**US — Zillow (primary):**
```
web_fetch("https://www.zillow.com/[city]-[state]/")
web_fetch("https://www.zillow.com/[city]-[state]/luxury-homes/")
```
Parse for `zillow.com/homedetails/` URLs.

**UAE — Bayut REST API:**
```
POST https://bayutapi.com/properties_search
{"purpose": "for-sale", "locations_ids": [2]}
```

**UK:** `web_fetch("https://www.rightmove.co.uk/house-prices/[location].html")`

**US Fallbacks:** Realtor.com, Redfin, `web_search("[city] luxury real estate listing for sale")`

### Validate Before Spawning

Zillow mixes active and off-market listings. Validate cheaply before spending Veo quota:

1. Find 4-6 candidate URLs
2. `web_fetch` each — must have: active price, no "Off market/Sold/Pending", brokerage name, ≥3 photos
3. Pick first valid listing → spawn subagent
4. If <1 valid listing found from first source → try a different city or source before giving up

### DataDome (Zillow anti-bot) — hard-won rules
- Browser on Zillow **search** pages = always blocked
- Browser on Zillow **listing detail** pages = clean IF it's the first navigation in the session
- `web_fetch` on any Zillow page = bypasses DataDome entirely
- **Correct approach:** `about:blank` → direct `zillow.com/homedetails/[address]/[zpid]_zpid/`
- If DataDome fires: wait 30s, retry once. If still blocked, switch to `web_fetch` or a different source.

---

## Pipeline Stages — Exact Order

**EMAIL IS A HARD PREREQUISITE GATE. No email found = no video generated. This is non-negotiable — Veo costs money. Never spend it on a listing you can't deliver to.**

### Stage 1: Find the listing
`web_fetch` → extract address, price, beds/baths, sqft, brokerage name.

### Stage 2: Find the agent's email (cheapest method first)
1. **Check `state/brokerage-email-patterns.json`** — known patterns (free). Examples: Sotheby's → `firstname.lastname@sothebysrealty.com`
2. **Scan listing page DOM** — many regional brokers post email directly in the listing
3. **`web_search("[agent name] [brokerage] email")`** — ContactOut/RocketReach snippets often show full emails
4. **`web_fetch` brokerage agent directory** — find their profile page
5. **If no email after all 4 steps** → log to `state/skipped_listings.json` with reason `email_not_found`, pick next listing

**Check domain against `state/blocked_agents.json` BEFORE email lookup.** If the domain is blocklisted (known bounce), skip immediately — don't waste any lookup calls.

### Stage 3: Download 6 hero photos
Only after email is confirmed. See Photo Selection section.

### Stage 4: Generate Veo clips
See Veo Generation section. 6 clips, `veo-2.0-generate-001`, 5s each.

### Stage 5: Normalize clips
```bash
ffmpeg -i clip.mp4 -vf "scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,setsar=1" -t 5 clip_normalized.mp4
```
**Verify each clip before proceeding:**
- Duration: `ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1 clip_normalized.mp4` → must be 5.0±0.1s
- Motion: `ffprobe -v error -select_streams v:0 -show_entries stream=nb_frames -of default=noprint_wrappers=1 clip.mp4` → must be ≥60 frames (24fps × 5s). If <60, Veo returned a near-static output — regenerate.
- Resolution: `ffprobe` must show `1920x1080`. Re-encode if not.

**Never concat a clip that fails any check.**

### Stage 6: Generate ElevenLabs voiceover
**Generate voiceover BEFORE writing the concat command.** Check the audio duration. Write the video to match.
- Write a script where each line describes the clip on screen at that moment (exterior → view → living_room, etc.)
- Line 1 narrates clip 1. Line 2 narrates clip 2. Never describe a room you're not showing.
- The video ends when the voiceover ends. The voiceover ends at a complete sentence. Never hard-cut audio.

### Stage 7: Build overlay PNG
See Text Overlay section. One PNG per listing, reused for all 6 clips. Generated with PIL — never pre-Veo.

### Stage 8: Composite and concat
```bash
# Composite overlay on each clip
ffmpeg -i clip_normalized.mp4 -i overlay.png -filter_complex "[0:v][1:v]overlay=0:0" -c:v libx264 -preset fast -crf 20 clip_overlaid.mp4

# Concat all 6
ffmpeg -f concat -safe 0 -i clips.txt -c copy concat_raw.mp4

# Mix voiceover
ffmpeg -i concat_raw.mp4 -i voiceover.mp3 -c:v copy -c:a aac -b:a 192k -shortest master.mp4

# Delivery copy for Drive (~8-12MB)
ffmpeg -i master.mp4 -c:v libx264 -preset fast -crf 26 -c:a aac -b:a 128k delivery.mp4
```

### Stage 9: Upload to Google Drive
See Drive Upload section. Upload delivery copy (not master). Make public. Get shareable link.

**Drive failure protocol — NON-NEGOTIABLE:**
If Drive upload fails for ANY reason: STOP. Do not send any emails. Tag the user with the error. Do not use alternative hosting (Pinata, S3, Netlify, anything). Fix auth and resume.

### Stage 10: Send email via AgentMail
See Email Template section. Verify all mandatory lines are present before sending.

### Stage 11: Log to Notion + post confirmation
Log to pipeline tracker. Post one-line summary to your results channel.

---

## Landing Page — Build Your Business Site

Every operator running this pipeline needs a professional landing page. Agents will Google your company name after receiving the email — if nothing comes up, the deal dies.

**Tell your OpenClaw:** `"Build me a professional landing page for my AI real estate video business"`

Your OpenClaw will generate a complete multi-page site. Give it these inputs:

- Your company name (e.g. "Reeltor Listings")
- Your sender name and email
- Your Calendly booking link
- A sample Drive link (one of your best videos)
- Your pricing ($199 Basic / $399 Pro)

**What the site must include:**

### Pages
- **/** — Hero, value prop, sample video embed, pricing cards, FAQ, contact
- **/samples** — Gallery of your best videos (embed Drive links)
- **/pricing** — Clear Basic/Pro breakdown, CTA to email or book a call
- **/faq** — Common agent questions (What is this? Is it free? How do I order more? Can I opt out?)

### Required elements on the homepage
- Headline: something like "Cinematic AI listing videos. Delivered in 24 hours."
- Sample video playing (Drive embed or `<video>` tag)
- Price anchoring: "$199 per listing" visible above the fold
- Trust signals: real listing addresses you've done (with permission), number of videos sent
- CTA: email button (`mailto:`) — not a form, not Stripe. Email only on first contact.
- Opt-out FAQ entry: agents who got the cold email will look for this

### Tech stack
- Pure HTML/CSS/JS — no frameworks, no build step, instant deploy
- Deploy to Netlify (free tier, instant): `npx netlify-cli deploy --prod --dir .`
- Mobile-first — agents will view on phones

### SEO (mandatory)
- Unique `<title>` and `<meta description>` per page
- JSON-LD structured data on homepage
- `sitemap.xml` + `robots.txt`
- Target keywords: "AI real estate listing video", "real estate video production", "listing video service"

### Design direction
- Dark luxury aesthetic — deep navy or near-black background, gold accents
- Times New Roman or Cormorant Garamond for headings (matches the video overlay)
- Clean, spacious layout — this is a premium service, not a SaaS landing page
- The sample video is the hero — let it do the selling

**After the site is built:** set up a custom domain and point it at your Netlify deployment. A real domain (e.g. `yourbrandvideos.com`) makes the cold email land significantly better — agents trust a real web presence.

---

## Portrait Crop (9:16) — Pro Tier / On-Request

The automated cron produces 16:9 (landscape) only. When a paying client orders the Pro tier, deliver the portrait version manually:

```bash
# Crop 16:9 master to 9:16 (center crop — keeps subject in frame)
ffmpeg -i video_master.mp4 \
  -vf "crop=ih*9/16:ih:(iw-ih*9/16)/2:0,scale=1080:1920" \
  -c:v libx264 -preset fast -crf 22 -c:a aac -b:a 128k \
  video_9x16.mp4
```

**Delivery:** upload the 9:16 file to Drive alongside the 16:9, share both links with the client.

**Pricing model (after agent responds positively):**
- **Basic — $199:** 16:9 landscape video with voiceover, branding, commercial rights, 24h turnaround
- **Pro — $399:** 16:9 + 9:16 portrait cut for Reels/TikTok, same features

Never mention pricing in the first outreach email. Only after they express interest — reply in the same thread with both options and a Stripe payment link.

---

## Domain Deliverability (from confirmed production data)

**✅ HIGH DELIVERABILITY — target these:**
- `@compass.com` — best target, modern brokerage, no filtering
- `@sothebysrealty.com` — premium, accepts mail
- `@exprealty.com` — tech-forward, no filtering
- `@serhant.com` — modern boutique
- Personal Gmail/Outlook — always delivered
- Independent/boutique domains (single-agent sites)

**❌ CONFIRMED BOUNCE — skip these domains entirely:**
- `elliman.com` (Douglas Elliman)
- `atproperties.com` (@properties)
- `cbrealty.com`, `cbnorcal.com` (Coldwell Banker variants)
- `coloradohomes.com`, `helmweaverhelm.com`, `savills.com`

**During discovery:** bias toward Compass, Sotheby's, eXp, Serhant, and independent agents. If you can see the brokerage name in the search results, check the domain against your blocklist before even loading the listing.

---

## Photo Selection — Diversity Required

**Goal:** 6 hero photos, 6 distinct spaces. Never 2 shots of the same room.

**Priority order:** exterior → view → living_room → kitchen → bedroom → pool_or_spa (substitute dining if no pool)

**Zone-based download — do NOT download all 40 photos:**

| Zone | Photo positions | Target |
|---|---|---|
| A | 0 | `exterior` — always position 0, no image() needed |
| B | 1–4 | `view` — check alt text first |
| C | 5–14 | `living_room`, `dining` |
| D | 14–22 | `kitchen`, `bedroom` |
| E | 22–35 | `bathroom`, `pool_or_spa` |

Download 4 photos per zone, run `image()` on all 4 in one batch call. Max 15 image() calls per listing.

**Zillow photo URL format:**
```
https://photos.zillowstatic.com/fp/{hash}-uncropped_scaled_within_1920_1080.jpg
```
Always include `Referer: https://www.zillow.com/` header — without it you get 403.

**⚠️ THUMBNAIL REJECTION RULE — MANDATORY:**
- Never use thumbnail-size images. If a URL contains `cc_ft_192`, `cc_ft_384`, or any size indicator ≤384px — skip that photo entirely and find a full-res replacement.
- The correct URL always contains `uncropped_scaled_within_1920_1080` or similar large-size suffix.
- If you cannot get at least 4 full-resolution photos (≥1280px wide) for a listing → ABORT this listing and pick a different one. Do not generate a video with thumbnail-quality source images — the output will look like different houses stitched together.
- Verify each downloaded photo: `ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=p=0 photo.jpg` — width must be ≥1280. Reject anything smaller.

**Extract hashes from DOM:**
```js
[...new Set(Array.from(document.querySelectorAll('img[src*="zillowstatic"][src*="fp/"]'))
  .map(i=>{const m=i.src.match(/fp\/([a-f0-9]{32})-/);return m?m[1]:null})
  .filter(Boolean))]
```

**Pre-process to 16:9 before Veo — MANDATORY:**
```python
from PIL import Image

def crop_to_16x9(photo_path, out_path):
    img = Image.open(photo_path)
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
    img = img.resize((1920, 1080), Image.LANCZOS).save(out_path, quality=90)
```
Skipping this causes Veo to pillarbox (black bars on sides). Always crop first.

---

## Veo Generation

**Always use `veo-2.0-generate-001`.** This is the correct model — same quality as Veo 3 at real estate b-roll scale, 50% cheaper. Do NOT use Veo 3 models.

**Cascade (only fall through on 429 quota errors):**
1. `veo-2.0-generate-001` — $0.20/s ← **ONLY MODEL TO USE**
   - If 429 quota error → HALT and alert owner. Do NOT cascade to Veo 3 (costs more).
   - ⚠️ NO AUDIO: Never pass `generate_audio: true`. Veo audio is billed separately and expensive. We use ElevenLabs for all voiceover — Veo audio is wasted spend.
5. **HALT** if all exhausted — alert user, wait for midnight PT quota reset. Do NOT fall back to Ken Burns or static photos.

**Parameters:**
```json
{
  "model": "veo-2.0-generate-001",
  "aspectRatio": "16:9",
  "durationSeconds": 5,
  "sampleCount": 1
}
```

**Prompt templates by category:**
- `exterior`: `"Cinematic aerial drone shot pulling back from the [style] estate, revealing the full grounds, golden hour lighting, ultra HD"`
- `living_room`: `"Cinematic slow dolly-in through the grand living room, warm interior lighting, ultra HD"`
- `kitchen`: `"Cinematic slow pan across the chef's kitchen, luxury finishes, soft natural light, ultra HD"`
- `bedroom`: `"Cinematic slow reveal of the master suite, elegant lighting, ultra HD"`
- `bathroom`: `"Cinematic close-up pan of the spa bathroom, natural stone, steam, ultra HD"`
- `pool_or_spa`: `"Cinematic slow glide over the infinity pool, water reflections, golden hour, ultra HD"`
- `view`: `"Cinematic aerial sweep of the panoramic mountain/water/landscape view, ultra HD"`
- `dining`: `"Cinematic slow pan of the formal dining room, warm candlelight, ultra HD"`

**Drone shot rule:** Listing >$5M OR >10,000 sqft OR has aerial photos → use drone pull-back prompt for exterior. This is a differentiator — lean into it.

**Prompt rule:** Describe physical actions happening in the real world. Never describe editing/screen effects.
- ✅ `"heavy oak door slowly swings open revealing the grand foyer"` — physical, real
- ✅ `"steam rising from rain shower as camera pushes through glass"` — physical, real
- ❌ `"fade to black"`, `"iris wipe"`, `"screen closes"` — these produce digital artifacts

---

## Text Overlay — Glassmorphic Pills

**Two hard rules:**
1. ⚠️ **NEVER pre-Veo.** Baking text onto source photos causes Veo to corrupt/distort the text. Always composite POST-Veo.
2. ⚠️ **Check if ffmpeg has libfreetype** before using drawtext. If not compiled in, it silently fails. Use the PIL method below — it's more reliable.

**Check libfreetype:** `ffmpeg -filters 2>/dev/null | grep drawtext` — if no output, use PIL.

**Linux font path:** `/usr/share/fonts/truetype/msttcorefonts/Times_New_Roman.ttf` (install with `sudo apt install ttf-mscorefonts-installer`)
**macOS font path:** `/System/Library/Fonts/Times.ttc`

```python
from PIL import Image, ImageDraw, ImageFont
import os

def make_overlay(address, price_line, brokerage, agent_name, agent_email, out_path, font_path=None):
    # Auto-detect font path
    if font_path is None:
        candidates = [
            '/System/Library/Fonts/Times.ttc',  # macOS
            '/usr/share/fonts/truetype/msttcorefonts/Times_New_Roman.ttf',  # Linux
            '/usr/share/fonts/truetype/liberation/LiberationSerif-Regular.ttf',  # Linux fallback
        ]
        font_path = next((p for p in candidates if os.path.exists(p)), None)
        if not font_path:
            raise RuntimeError("No serif font found. Install ttf-mscorefonts-installer or pass font_path explicitly.")

    W, H = 1920, 1080
    overlay = Image.new('RGBA', (W, H), (0,0,0,0))
    draw = ImageDraw.Draw(overlay)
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

    # Pill 1: address — top-left
    bb = draw.textbbox((0,0), address, font=font_addr)
    tw, th = bb[2]-bb[0], bb[3]-bb[1]
    pw, ph = tw + pad_x*2, th + pad_y*2
    draw_pill(margin, margin, pw, ph)
    draw.text((margin+pad_x, margin+pad_y), address, font=font_addr, fill=(255,255,255,255))

    # Pill 2: price + brokerage — bottom-left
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

    # Pill 3: agent name + email — bottom-right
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
```bash
ffmpeg -i clip_normalized.mp4 -i overlay.png \
  -filter_complex "[0:v][1:v]overlay=0:0" \
  -c:v libx264 -preset fast -crf 20 clip_overlaid.mp4
```

Generate one PNG per listing. Reuse for all 6 clips.

---

## Black Bar Prevention — Zero Tolerance

Black bars (pillarbox or letterbox) are never acceptable. Always use:
```
scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,setsar=1
```

Verify before posting: `ffprobe` must show `width=1920, height=1080`. Re-encode if not.

---

## ElevenLabs Voiceover

> ℹ️ **Subscriber note:** The voice is fixed to Laura (`FGY2WhTYpPnrIDTdsKH5`). All subscribers share this voice. To change it, swap the voice ID in `config.json` with any ElevenLabs voice ID from your own account. Browse voices at elevenlabs.io/voices.

**Voice:** Laura — ID `FGY2WhTYpPnrIDTdsKH5`
**Model:** `eleven_v3` (always use latest — check `/v1/models` if unsure)
**Settings:** `stability: 0.4`, `similarity_boost: 0.8`, `style: 0.3`, `use_speaker_boost: true`, `speed: 1.1`

```bash
curl -s -X POST "https://api.elevenlabs.io/v1/text-to-speech/FGY2WhTYpPnrIDTdsKH5" \
  -H "xi-api-key: YOUR_ELEVENLABS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "YOUR_SCRIPT",
    "model_id": "eleven_v3",
    "voice_settings": {"stability": 0.4, "similarity_boost": 0.8, "style": 0.3, "use_speaker_boost": true, "speed": 1.1}
  }' --output voiceover.mp3
```

**Critical rules:**
- Generate voiceover FIRST. Check its duration with `ffprobe`. Match video length to audio — not the other way around.
- Script line 1 describes what's on screen in clip 1. Line 2 describes clip 2. Never say "kitchen" while showing the bedroom.
- The video ends when the voiceover ends at a complete sentence. Never hard-cut mid-word.
- If voiceover is too long — trim the script, not the audio.

---

## Google Drive Upload

```python
import json
from pathlib import Path
from googleapiclient.discovery import build
from googleapiclient.http import MediaFileUpload
from google.oauth2.credentials import Credentials
from google.auth.transport.requests import Request

def upload_to_drive(video_path, token_path, filename):
    creds_data = json.loads(Path(token_path).read_text())
    creds = Credentials(
        token=creds_data.get("access_token"),
        refresh_token=creds_data.get("refresh_token"),
        token_uri="https://oauth2.googleapis.com/token",
        client_id=creds_data.get("client_id"),
        client_secret=creds_data.get("client_secret"),
    )
    # Auto-refresh if expired
    if creds.expired and creds.refresh_token:
        creds.refresh(Request())
        # Save refreshed token
        creds_data["access_token"] = creds.token
        Path(token_path).write_text(json.dumps(creds_data))

    service = build("drive", "v3", credentials=creds)
    file_metadata = {"name": filename}
    media = MediaFileUpload(str(video_path), mimetype="video/mp4", resumable=True)
    f = service.files().create(body=file_metadata, media_body=media, fields="id").execute()
    file_id = f["id"]
    service.permissions().create(fileId=file_id, body={"type": "anyone", "role": "reader"}).execute()
    return f"https://drive.google.com/file/d/{file_id}/view?usp=sharing"
```

Upload delivery copy (CRF 26, ~8-12MB) — not the master. Smaller = faster transcoding, plays inline everywhere.

**If upload fails → STOP ENTIRE RUN. No fallback hosting. Fix auth, then resume.**

---

## Outreach Email Template

⚠️ **Copy this exactly. Every line is mandatory. Do not shorten, paraphrase, or remove any line.**

Check before sending — your email MUST contain all of these:
- `"watch it for free here:"`
- `"No strings, no invoice, it's yours."`
- `"just reply to this email and we'll get back to you"`
- `"one reply and we'll delete everything we made and remove you from our list permanently"`

**Subject:** `[FIRST NAME], I made an AI video of your [ADDRESS] listing`

**Body:**
```
Hi [FIRST NAME],

My name is [YOUR_NAME] from [YOUR_COMPANY]. We create high-quality AI-powered cinematic videos for real estate agents.

I made one for your listing at [ADDRESS] — watch it for free here:

[GOOGLE_DRIVE_LINK]

Post it on Instagram, send it to buyers, use it however you want. No strings, no invoice, it's yours.

If you want more of these for your other listings, just send us the address, we build a cinematic walkthrough with your branding and deliver it within 24 hours. We can also do vertical cuts for Reels and TikTok.

If you'd like to talk to us, you can book a quick call here: [YOUR_CALENDLY_LINK]

Or if you hate meetings — totally fine — just reply to this email and we'll get back to you.

And if you never want to hear from us again, one reply and we'll delete everything we made and remove you from our list permanently.

— [YOUR_NAME]
[YOUR_WEBSITE]
```

**Rules:**
- First name only — never full name
- Drive link on its own line
- No pricing mention in first email. Ever. Not even a hint.
- Opt-out line is mandatory — it builds trust

**AgentMail send:**
```bash
curl -s -X POST "https://api.agentmail.to/v0/inboxes/YOUR_AGENTMAIL_INBOX/messages/send" \
  -H "Authorization: Bearer YOUR_AGENTMAIL_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"to\": [\"AGENT_EMAIL\"], \"subject\": \"SUBJECT\", \"text\": \"BODY\"}"
```

Only count as a successful send if AgentMail returns a `message_id`. No message_id = not sent.

---

## Opt-Out Handling — Mandatory, No Exceptions

If any reply contains: "stop", "remove me", "don't contact me", "not interested", "unsubscribe":

1. Add to `state/blocked_agents.json`: `{email, domain, name, reason: "opt_out", timestamp}`
2. Delete all files for that listing (photos, clips, overlay, voiceover, master, delivery)
3. Delete Drive folder for that listing
4. Reply from your AgentMail inbox: `"Understood — you've been removed. We've deleted everything and won't reach out again."`
5. At the start of every run: check `state/blocked_agents.json`. Skip any listing where the agent email OR domain matches.

A blocked agent stays blocked forever.

---

## Video Quality Gates — Never Ship Broken Output

Before posting or sending anything, verify:

- ❌ **No Ken Burns / static photos** — every clip must have real Veo-generated motion
- ❌ **No voiceover cutoff** — audio must end at a complete sentence, not mid-word
- ❌ **No visual/narration mismatch** — script line must describe what's actually on screen
- ❌ **No black bars** — use the correct FFmpeg scale+crop filter
- ❌ **No missing overlay** — address, price, brokerage, agent email must all be visible
- ❌ **No silent video** — if ElevenLabs fails, halt the run, don't ship without voice

**Per-clip checks before concat:**
```bash
# Check duration
ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1 clip_normalized.mp4
# Must be 5.0±0.1s

# Check motion (frame count)
ffprobe -v error -select_streams v:0 -show_entries stream=nb_frames -of default=noprint_wrappers=1 clip.mp4
# Must be ≥60 (24fps × 5s). If <60, Veo returned near-static output — regenerate.

# Check resolution
ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of default=noprint_wrappers=1 clip_normalized.mp4
# Must show 1920 / 1080
```

---

## State Files

```
state/
├── seen_listings.json       # All listings ever discovered (dedup discovery)
├── sent_listings.json       # All confirmed sends (dedup sends — init as {} if missing)
├── blocked_agents.json      # Permanent opt-out list (email + domain)
├── skipped_listings.json    # Listings skipped with reason + timestamp
├── brokerage-email-patterns.json  # Known patterns by brokerage name
└── scrape-failures.json

> ℹ️ **`brokerage-email-patterns.json` is included in the repo** and pre-seeded with confirmed patterns for major brokerages. The pipeline reads it automatically before every email lookup. Add new patterns as you discover them — the file grows over time.
> - Sotheby's: `firstname.lastname@sothebysrealty.com`
> - Compass: `firstname.lastname@compass.com` or `flastname@compass.com`
> - eXp Realty: `firstname.lastname@exprealty.com`
> - Serhant: `firstname.lastname@serhant.com`
     # Scraping/page-load failures log
```

**Before sending ANY email:** check `state/sent_listings.json` for the agent email. If already there, skip — prevents double-sends on retries.

---

## Per-Run Artifacts

```
runs/<YYYYMMDD_HHMMSS>/
├── run.json           # Status, counters, timestamps
└── listings/
    └── <listing_id>/
        ├── listing.json
        ├── photos/            # 6 hero photos, cropped
        ├── clips/             # 6 Veo clips, normalized
        ├── overlay.png
        ├── voiceover.mp3
        ├── video_master.mp4   # CRF 20 archive copy
        ├── video_delivery.mp4 # CRF 26 uploaded to Drive
        ├── gdrive-link.txt
        ├── email-draft.txt
        └── send-result.json
```

---

## Notion Pipeline Tracker (optional but recommended)

Log every send to a Notion database with these properties:
- `Listing` (title), `Agent Name`, `Agent Email`, `Address`, `Price`, `Video Link` (URL), `Email Sent` (checkbox), `Email Date`, `Status` (select), `Brokerage`, `City`, `Notes`

Status values: `Video Ready` → `Email Sent` → `Reply Received` → `Closed Deal` / `No Response` / `Opted Out`

---

## Configuration Reference

All placeholders to replace before running:

| Placeholder | Where to get it |
|---|---|
| `YOUR_GCP_PROJECT_ID` | GCP Console → project selector |
| `YOUR_GOOGLE_DRIVE_TOKEN.json` | GCP OAuth flow (Drive API scope) |
| `YOUR_AGENTMAIL_API_KEY` | agentmail.to → Settings → API Keys |
| `YOUR_AGENTMAIL_INBOX` | agentmail.to → your inbox address |
| `YOUR_ELEVENLABS_API_KEY` | elevenlabs.io → Profile → API Keys |
| `YOUR_NOTION_API_KEY` | notion.so/my-integrations |
| `YOUR_NOTION_DATABASE_ID` | URL of your Notion database |
| `YOUR_NAME` | Your outreach sender name |
| `YOUR_COMPANY` | Your company name |
| `YOUR_WEBSITE` | Your company website |
| `YOUR_CALENDLY_LINK` | Your booking page URL |
