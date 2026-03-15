# reeltor

Automated AI real estate listing video outreach — find a listing, generate a cinematic Veo video, email the agent.

## The Problem

Real estate agents pay $500–2,000 for professional listing videos. Most never get them. There's a window to show up with a free, polished video and open a conversation about paid work.

## The Fix

A daily cron that:
1. Finds an active listing on Zillow (or Bayut, Rightmove, Realtor.ca, Domain)
2. Validates it's active, finds the agent's email
3. Downloads 6 hero photos, crops to 16:9, submits each to Google Veo
4. Assembles a 30-second cinematic video with glassmorphic text overlay and ElevenLabs voiceover
5. Uploads to Google Drive, emails the agent with a free download link
6. Logs everything to a Notion pipeline tracker

No approval gate. Fully autonomous. One listing per day by default.

## Setup

See `SKILL.md` for full configuration, pipeline stages, cost guardrails, and the exact install steps.

Fill in the placeholders in `SKILL.md` before your first run:
- `YOUR_GCP_PROJECT_ID` — GCP project with Vertex AI / Veo access
- `YOUR_GOOGLE_DRIVE_TOKEN.json` — OAuth token file for Drive uploads
- `YOUR_AGENTMAIL_API_KEY` + `YOUR_AGENTMAIL_INBOX` — for email delivery
- `YOUR_ELEVENLABS_API_KEY` — for Laura voiceover
- `YOUR_NOTION_API_KEY` + `YOUR_NOTION_DATABASE_ID` — pipeline tracker
- `YOUR_NAME`, `YOUR_COMPANY`, `YOUR_WEBSITE`, `YOUR_CALENDLY_LINK` — email identity

## Cost

| Setting | Cost/listing | Cost/month |
|---|---|---|
| Correct (fast model, 5s clips, 1/day) | ~$4.50 | ~$135 |
| Wrong (standard model, 8s clips, 3/run, 2×/day) | ~$230 | ~$6,900 |

**Read the Cost Guardrails section in SKILL.md before enabling the cron.** The difference between correct and wrong config is $6,700/month.

## Schedule

Daily cron at 10 AM (your timezone). One listing, one email, one video per day. Scale up only after you've verified cost and quality.

## License

MIT
