# agent-skills

Reusable agent skills that can be installed across repositories and machines.

An **Agent Plugin** is a self-contained directory with a manifest and optional components, as defined by the [Agent Plugins specification](https://agent-plugins.org/specification).

This repository is also an Agent Plugin named `rukasakurai-agent-skills`: its root [`plugin.json`](plugin.json) exposes every skill under `skills/` as one plugin that you can turn on or off together.

## Skills

| Skill | Description |
| --- | --- |
| [`authoring-agent-skills`](skills/authoring-agent-skills/SKILL.md) | Create, update, or retire an Agent Skill so its description reliably triggers and its body stays lean — covering common mistakes, when to read the official docs, and the skill lifecycle. |
| [`draft-github-issue`](skills/draft-github-issue/SKILL.md) | Turn a discussion or code analysis into a lean, problem-focused GitHub issue and file it with the `gh` CLI. |
| [`microsoft-foundry-resources`](skills/microsoft-foundry-resources/SKILL.md) | Choose the correct Azure ARM resource provider and `kind` for Microsoft Foundry (formerly Azure AI Foundry) and Azure Machine Learning, across the modern Foundry resource and hub-based (classic) architectures. |
| [`latest-stable-version`](skills/latest-stable-version/SKILL.md) | Verify and select the latest stable (non-preview) release before pinning or bumping a dependency version — ARM/Bicep API versions, NuGet, npm, PyPI, Go modules, or container images. |
| [`microsoft-product-updates`](skills/microsoft-product-updates/SKILL.md) | Fetch and interpret recent Microsoft product updates (Azure and GitHub) from their authoritative change feeds, reading lifecycle signals (GA, preview, retirement) consistently to spot what recently changed for a product. |
| [`session-wrap-up`](skills/session-wrap-up/SKILL.md) | Review knowledge and files worth keeping mid-session, or check whether a session and its descendants are ready for manual deletion or archival. |

## Install

Install one or all skills with the [`gh skill`](https://cli.github.com/manual/gh_skill_install)
command (requires GitHub CLI v2.90.0+):

```sh
# Install one skill into the current repository (project scope)
gh skill install rukasakurai/agent-skills draft-github-issue

# Install one skill for use everywhere (user scope)
gh skill install rukasakurai/agent-skills draft-github-issue --scope user

# Install all skills into the current repository (project scope)
gh skill install rukasakurai/agent-skills --all

# Install all skills for use everywhere (user scope)
gh skill install rukasakurai/agent-skills --all --scope user
```

By default skills install for GitHub Copilot. Use `--agent` to target another
agent (for example `--agent claude-code`), and `--pin <tag-or-sha>` to lock to a
specific version.

### GitHub Copilot app

Use these skills in the GitHub Copilot app in one of two ways. Choose one route
to avoid duplicate skills.

**As a plugin (one switch for all skills).** In the app, open **Customize**,
select the marketplace settings control next to the marketplace dropdown, and
add `rukasakurai/agent-skills`. Then find **rukasakurai-agent-skills** on **Browse**, click
**Install**, and turn it on or off under **Installed**. The Copilot CLI
equivalent:

```sh
copilot plugin marketplace add rukasakurai/agent-skills
copilot plugin install rukasakurai-agent-skills@rukasakurai-agent-skills
```

**As individual skills (a switch per skill).** Run one of the `gh skill install`
commands above in a terminal: for project scope, run it from the repository
where you want to use the skill; for user scope, add `--scope user`. The app
picks up skills installed for GitHub Copilot automatically. Open **Customize**
and select **Skills**. If you're on **Installed** and the search filter says
**Plugins**, switch it to **Skills**.

See [Adding agent skills](https://docs.github.com/en/copilot/how-tos/github-copilot-app/customize-github-copilot-app#adding-agent-skills)
and [Adding plugins](https://docs.github.com/en/copilot/how-tos/github-copilot-app/customize-github-copilot-app#adding-plugins).

## Update

Installed skills carry source metadata, so [`gh skill update`](https://cli.github.com/manual/gh_skill_update)
can detect and apply upstream changes:

```sh
# Check for updates interactively
gh skill update

# Update a specific skill
gh skill update draft-github-issue

# Update everything without prompting
gh skill update --all

# Preview available updates without changing files
gh skill update --dry-run
```

### Update the plugin

An installed plugin is a copy, so changes to this repository reach you only when
you update it.

**In the GitHub Copilot app.** Open **Customize**, then **Installed**. Open the
**⋯** menu next to `rukasakurai-agent-skills` (or right-click it) and choose
**Update**. New chats use the updated skills. The **Update** button in the
**Plugins** section header updates every installed plugin, not just this one.
The app doesn't update plugins on its own unless you turn on **Automatic
updates**, which is off by default and appears in the menu next to that
**Update** button.

**In a terminal.**

```sh
copilot plugin update rukasakurai-agent-skills@rukasakurai-agent-skills
```

When releasing plugin changes, bump `version` in `plugin.json` and the
matching plugin entry in `.github/plugin/marketplace.json` together.
While on `0.x`, bump the patch version for fixes and the minor version
for new skills or breaking changes. Skip README-only changes.

## Layout

Each skill lives in its own folder under `skills/<skill-name>/` with a
`SKILL.md` whose `name` matches the folder name. This follows the
[Agent Skills specification](https://agentskills.io) `skills/*/SKILL.md`
discovery convention, so a default `gh skill install` works without extra flags.

The same layout makes the repository root an Agent Plugin: `plugin.json`
declares the [Agent Plugins 1.0](https://agent-plugins.org/specification)
manifest, and `.github/plugin/marketplace.json` lists it so Copilot clients can
add this repository as a marketplace.

Keep each `SKILL.md` frontmatter to fields defined by the Agent Skills
specification (`name`, `description`, `license`, `compatibility`, `metadata`,
`allowed-tools`). Agent Plugins clients skip skills that have other fields, such
as `argument-hint`, so such a skill would be missing from the plugin.