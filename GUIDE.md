# Publish a website with Claude + GitHub — WorldFirst team guide

A one-time setup to connect *your own* GitHub account to Claude, then a repeatable flow to put any
page live on the web — in minutes, for free. No prior coding needed.

> **Live version of this guide:** https://worldfirst-marketing.github.io/team-publish-guide/

---

## How it fits together

| Piece | What it does | Who it belongs to |
|---|---|---|
| **Claude** | Does the work — writes the page, runs the commands, deploys it | Your Claude team account |
| **GitHub** | Stores the website files and hosts the live page (GitHub Pages) | **Your own** GitHub account |
| **The connection** | A GitHub login saved on *your computer* that Claude uses on your behalf | Lives on your machine — set up once |

**The key idea:** Claude has no GitHub access of its own. It uses whatever GitHub login is saved on
the computer it's running on. So each teammate connects *their own* GitHub account once — after that,
Claude can publish for them.

---

## Part 1 — One-time setup (do this once, per person)

You can hand most of this to Claude. The quoted lines are prompts you can paste straight in.

**1. Create your GitHub account.**
Sign up at <https://github.com/signup> with your work email. Suggested username convention:
`wf-firstname` (e.g. `wf-cathy`). The free plan publishes public sites at no cost.

**2. Get access to the team's sites (recommended).**
Ask the admin to add you to the **WorldFirst GitHub Organisation**, or invite you as a **collaborator**
on the repo you'll work on. Accept the email invite. (Optional — you can publish under your own
account without it, but the org keeps everything in one place.)

**3. Make sure Git + GitHub CLI are installed.**
> Paste into Claude: *"Check whether git and the GitHub CLI (gh) are installed on this machine, and install them if they're missing."*

Or do it yourself:
```bash
# Windows (PowerShell)
winget install --id Git.Git -e
winget install --id GitHub.cli -e

# Mac (Terminal)
brew install git gh
```

**4. Connect your GitHub account to Claude.**
```bash
gh auth login
```
Choose: **GitHub.com → HTTPS → Yes (authenticate Git) → Login with a web browser.** Copy the one-time
code, press Enter, approve in the browser.
> Or paste into Claude: *"Help me log in to my GitHub account with the gh CLI."*

**5. Confirm it worked.**
```bash
gh auth status
```
You should see `✓ Logged in to github.com account <your-username>`.

---

## Part 2 — Publish a website (the repeatable flow)

**1. Put your site in a folder** with at least an `index.html`.

**2. Create the repo and push it** (run from inside the folder):
```bash
git init -b main
git add .
git commit -m "Initial site"
gh repo create my-site-name --public --source=. --remote=origin --push
```

**3. Turn on GitHub Pages:**
```bash
gh api -X POST repos/<your-username>/my-site-name/pages \
  -f "source[branch]=main" -f "source[path]=/"
```
(Or on github.com: repo → **Settings → Pages → Source = main / root → Save**.)

**4. Open your live site** (after ~1 min):
```
https://<your-username>.github.io/my-site-name/
```

---

## Part 3 — Update a live site

```bash
git add .
git commit -m "Update headline and CTA"
git push
```
Live again in under a minute. Or just tell Claude what to change and ask it to push.

---

## The easy way: just ask Claude

Once Part 1 is done, you rarely need the commands. Example prompts:

- **Create & publish:** *"Build a one-page landing page for `<campaign>` with this copy: … and publish it to GitHub Pages under my account. Give me the live URL."*
- **Update:** *"Change the hero headline on my `<site>` to '…' and push it live."*
- **From existing files:** *"Publish the files in this folder as a GitHub Pages site."*

---

## Team conventions

- **Names:** usernames `wf-firstname`; repos lowercase-with-hyphens and descriptive (`q3-seller-lp`, not `test2`).
- **Public vs private:** Pages sites are public — never commit confidential material (draft pricing, internal notes, credentials).
- **Compliance first:** get sign-off *before* a customer-facing page goes live, especially any rate/fee/comparison claim.
- **Custom domains:** want a real `worldfirst` subdomain instead of `github.io`? Ask Claude/admin to set up DNS + custom domain.
- **Ownership:** prefer the shared **Organisation** so sites survive staff changes.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `gh: command not found` | GitHub CLI not installed — see Setup step 3 |
| Auth shows the wrong account | `gh auth logout`, then `gh auth login` with the right one |
| 404 right after publishing | Normal for 1–2 min while Pages builds — refresh |
| 404 that never resolves | File must be named exactly `index.html`; Pages source = main / root |
| "Permission denied" on a team repo | Accept the collaborator/org invite (Setup step 2) |

**Security:** your GitHub login is stored on your computer. Don't share your laptop login or GitHub
password, never paste a personal access token into a chat, and run `gh auth logout` on a lost device.
