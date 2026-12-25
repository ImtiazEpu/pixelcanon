# Installation guide

Choose where the skill should be available:

| Scope | Location | Use when |
|---|---|---|
| Personal | `~/.claude/skills/pixelcanon` | You want it in all your projects on this computer |
| Project | `.claude/skills/pixelcanon` | You want it in one repository, or shared with your team |
| Claude app | Uploaded to your account | You use Claude on the web, desktop or mobile |

## Requirements

- [Claude Code](https://code.claude.com/docs/en/overview) for the personal and project options
- Git, or the ZIP download below
- No other dependencies. The skill is plain Markdown and runs no scripts.

## Personal install

macOS, Linux, WSL or Git Bash:

```bash
git clone https://github.com/ImtiazEpu/pixelcanon.git ~/.claude/skills/pixelcanon
```

Windows PowerShell:

```powershell
git clone https://github.com/ImtiazEpu/pixelcanon.git "$HOME\.claude\skills\pixelcanon"
```

## Project install

Run these from the root of your project.

**Only for you.** Clone it, and keep it out of the project's commits:

```bash
git clone https://github.com/ImtiazEpu/pixelcanon.git .claude/skills/pixelcanon
echo ".claude/skills/pixelcanon/" >> .git/info/exclude
```

**Shared with your team.** Add it as a submodule, so everyone uses the same version:

```bash
git submodule add https://github.com/ImtiazEpu/pixelcanon.git .claude/skills/pixelcanon
git commit -m "Add pixelcanon skill"
```

Teammates then run this after they pull:

```bash
git submodule update --init
```

If the skill is installed in both places, Claude Code uses the personal copy.

## Install without Git

1. On the repository page, select **Code**, then **Download ZIP**.
2. Unzip it, and rename the folder from `pixelcanon-main` to `pixelcanon`.
3. Move the folder into `~/.claude/skills/`.

`SKILL.md` must end up at `~/.claude/skills/pixelcanon/SKILL.md`, not one folder deeper.

## Claude app

1. Download the ZIP, unzip it and rename the folder to `pixelcanon`.
2. Zip that folder again, so that `pixelcanon` is the top-level folder in the ZIP.
3. Upload it by following [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

Uploading needs code execution turned on. On a work account, an owner may control it.

## Check that it works

1. In Claude Code, run `/skills`. `pixelcanon` should be in the list.
2. Run a quick test:

   ```text
   /pixelcanon what are the card, menu and dialog shadow values?
   ```

   Claude should answer `0 4px 8px`, `0 12px 24px` and `0 24px 48px`.

## Update

```bash
# Personal
git -C ~/.claude/skills/pixelcanon pull

# Project submodule
git submodule update --remote .claude/skills/pixelcanon
git commit -am "Update pixelcanon skill"
```

See the [changelog](../CHANGELOG.md) for what changed. If you used the ZIP, download it again and replace the folder.

## Uninstall

```bash
# Personal
rm -rf ~/.claude/skills/pixelcanon

# Project submodule
git submodule deinit -f .claude/skills/pixelcanon
git rm -f .claude/skills/pixelcanon
```

## Troubleshooting

| Problem | Try |
|---|---|
| The skill isn't in `/skills` | Check the path to `SKILL.md`, then run `/reload-skills` |
| It's listed, but Claude doesn't use it | Call it with `/pixelcanon`, or mention UI, layout or design in your request |
| `destination path already exists` when cloning | It's already installed. Use the update command instead |
| Your project copy is ignored | Remove the personal copy, which takes priority |
| The submodule folder is empty | Run `git submodule update --init` |

Still stuck? [Open an issue](https://github.com/ImtiazEpu/pixelcanon/issues) with your operating system and the output of `claude --version`.
