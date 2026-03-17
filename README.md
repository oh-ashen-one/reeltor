# reeltor

Automated AI real estate listing video outreach — find a listing, generate a cinematic Veo video, email the agent for free, convert responses into paid clients.

## The Problem

Real estate agents pay $500–2,000 for professional listing videos. Most never get them because it's expensive, slow, and requires hiring a crew. There's a wide-open window: show up with a polished, free AI video and start a conversation about paid work.

## The Fix

A daily OpenClaw cron that:
1. Finds an active listing on Zillow (or Bayut, Rightmove, Realtor.ca, Domain)
2. Validates it's active and finds the agent's email
3. Downloads 6 hero photos, crops to 16:9, submits each to Google Veo 3.1 Fast
4. Assembles a 30-second cinematic video with glassmorphic text overlay and ElevenLabs voiceover
5. Uploads to Google Drive, emails the agent a free download link
6. Logs to Notion

No approval gate. No manual steps. One listing per day by default.

## Cost

| Config | Cost/video | Cost/month |
|---|---|---|
| ✅ Correct (veo-3.1-fast, 5s clips, 1/day) | **~$5.00** | ~$150 |
| ❌ Wrong (standard model, 8s, 3/run, 2×/day) | ~$230 | ~$6,900 |

**The difference between correct and wrong config is $6,750/month.** The Cost Guardrails section in SKILL.md explains exactly what to verify before your first run.

## What You'll Need

- **GCP project** with Vertex AI API enabled and Veo access *(Veo requires separate access approval — request at cloud.google.com/vertex-ai/generative-ai/docs/video/overview)*
- **Google Drive OAuth token** (for hosting videos)
- **AgentMail account + inbox** (agentmail.to — for email delivery)
- **ElevenLabs API key** (for voiceover)
- **Notion database** (optional — for pipeline tracking)
- **Your outreach identity** — name, company, website, Calendly link

**System dependencies (install once):**
```bash
# FFmpeg
brew install ffmpeg        # Mac
sudo apt install ffmpeg    # Linux

# Python packages
pip3 install Pillow google-auth google-api-python-client
```

When you load this skill, your OpenClaw will walk you through each requirement and won't proceed until everything is confirmed. No guessing what's missing.

## Setup

1. Add the skill to your OpenClaw workspace
2. Tell your OpenClaw: `"Set up the Reeltor pipeline"`
3. It will ask for each config value, write the config file, run sanity checks on Drive/AgentMail/ElevenLabs, then enable the cron

Full configuration details, pipeline stages, prompt templates, overlay code, and cost guardrails are in `SKILL.md`.

## Voiceover Voice

The default voice is **Laura** (ElevenLabs voice ID: `FGY2WhTYpPnrIDTdsKH5`) — warm, confident, works well for luxury real estate.

To use a different voice, replace the voice ID in `config.json`:
```json
{
  "elevenlabs_voice_id": "YOUR_VOICE_ID_HERE"
}
```

Browse voices at [elevenlabs.io/voice-library](https://elevenlabs.io/voice-library). For real estate, look for voices tagged: professional, warm, confident. Avoid anything breathy or overly casual — agents are businesspeople.

## What the Email Looks Like

```
Subject: [FIRST_NAME], I made an AI video of your [ADDRESS] listing

Hi [FIRST_NAME],

My name is [YOUR_NAME] from [YOUR_COMPANY]. We create high-quality AI-powered 
cinematic videos for real estate agents.

I made one for your listing at [ADDRESS], [CITY] — watch it 
for free here:

https://drive.google.com/file/d/[file_id]/view

Post it on Instagram, send it to buyers, use it however you want. 
No strings, no invoice, it's yours.
...
```

Agents respond when they see their own listing transformed. Reciprocity kicks in. One reply opens the paid conversation.

## Pricing Model (after they respond)

- **Basic** — 16:9 landscape video: $199/listing
- **Pro** — 16:9 + 9:16 portrait for Reels/TikTok: $399/listing

One paying client at Basic covers 40 free spec videos. At Pro, covers 80.

## Schedule

Daily cron at 10 AM. One listing, one email, one video per day. Scale after verifying your first week's costs.

## License

MIT
