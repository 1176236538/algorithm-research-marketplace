# Algorithm Research Marketplace

A small Claude Code plugin marketplace for algorithm research, statistical modeling,
time-series analysis, anomaly detection and experiment review.

## Included plugins

| Plugin | Purpose | Upstream |
|---|---|---|
| `aeon` | Time-series ML, segmentation and anomaly-detection workflows | [K-Dense scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `statsmodels` | Statistical modeling, regression and time-series diagnostics | [K-Dense scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `scikit-learn` | ML workflows, validation and model evaluation | [K-Dense scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `statistical-analysis` | Statistical tests, inference and interpretation | [K-Dense scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `exploratory-data-analysis` | Data exploration and data-quality analysis | [K-Dense scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `scientific-critical-thinking` | Critical review of assumptions and experimental design | [K-Dense scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `scientific-brainstorming` | Research hypotheses and candidate approaches | [K-Dense scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `experiment-audit` | Experiment integrity and evaluation audit | [ARIS](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) |
| `result-to-claim` | Evidence-to-claim assessment | [ARIS](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) |

Each item is a separate plugin, so it can be installed or uninstalled independently.
The marketplace does not copy or repackage upstream skill contents; it points to the
upstream `skills/` directories using Claude Code's `git-subdir` plugin source.

## Install in Claude Code

1. Push this repository to a GitHub repository that you control.
2. In Claude Code, run:

   ```text
   /plugin marketplace add YOUR_GITHUB_USERNAME/algorithm-research-marketplace
   ```

3. Open `/plugin`, switch to **Discover**, and install the skills you want.

You can also install one plugin by name:

```text
/plugin install aeon@algorithm-research
/plugin install statsmodels@algorithm-research
/plugin install scikit-learn@algorithm-research
```

The marketplace name is `algorithm-research`, as declared in
`.claude-plugin/marketplace.json`.

## Manage plugins

- Open `/plugin` and use **Installed** to disable or uninstall individual plugins.
- To install more later, return to **Discover**.
- If you update this marketplace repository, refresh the marketplace from Claude Code's
  plugin UI or use the marketplace update command supported by your installed version.

## Important notes

### Skills are not Python packages

Installing a Claude Code plugin installs the skill instructions, not the corresponding
Python package. Install Python libraries separately in the correct project environment.
For example:

```bash
python -m pip install aeon statsmodels scikit-learn
```

Do not blindly upgrade dependencies in an existing production or research environment.
Check your Python version and current package versions first.

### External reviewer dependencies

The ARIS `experiment-audit` and `result-to-claim` skills may expect external reviewer
tools or MCP integrations (for example, a Codex-based reviewer). Installing the skill
does not automatically configure those external services. Review each upstream skill's
`SKILL.md` and setup instructions before relying on those workflows.

### Upstream changes

The entries track the upstream `main` branches. Upstream skill changes may therefore
change what Claude Code installs after a marketplace refresh. For reproducible use,
replace `ref: main` in `marketplace.json` with a reviewed tag or commit SHA.

### Trust and licensing

These are third-party skills maintained by their respective upstream authors. Read
their instructions before use, especially if they ask to run shell commands, install
packages, access files or connect external services. This marketplace does not change
their licenses. Check each upstream repository's license and attribution requirements
before redistributing any copied skill files.

## Validate

With a recent Claude Code CLI, run the plugin validation command from the repository
root if it is available:

```bash
claude plugin validate .
```

The marketplace manifest is JSON and should remain at:

```text
.claude-plugin/marketplace.json
```
