# Publishing the `browse-anything` skill

This skill is **format-portable** — a single `SKILL.md` package can be
listed in every major skill registry. Below are the exact submission
steps for each. Aim for parallel submissions so users find it wherever
they look.

> Replace `<gh-org>` with your GitHub organisation (suggested:
> `browse-anything`) and the URLs below with your actual ones once the
> standalone repo exists.

---

## 0. Create the standalone repo (do this first)

The skill should live at the *root* of its own GitHub repo so most
package managers can pull it directly:

```bash
# from this monorepo
cd skills/browse-anything
gh repo create <gh-org>/browse-anything-skill --public \
  --description "Agent Skill: drive a real browser via the BrowseAnything platform"
git init && git add . && git commit -m "feat: initial browse-anything skill (v1.0.0)"
git branch -M main
git remote add origin git@github.com:<gh-org>/browse-anything-skill.git
git push -u origin main
git tag v1.0.0 && git push --tags
```

The repo's root must contain `SKILL.md` (Anthropic, skilltap, ClawHub
all expect this).

---

## 1. anthropics/skills (official Claude Code registry)

Anthropic accepts community-contributed skills via PR.

```bash
gh repo clone anthropics/skills
cd skills
git checkout -b add-browse-anything
mkdir -p browse-anything
cp -r ../<your local skills/browse-anything>/* browse-anything/
git add browse-anything
git commit -m "Add browse-anything skill"
gh pr create --title "Add browse-anything skill" --body "$(cat <<'EOF'
## Summary
Adds the `browse-anything` skill: drives a real Chromium browser via the
hosted BrowseAnything platform (https://browseanything.io) so Claude can
do anything on the web — book flights, scrape sites, fill forms, log into
apps, complete checkout flows, etc.

## What it includes
- SKILL.md (under 1024-char description, full when-to-use guide)
- 7 zero-dep Python scripts wrapping /api/v1 (stdlib only)
- REFERENCE.md, EXAMPLES.md, README.md, MIT LICENSE

## Verification
- Manual smoke-tested in Claude Code (project-scoped install)
- All scripts compile under py3.8+ without third-party deps
- Frontmatter passes the AgentSkills schema
EOF
)"
```

Reviewer checklist they typically look for:
- ✅ MIT-or-similar license file
- ✅ Description front-loads triggers and stays under 1024 chars
- ✅ No secrets/keys committed
- ✅ Scripts have no install step beyond `python3`
- ✅ README explains setup + verification

---

## 2. openclaw/skills (ClawHub)

OpenClaw uses the same SKILL.md format. PR into `openclaw/skills` under
your namespace folder.

```bash
gh repo clone openclaw/skills
cd skills
git checkout -b add-browse-anything
mkdir -p skills/browseanything/browse-anything
cp -r ../<your local skills/browse-anything>/* skills/browseanything/browse-anything/
git add skills/browseanything
git commit -m "Add @browseanything/browse-anything"
gh pr create --title "Add @browseanything/browse-anything" --body "..."
```

Or, once the standalone repo exists, register via the `clawhub` CLI:

```bash
npm i -g clawhub
clawhub login
clawhub publish --repo <gh-org>/browse-anything-skill --owner browseanything
```

That submits an entry that's installable with:

```bash
openclaw add @browseanything/browse-anything
```

The skill will then appear at
`https://openclawskills.best/skills/browseanything/browse-anything/`
and `https://docs.openclaw.ai/`.

---

## 3. obra/superpowers-marketplace (community Claude Code marketplace)

```bash
gh repo clone obra/superpowers-marketplace
cd superpowers-marketplace
git checkout -b add-browse-anything
# follow CONTRIBUTING.md — usually a YAML entry pointing at your standalone repo
```

The entry typically looks like:

```yaml
- name: browse-anything
  repo: <gh-org>/browse-anything-skill
  description: Drive a real Chromium browser via the BrowseAnything platform.
  category: web-automation
  author: browseanything
  license: MIT
```

Then open the PR.

---

## 4. skilltap / agentskills.io registry (multi-agent)

`skilltap` is the cross-agent installer (Claude Code, Cursor, Codex,
Gemini, Windsurf in one shot). Once your standalone repo is public:

```bash
npx skilltap submit <gh-org>/browse-anything-skill
```

It scrapes your `SKILL.md`, validates against the schema at
<https://agentskills.io/specification>, and surfaces it at
<https://skilltap.dev>.

---

## 5. Playbooks.com

Playbooks indexes skills automatically from public GitHub. Just make
sure your repo:
- Has `SKILL.md` at root
- Has a clear `README.md`
- Is tagged `agent-skills` and `claude-code` in the GitHub repo settings

It will appear at
`https://playbooks.com/skills/<gh-org>/browse-anything-skill`.

---

## 6. Announce

After the PRs land:

- Tweet/X with the install one-liner
- Post in the Anthropic Developers Discord (`#community-built`)
- Post in the OpenClaw Discord (`#skills-showcase`)
- Submit to the [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
  list under "Skills"
- Add a "Use it from your agent" section to the BrowseAnything landing
  page linking to each marketplace

---

## Versioning

When you change `SKILL.md` or any script:

1. Bump `metadata.version` in `SKILL.md` frontmatter (semver)
2. Tag a new release: `git tag v1.1.0 && git push --tags`
3. ClawHub auto-syncs from the latest tag; for `anthropics/skills` and
   `superpowers-marketplace` open a small bump PR

Breaking changes (e.g. removing a script flag) → major bump.
