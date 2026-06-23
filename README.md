# apm-consumer

Consumes the **`team-toolkit`** package from the
[apm-marketplace](https://github.com/yelghali/apm-marketplace) APM marketplace
and deploys its primitives into **GitHub Copilot**.

What gets installed (GitHub Copilot paths):

| Primitive | Path |
|-----------|------|
| `pr-description` skill | `.agents/skills/pr-description/SKILL.md` |
| `code-reviewer` agent | `.github/agents/code-reviewer.agent.md` |
| `commit-style` instruction | `.github/instructions/commit-style.instructions.md` |

## Consume the marketplace in GitHub Copilot

```powershell
# Make git non-interactive so the install does not hang on a credential prompt
$env:GIT_TERMINAL_PROMPT = "0"
$env:GCM_INTERACTIVE     = "never"
# Private marketplace/package instead? -> $env:GITHUB_APM_PAT = "<read-PAT>"

# 1. Register the marketplace (clean alias; default alias = manifest name)
apm marketplace add yelghali/apm-marketplace --name yelghali-tools
apm marketplace browse yelghali-tools          # shows: team-toolkit

# 2. Install the package and deploy to GitHub Copilot
apm install team-toolkit@yelghali-tools --target copilot
```

A teammate cloning this repo only needs `apm install` — the dependency is pinned
to `yelghali/apm-marketplace#v1.0.0` in [apm.yml](apm.yml) and
[apm.lock.yaml](apm.lock.yaml), so the marketplace does not need to be registered
for the restore.

## Use it in GitHub Copilot

Open this repo in VS Code, then:

- *"draft a PR description for my staged changes"* — the `pr-description` skill
  auto-activates.
- `@code-reviewer review my changes` — runs the code-review agent.
- The `commit-style` instruction applies automatically to every file.

Full walkthrough, update flow, and the **GitLab** variant:
[apm-marketplace/POC.md](https://github.com/yelghali/apm-marketplace/blob/main/POC.md).
