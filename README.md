# Social Media Agent – a Claude skill for creators

Turn Claude into your personal social media manager.

The agent studies what already works on your Instagram, Facebook, TikTok, LinkedIn or YouTube, turns it into a posting plan **you approve**, then runs it day by day:

- **Analyzes your account and website:** your best posts, formats, hooks, posting times and writing voice, all backed by your real numbers
- **Builds a 4-week plan** and waits for your approval before scheduling anything
- **Asks before every post:** "Post this?" Yes / edit / move / skip. No answer = nothing gets posted
- **Writes in your voice**, not generic AI copy
- **Tells you exactly what to film:** scene-by-scene shot lists with framing, lines to say and on-screen text
- **Books filming time in your calendar** with the [personal-secretary](#works-with-personal-secretary) skill and reminds you on shoot days
- **Weekly review:** what worked, what didn't, and suggested changes (which you approve too)

## What you need

| | Required? | Why |
|---|---|---|
| Claude (Pro, Max, Team or Enterprise) | Yes | Runs the skill and the daily scheduled tasks |
| Notion (or Google Drive) | Recommended | Stores your plan, so each daily run picks up where it left off |
| A publishing connector (e.g. WoopSocial, Buffer) | Optional | For automatic posting. Without it, you get ready-to-paste posts |
| Analytics access or Insights screenshots | Yes | So the analysis uses your real numbers |
| Google Calendar or Outlook | Recommended | For booking filming slots |

**Instagram:** automatic posting needs a Creator or Business account linked to a Facebook Page.

## Install

**Claude app:** download `social-media-agent.zip` from Releases (or zip the `social-media-agent` folder) and upload it where you manage skills in Claude.

**Claude Code:** copy the `social-media-agent` folder into `~/.claude/skills/`.

## Get started

Say to Claude:

> Set up my social media agent. My Instagram is @yourhandle and my website is yoursite.com.

## Works with personal-secretary

If you also install the **personal-secretary** skill, the two work together: the social media agent sends filming requests, and your secretary finds a free slot, offers you two options and books the one you pick, with the shot list in the calendar event.

Without it, the social media agent books filming slots in your calendar itself.

## Safe by default

- Nothing is posted without your yes, for that specific post, that day
- It never comments, replies to DMs, follows accounts, runs ads or changes your profile unless you ask
- It never asks for your passwords: access goes through connected tools only
- Sponsored posts get a paid-partnership label or #ad

## Author

Built by **Nadin Elshafey**, AI engineer.
🌐 [nadin-elshafey.netlify.app](https://nadin-elshafey.netlify.app) · 💻 [github.com/nadeenfarid](https://github.com/nadeenfarid)

Questions or ideas? Open an issue.
