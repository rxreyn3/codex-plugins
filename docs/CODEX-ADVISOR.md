# Codex Advisor

The standalone plugin at `plugins/codex-advisor/` packages the `$codex-advisor` skill. It prefers `gpt-6.3-astra` and inherits the parent model when the host requires inheritance. It selects medium effort for focused questions, high for substantive decisions and extra high for exceptional risks. Consultation depends on the question. The main agent can request independent scrutiny even when it uses the same model.

The idea was inspired by [RPIV Advisor](https://github.com/juicesharp/rpiv-mono/tree/main/packages/rpiv-advisor), which uses a Pi tool. This Codex implementation uses original instructions and native subagent dispatch.

## Install from the public marketplace

```bash
codex plugin marketplace add rxreyn3/codex-plugins --ref main
codex plugin add codex-advisor@ryan-codex
```

After a new release, refresh and reinstall with `codex plugin marketplace upgrade ryan-codex` followed by `codex plugin add codex-advisor@ryan-codex`. Start a fresh Codex task to load the skill.

## Optional local development install

From the repository root, run `node scripts/install-dev.mjs codex-advisor`. This installs and verifies a versioned copy in `ryan-codex-dev` and preserves other development plugins. Disable any previous personal marketplace copy to avoid duplicate skills. Start a fresh chat to load the selected version.

To switch back to an installed public copy, run `node scripts/install-dev.mjs codex-advisor --release`.

For general proactive use, add the [standing guidance from the README](../README.md#encourage-proactive-use) to your global Codex instructions after installation. It encourages consultation when useful while preserving the skill’s eligibility rules and the main agent’s ownership.

To choose a different advisor, update the model and effort in the source skill and reinstall, or give higher-priority instructions. If the configured settings are unavailable or the host reports a mismatch, the skill reports a dispatch error.
