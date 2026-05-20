# Browse Anything — Agent Skills

Official [Agent Skills](https://agentskills.io) packages for driving a real Chromium browser via the [Browse Anything](https://browseanything.io) platform.

## Skills

| Skill | Description |
|-------|-------------|
| [`browse-anything/`](./browse-anything/) | Drive a real browser with an autonomous AI agent — browse, scrape, fill forms, log in, book, buy, and more |

## Quick install

Clone this repo and copy the skill into your agent’s skills folder:

```bash
git clone --depth 1 https://github.com/mehdi149/browseanything-skills.git
```

Then copy `browse-anything/` into the path your agent expects (see [browse-anything/README.md](./browse-anything/README.md)).

## Setup

1. Create a `ba_live_*` API key at [platform.browseanything.io](https://platform.browseanything.io) → Settings → API Keys.
2. `export BROWSEANYTHING_API_KEY=ba_live_...`

## License

MIT — see each skill’s `LICENSE` file.
