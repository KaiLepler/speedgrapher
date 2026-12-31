# Speedgrapher: Kai's Operator Guide for Mistral Vibe

A practical, step-by-step guide for **maintaining**, **versioning/building**, **installing**, and **using** Speedgrapher from your fork (`KaiLepler/speedgrapher`) on your Mac with **Mistral Vibe CLI** and **Vibe Desktop**.

This is the Vibe counterpart to [readme-for-kai.md](readme-for-kai.md). Repository maintenance, versioning, building, and releasing stay the same. The integration changes because Vibe uses different MCP and skill configuration locations.

> [!IMPORTANT]
> The current `speedgrapher install` and `speedgrapher init` commands write the Antigravity/Gemini layout (`mcp_config.json` and `.agents/`). Vibe does **not** read `mcp_config.json`.
>
> For Vibe, register the MCP server manually in `config.toml` and install the skills into a Vibe-recognized skills directory using `--skills-dir`.

---

## 0. How It Fits Together

```mermaid
flowchart LR
    A["Edit code / skills"] --> B["make test"]
    B --> C["git commit + push"]
    C --> D{"Release?"}
    D -- "No, just use locally" --> E["make build"]
    D -- "Yes" --> F["make bump-version VERSION=x.y.z"]
    F --> G["git push origin vx.y.z"]
    G --> H["GitHub Actions runs GoReleaser"]
    H --> I["GitHub Release + binaries"]
    F --> E
    E --> J["cp bin/speedgrapher ~/.local/bin/"]
    J --> K["Configure Vibe MCP + install skills"]
    K --> L["Use in Vibe CLI / Vibe Desktop"]
```

There are three separate things to keep in mind:

| Thing | What it is | Where it lives for Vibe |
| :--- | :--- | :--- |
| **Binary** | The `speedgrapher` executable (CLI + MCP server) | `bin/speedgrapher` → copy to `~/.local/bin/` |
| **MCP registration** | A `[[mcp_servers]]` entry telling Vibe how to launch the server | `~/.vibe/config.toml` globally or `.vibe/config.toml` per project |
| **Skills** | The 6 `SKILL.md` personas, **embedded inside the binary** | Unpacked into `~/.vibe/skills/`, `.vibe/skills/`, or another Vibe skills directory |

> [!IMPORTANT]
> Skills are compiled into the binary (`//go:embed` in [skills.go](skills/skills.go)). If you edit a `SKILL.md`, you must **rebuild**, copy the new binary, and then **reinstall the skills with `--force`**. Otherwise Vibe keeps using the old copy.

### Antigravity → Vibe comparison

| Area | Antigravity guide | Mistral Vibe |
| :--- | :--- | :--- |
| MCP registration | `~/.gemini/config/mcp_config.json`, written by `speedgrapher install` | `[[mcp_servers]]` in `~/.vibe/config.toml` or `.vibe/config.toml`, edited manually |
| Workspace MCP file | `.agents/mcp_config.json` | Not used by Vibe; use `.vibe/config.toml` instead |
| Project skills | `.agents/skills/` | `.vibe/skills/` or `.agents/skills/`; both require a trusted project folder |
| Global skills | `~/.gemini/config/skills/` | `~/.vibe/skills/` or `~/.agents/skills/` |
| Applying config changes | Reload/restart Antigravity | `/reload` in Vibe CLI; start a new session in Vibe Desktop |

---

## 1. Maintaining the Repo

### 1.1 The daily dev loop

```bash
cd ~/Developer/GitHub/speedgrapher

git pull                      # get latest from your fork
# ... edit code ...
make test                     # all packages, verbose
make build                    # -> bin/speedgrapher
./bin/speedgrapher version    # quick sanity check
./bin/speedgrapher check      # verifies Vale / Git / Hugo / Go deps

git add -A && git commit -m "feat: ..." && git push
```

Other useful targets in the [Makefile](Makefile):

| Command | What it does |
| :--- | :--- |
| `make test-cov` | Tests + `coverage.out` (view: `go tool cover -html=coverage.out`) |
| `make clean` | Deletes `bin/`, `coverage.out`, `dist/` |
| `go mod tidy` | Cleans up dependencies after you add or remove imports |

Dependabot ([.github/dependabot.yml](.github/dependabot.yml)) opens PRs for dependency bumps. Merge them after CI and `make test` pass.

### 1.2 Pulling changes from the original project (danicat, optional)

> [!NOTE]
> The module path is now `github.com/KaiLepler/speedgrapher`. Upstream still uses `github.com/danicat/speedgrapher`, so merges will conflict on `import` lines. After merging, run:
> `grep -rl 'github.com/danicat/speedgrapher' --include='*.go' . | xargs sed -i '' 's#github.com/danicat/speedgrapher#github.com/KaiLepler/speedgrapher#g'`

Your repo only has `origin` right now. To get Dani's upstream changes, add it once:

```bash
git remote add upstream https://github.com/danicat/speedgrapher.git
```

Then, whenever you want to sync:

```bash
git fetch upstream --tags
git checkout main
git merge upstream/main        # or: git rebase upstream/main
make test
git push origin main
git push origin --tags         # optional: mirror upstream tags into your fork
```

### 1.3 Editing skills

```bash
# 1. Edit e.g. skills/deslopify/SKILL.md
# 2. Rebuild so the new text gets embedded
make build
cp bin/speedgrapher ~/.local/bin/

# 3a. Overwrite the global Vibe copies
speedgrapher install --skills --skills-dir "$HOME/.vibe/skills" --force

# 3b. Or overwrite project-local Vibe copies from another repo
# speedgrapher install --skills --skills-dir "$PWD/.vibe/skills" --force
```

Then reload Vibe CLI with `/reload`, or start a new Vibe Desktop session if the skill list does not refresh.

---

## 2. Versioning & Tags (the part that's confusing)

### 2.1 The rule: the Git tag *is* the version

No file in the source code holds the version number (see [ADR-0005](design/adr/0005-source-of-truth-for-versions-is-git-tags.md)). The version is injected **at build time**:

```makefile
VERSION ?= $(shell git describe --tags --always --dirty | sed 's/^v//')
LDFLAGS  = -ldflags "-s -w -X main.version=$(VERSION)"
```

`git describe` looks at the nearest tag and describes your current commit relative to it:

| Repo state | `git describe` | `speedgrapher version` prints |
| :--- | :--- | :--- |
| HEAD is exactly on tag `v0.10.0` | `v0.10.0` | `0.10.0` |
| Commits after `v0.10.0` | `v0.10.0-N-g…` | `0.10.0-N-g…` |
| Same, plus uncommitted changes | `v0.10.0-N-g…-dirty` | `0.10.0-N-g…-dirty` |
| No tags at all | `a2cbf9c` | `a2cbf9c` |

So the order matters: **commit → tag → build**. If you build before tagging, the binary gets the "commits after the old tag" version.

### 2.2 What you set, and where

| What | Where you set it | Notes |
| :--- | :--- | :--- |
| Release version | **Command line only**: `make bump-version VERSION=0.11.0` | Must be passed explicitly; the target refuses otherwise |
| Tag format | Automatic: `v` + VERSION (e.g. `v0.11.0`) | The `v` prefix is **required**. The release workflow only triggers on `v*` tags |
| One-off local version | `make build VERSION=0.11.0-test` | Stamps the binary **without** creating a tag. Good for experiments |
| `GITHUB_TOKEN` (CI) | Nothing to do: GitHub provides it automatically | The workflow already declares `permissions: contents: write` |
| Actions on your repo | GitHub → your repo → **Settings → Actions → General** | See [4.2](#42-troubleshooting-github-actions) |

Pick the next number using semver:
- **Patch** `0.10.0 → 0.10.1`: bug fixes, doc fixes, skill text tweaks
- **Minor** `0.10.0 → 0.11.0`: new tool, new skill, new CLI flag
- **Major** `0.x → 1.0.0`: breaking CLI/MCP changes (or when you decide it's "stable")

### 2.3 Fixing a tag mistake (before pushing)

```bash
git tag -d v0.11.0                    # delete local tag
make bump-version VERSION=0.11.0      # re-create on the right commit
```

If you already pushed it: `git push origin :refs/tags/v0.11.0`, then delete the GitHub Release in the web UI and re-tag. Avoid this if anyone has already installed that version.

---

## 3. Building

### 3.1 Local build (what you'll do 95% of the time)

```bash
make build                     # version from git describe
./bin/speedgrapher version
```

The output is a single static binary at `bin/speedgrapher` (git-ignored).

### 3.2 Cross-platform release build (optional, local dry run)

GoReleaser builds for macOS, Linux, and Windows using [.goreleaser.yaml](.goreleaser.yaml). To test the packaging locally without publishing:

```bash
brew install goreleaser        # one-time
make snapshot                  # -> dist/ with all archives, nothing uploaded
ls dist/
```

Archive names look like `darwin.arm64.speedgrapher.tar.gz`. [install.sh](install.sh) depends on this exact naming, so don't change `name_template` without also updating `install.sh`.

---

## 4. Releasing (Publishing to GitHub)

### 4.1 The recommended flow: let GitHub Actions do it

```bash
# 0. Clean tree on main, everything pushed
git status                               # must be clean
git pull

# 1. Verify
make test

# 2. Tag the release commit (annotated tag v0.11.0)
make bump-version VERSION=0.11.0

# 3. (Optional) build + check the stamp locally
make build && ./bin/speedgrapher version   # -> 0.11.0

# 4. Push the tag: this triggers the release
git push origin v0.11.0
```

Pushing the tag triggers [release.yml](.github/workflows/release.yml), which runs GoReleaser and creates a GitHub Release with binaries and an auto-generated changelog. Watch it with:

```bash
gh run watch                 # live CI progress
gh release view v0.11.0      # check the published release
```

> [!WARNING]
> **Don't also run `make release` locally** after pushing the tag. CI already publishes the release, so running it locally would try to publish a second time and fail or collide. Only use `make release` if you have no CI. It needs `goreleaser` installed and `export GITHUB_TOKEN=$(gh auth token)`.

The fork remains **`KaiLepler/speedgrapher`**: the Go module path, imports, `install.sh` download source, and README install commands all use that repository.

### 4.2 Troubleshooting GitHub Actions

If a release fails with `403 Resource not accessible by integration`:

1. Open **https://github.com/KaiLepler/speedgrapher/settings/actions**.
2. **Actions permissions** → select **Allow all actions and reusable workflows**.
3. **Workflow permissions** → select **Read and write permissions** → **Save**.
4. Open the **Actions** tab. If it shows *"Workflows aren't being run on this repository"*, click **Enable**.

Same thing from the terminal:

```bash
# Inspect
gh api repos/KaiLepler/speedgrapher/actions/permissions
gh api repos/KaiLepler/speedgrapher/actions/permissions/workflow

# Enable (only if needed)
gh api -X PUT repos/KaiLepler/speedgrapher/actions/permissions -F enabled=true -f allowed_actions=all
gh api -X PUT repos/KaiLepler/speedgrapher/actions/permissions/workflow -f default_workflow_permissions=write
```

Verify after your first tag push:

```bash
gh run list --workflow=release.yml     # should show a run for your tag
gh run watch                           # follow it live
gh release list                        # release with OS archives
```

---

## 5. Installing for Mistral Vibe

### 5.1 Build and place the binary

```bash
cd ~/Developer/GitHub/speedgrapher
make build
cp bin/speedgrapher ~/.local/bin/          # on your PATH, keeps the version stamp
speedgrapher version                       # verify it resolves from anywhere
speedgrapher check
```

Why `cp` instead of `go install ./cmd/speedgrapher`? `go install` skips the Makefile's `-ldflags`, so the version shows up as a commit hash instead of the tag-derived version. Both work. `cp` just gives you nicer version output.

For Vibe Desktop, prefer an **absolute path** in the MCP config, such as `/Users/kai/.local/bin/speedgrapher`. A GUI app may not inherit your shell's `PATH`.

### 5.2 Register the MCP server manually

Choose **one** scope:

| Scope | File to edit |
| :--- | :--- |
| Global: available in every Vibe project | `~/.vibe/config.toml` |
| Project only | `.vibe/config.toml` in the project root |

Add this block to the chosen file:

```toml
[[mcp_servers]]
name = "speedgrapher"
transport = "stdio"
command = "/Users/kai/.local/bin/speedgrapher"
args = ["mcp"]
```

If `speedgrapher` is reliably on `PATH` in the app you use, replace only the `command` line with:

```toml
command = "speedgrapher"
```

> [!NOTE]
> Back up the existing config before editing. Project-local `.vibe/` configuration is only loaded when the project folder is trusted. In Vibe CLI, run `/reload` after editing; in Vibe Desktop, start a new session. The `/connectors` page is for account connectors and does not list locally configured MCP servers.

The MCP server exposes these tools:

| MCP tool | Purpose |
| :--- | :--- |
| `fog` | Gunning Fog readability score |
| `slop` | AI cliché / AI-slop detection |
| `analyze_seo` | Technical SEO audit |
| `vale` | Vale style linting |

The direct CLI also accepts `seo` as an alias for the SEO tool.

### 5.3 Install the embedded skills

The Speedgrapher skills already have valid Vibe `SKILL.md` frontmatter (`name` + `description`). Vibe treats them as user-invocable by default.

**Global install:**

```bash
speedgrapher install --skills --skills-dir "$HOME/.vibe/skills" --force
```

**Project install:**

```bash
cd ~/path/to/blog
speedgrapher install --skills --skills-dir "$PWD/.vibe/skills" --force
```

`--force` overwrites existing copies of these six skills. Omit it if you want Vibe to keep existing files.

Vibe searches these skill locations, in order:

1. `skill_paths` entries from `config.toml`
2. `.vibe/skills/` — project scope, trusted folder required
3. `.agents/skills/` — project scope, trusted folder required
4. `~/.vibe/skills/` — user global
5. `~/.agents/skills/` — user global

The installed personas are:

| Skill | Purpose |
| :--- | :--- |
| `deslopify` | Removes AI clichés, filler buzzwords, and repetitive syntactic tropes |
| `inverted-pyramid` | Puts the highest-value information first |
| `tech-interviewer` | Extracts problem statements and gathers material before drafting |
| `tech-writer` | Structured technical writing and tone alignment |
| `tech-reviewer` | Quality gate using `fog`, `slop`, and `vale` |
| `tech-publisher` | Pre-publication SEO checklists and metadata audit |

### 5.4 What the Speedgrapher installer does — and does not do

| Command | Effect for Vibe |
| :--- | :--- |
| `speedgrapher install` | Writes Antigravity/Gemini `mcp_config.json` and unpacks skills there; **not sufficient for Vibe MCP** |
| `speedgrapher install --mcp` | Writes `mcp_config.json`; **not Vibe `config.toml`** |
| `speedgrapher install --skills --skills-dir "$HOME/.vibe/skills"` | Unpacks skills where Vibe can find them |
| `speedgrapher init` | Creates `speedgrapher.json` and Antigravity-style `.agents/` files |
| `speedgrapher init --no-workspace` | Creates only `speedgrapher.json`; suitable before manual Vibe setup |

### 5.5 Upgrading after changes

```bash
cd ~/Developer/GitHub/speedgrapher
git pull && make test && make build
cp bin/speedgrapher ~/.local/bin/

# Only if the embedded skills changed:
speedgrapher install --skills --skills-dir "$HOME/.vibe/skills" --force
```

The MCP config does not need to change when you replace the binary at the same path. Reload Vibe CLI with `/reload`, or start a new Vibe Desktop session.

### 5.6 Uninstalling from Vibe

Remove the `[[mcp_servers]]` block for `speedgrapher` from the Vibe `config.toml` you edited. Then remove the skills and binary:

```bash
# Global Vibe skills
speedgrapher uninstall --skills --skills-dir "$HOME/.vibe/skills"

# Or project-local Vibe skills, from the project root
# speedgrapher uninstall --skills --skills-dir "$PWD/.vibe/skills"

rm ~/.local/bin/speedgrapher
```

> [!WARNING]
> Do **not** use plain `speedgrapher uninstall` expecting it to clean Vibe. By default it targets the Antigravity/Gemini config under `~/.gemini/config`.

---

## 6. Applying & Using It

### 6.1 In Mistral Vibe

After global setup, Speedgrapher is available in every Vibe workspace. Nothing needs to be added to other repos. Just ask in chat:

| Goal | Example prompt |
| :--- | :--- |
| Detect AI slop | *"Run the slop tool on `drafts/post.md` and list the worst sentences."* |
| Readability | *"What's the Fog index of the intro in `README.md`? Aim for under 13."* |
| Style lint | *"Run vale on `docs/guide.md` and fix the errors."* |
| SEO audit | *"Run analyze_seo on `content/posts/mcp.md` with keyword `mcp`."* |
| Persona: rewrite | *"Use the deslopify skill to rewrite `intro.md` so it sounds human."* |
| Persona: full pipeline | *"Use tech-interviewer to interview me about X, then tech-writer to draft, tech-reviewer to gate it, and tech-publisher to prep it."* |

In Vibe CLI, user-invocable skills can also be opened directly, for example `/deslopify`. In Vibe Desktop, use the composer's `/` menu to pick a skill.

Suggested writing pipeline for a blog post:

```mermaid
flowchart LR
    I["tech-interviewer\ngather facts"] --> W["tech-writer\ndraft"]
    W --> D["deslopify\nclean voice"]
    D --> R["tech-reviewer\nfog + slop + vale"]
    R -- "fails" --> W
    R -- "passes" --> P["tech-publisher\nSEO + checklist"]
```

In Vibe Desktop, the **Files** panel shows the project file tree. Open it with the **+** in the panel/tab bar beside the conversation, or from the command palette → **Files**.

### 6.2 Per-project setup (optional)

Inside a blog/docs repo, if you want project-specific settings:

```bash
cd ~/path/to/blog
speedgrapher init --no-workspace       # creates speedgrapher.json only

# Add the [[mcp_servers]] block to .vibe/config.toml
# Then install project-local Vibe skills:
speedgrapher install --skills --skills-dir "$PWD/.vibe/skills" --force
```

Trust the project folder when Vibe asks, otherwise project-local `.vibe/` configuration and skills are ignored.

Add domain terms to `speedgrapher.json` so Vale stops flagging them:

```json
{
  "accept": ["Speedgrapher", "MCP", "Mistral Vibe", "Vibe", "agentic"]
}
```

A project-level `.vale.ini` takes priority over the bundled Vale rules.

### 6.3 From the terminal (no agent needed)

```bash
speedgrapher list                                   # available tools
cat draft.md | speedgrapher call slop               # pipe a file
cat draft.md | speedgrapher call fog
speedgrapher call vale '{"path": "draft.md"}'
speedgrapher call seo  '{"path": "index.html", "keyword": "mcp"}'
```

You can also ask Vibe to run these CLI commands when it needs direct tool output.

### 6.4 As an HTTP service (rarely needed)

```bash
speedgrapher mcp --listen=127.0.0.1:8080
```

For an HTTP-capable Vibe MCP config, use:

```toml
[[mcp_servers]]
name = "speedgrapher"
transport = "http"
url = "http://127.0.0.1:8080"
```

Stdio is the simpler default for local Vibe sessions because Vibe starts and stops the server process itself.

---

## 7. Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| `speedgrapher: command not found` | `cp bin/speedgrapher ~/.local/bin/` (or `which -a speedgrapher` to check). For Vibe Desktop, use the absolute path in `config.toml`. |
| Version shows `...-dirty` | You built with uncommitted changes. Commit first, then rebuild |
| Version shows `0.10.0-N-g…` after tagging | You built **before** tagging. Run `make build` again |
| `speedgrapher install` seems to do nothing for Vibe | Expected: it writes Antigravity/Gemini `mcp_config.json`. Add the Vibe `[[mcp_servers]]` block manually. |
| Vibe doesn't see the Speedgrapher MCP tools | Check the `[[mcp_servers]]` block in the correct `config.toml`, use an absolute binary path, then `/reload` in CLI or start a new Desktop session. Check `~/.vibe/logs/vibe.log`. |
| Skills don't show up in Vibe | Check the skills directory, valid `SKILL.md` frontmatter, and project trust. Reload CLI or start a new Desktop session if the list does not refresh. |
| Skill edits don't show up | Rebuild → copy binary → `speedgrapher install --skills --skills-dir <vibe-skills-dir> --force` |
| Release workflow didn't run | Tag must start with `v` and be pushed (`git push origin vX.Y.Z`). See [4.2](#42-troubleshooting-github-actions) |
| Release fails with `403` | Settings → Actions → Workflow permissions → **Read and write** |
| `install.sh` download 404 | No GitHub release exists for that tag yet. Do a release first (4.1) |
| GoReleaser: "git is in a dirty state" | Commit or stash everything; the tag must point at a clean HEAD |
| Vale errors on first run | `speedgrapher check`. Vale gets auto-downloaded on first use (needs network) |

---

## 8. Cheat Sheet

```bash
# Dev loop
make test && make build && ./bin/speedgrapher version

# Use my latest local code everywhere
make build && cp bin/speedgrapher ~/.local/bin/

# Global Vibe skills
speedgrapher install --skills --skills-dir "$HOME/.vibe/skills" --force

# Project Vibe skills, from the project root
speedgrapher install --skills --skills-dir "$PWD/.vibe/skills" --force

# Release v0.11.0
git status && make test
make bump-version VERSION=0.11.0
git push origin v0.11.0 && gh run watch

# Sync from upstream
git fetch upstream --tags && git merge upstream/main && make test && git push
```

Vibe config reminder:

```toml
[[mcp_servers]]
name = "speedgrapher"
transport = "stdio"
command = "/Users/kai/.local/bin/speedgrapher"
args = ["mcp"]
```
