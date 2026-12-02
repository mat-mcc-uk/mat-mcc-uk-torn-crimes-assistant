# Torn Crimes 2.0 Assistant

A userscript that adds advice to Torn's Crimes 2.0 page. It reads the page and never clicks, so every action stays with the player. It needs no API key.

## Install

Open this link with Tampermonkey or Torn PDA installed:

https://raw.githubusercontent.com/mat-mcc-uk/mat-mcc-uk-torn-crimes-assistant/main/crimes-assistant.user.js

Both will pick up new versions from the same link.

## What it covers

| Crime | What you see |
|---|---|
| Scamming | Outlines the response to press, with fail and reward chances for each option, planned three moves ahead |
| Arson | Job cards, plus live warnings while a fire burns (intensity, momentum, responders) |
| Burglary | "Case first", "Case once more" or "Burgle now" per target, from its confidence and status |
| Card Skimming | Recover advice per skimmer, sale value, distance to the next price tier, honour progress |
| Disposal | Outlines the safest method for each job and lists the items today's jobs need |
| Shoplifting | Says which stores have security down right now, and warns on notoriety |
| Forgery | Names the best project for your skill and flags steps that fail often |
| Bootlegging | Which genre to copy next, and progress toward the Cinephile honour |
| Graffiti | Best spray colour per district for cash and for reputation |
| Hustling | Calls win or lose on the next bet from each member's attention and suspicion |
| Pickpocketing | Badges each mark go/caution/skip from its tier, status and build against your skill |
| Cracking | Outlines the best-value target and ranks the rest in the hint bar; a password matcher below it filters a common-password wordlist by the characters revealed and lists top candidates per target |

Each crime has a "hide" switch in its hint bar. Run `CCA.reset()` in the console to bring every module back.

## Known limits

- Scamming move ranges come from a community guide. Banked Accelerate stacks are not tracked.
- Arson coaching during a live fire is not built yet.
- Burglary target names may differ from the guide's; unknown names get advice without a casing count.
- Cracking ranks by reward band then fewest slots, not true value per nerve. Encrypted targets and the final Crack action are unverified live (no target above skill 14 was on screen when wired).
- The Cracking password matcher downloads a wordlist from GitHub (hence the `GM_xmlhttpRequest` grant and `@connect`). Candidates narrow as you reveal characters; with none revealed it just lists the most common passwords of each length. The 10M list is not cached. Match logic and the panel are verified; the download itself only runs under Tampermonkey/PDA, so test it there after installing.

## Development

All rule data sits in the `RULES` object at the top of the script. The decision logic is pure and tested:

```
node test.js
```

## Credits

Rules and data come from the "[Crimes 2.0] In-Depth Guide" series on the Torn forums and its linked reference sheets.
