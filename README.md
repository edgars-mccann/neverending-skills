# Neverending Codex skills

## Ask Codex to install

Paste this into a new Codex chat:

```text
Set up both Neverending skills from https://github.com/edgars-mccann/neverending-skills. Download and extract neverending-codex-skills.zip into a new project folder, keep .agents/skills, brand, and ui together, and verify both SKILL.md files and layout catalogs are present. If GitHub access is unavailable, ask me to attach the ZIP. Tell me which folder to open in Codex.
```

GitHub repository access is required. If Codex cannot access the private repository, download the ZIP while signed in to GitHub and attach it to the chat.

## Set up with Git

With GitHub authentication already configured, run this in a new location on macOS, Linux, or Git Bash:

```sh
git clone https://github.com/edgars-mccann/neverending-skills.git && unzip neverending-skills/neverending-codex-skills.zip -d neverending-skills/brand-kit
```

Open the extracted project folder in Codex and start a new chat. Run `$neverending-social` for social posts or `$neverending-presentation` for decks. Figma access is needed to inspect live templates. Install the licensed desktop brand fonts separately for editable decks.
