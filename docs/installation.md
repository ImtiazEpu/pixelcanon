# Installation guide

There are two ways to install PixelCanon in Claude Code. Use one of them, not both.

| | Plugin marketplace | Manual install |
|---|---|---|
| Best for | Most people | Editing the rules, or committing them to a project |
| Installs with | Two commands in Claude Code | Git clone and copy |
| Updates with | Two commands | Pull and copy again |
| Commands | `/pixelcanon:audit`, `:design`, `:review`, `:restyle` | `/pixelcanon audit`, `design`, `review`, `restyle` |

You need [Claude Code](https://code.claude.com/docs/en/overview). Both options also need Git. The skill is plain Markdown and runs no scripts.

## Option 1: Plugin marketplace

Inside Claude Code:

1. Add this repository as a marketplace:

   ```text
   /plugin marketplace add imtiazepu/pixelcanon
   ```

2. Install the plugin:

   ```text
   /plugin install pixelcanon@pixelcanon
   ```

3. Load it with `/reload-plugins`, or start a new session.

With Claude Code 2.1.275 or later, you can do steps 1 and 2 together:

```text
/plugin install pixelcanon --marketplace imtiazepu/pixelcanon
```

The same works from your terminal:

```bash
claude plugin marketplace add imtiazepu/pixelcanon
claude plugin install pixelcanon@pixelcanon
```

To install it only for the current project and share it through the project's settings, add `--scope project` to the terminal install command.

## Option 2: Manual install

### Global

Available in all your projects. On macOS, Linux, WSL or Git Bash:

```bash
git clone https://github.com/imtiazepu/pixelcanon.git
mkdir -p ~/.claude/skills
cp -r pixelcanon/skills/pixelcanon ~/.claude/skills/
```

On Windows PowerShell:

```powershell
git clone https://github.com/imtiazepu/pixelcanon.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse pixelcanon\skills\pixelcanon "$HOME\.claude\skills\"
```

### Project

Available in one project. Run this from the project root:

```bash
git clone https://github.com/imtiazepu/pixelcanon.git /tmp/pixelcanon
mkdir -p .claude/skills
cp -r /tmp/pixelcanon/skills/pixelcanon .claude/skills/
```

To share it with your team, commit the folder:

```bash
git add .claude/skills/pixelcanon
git commit -m "Add PixelCanon skill"
```

If the skill is in both places, Claude Code uses the global copy.

### Without Git

On the repository page, select **Code**, then **Download ZIP**. Unzip it, and copy the `skills/pixelcanon` folder into `~/.claude/skills/` or your project's `.claude/skills/`.

`SKILL.md` must end up at `skills/pixelcanon/SKILL.md` inside the `.claude` folder, not one level deeper.

## Claude app

1. Download the ZIP from the repository page and unzip it.
2. Zip the `skills/pixelcanon` folder by itself, so that `pixelcanon` is the top-level folder in the new ZIP.
3. Upload it by following [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

Uploading needs code execution turned on. On a work account, an owner may control it.

## Check that it works

Run `/skills` in Claude Code, and check that `pixelcanon` is listed. Then try:

```text
Use the pixelcanon skill: what are the card, menu and dialog shadow values?
```

Claude should answer `0 4px 8px`, `0 12px 24px` and `0 24px 48px`.

## Update

**Plugin marketplace:**

```bash
claude plugin marketplace update pixelcanon
claude plugin update pixelcanon@pixelcanon
```

Restart Claude Code to use the new version.

**Manual install.** Run this from the folder that holds your clone:

```bash
git -C pixelcanon pull
rm -rf ~/.claude/skills/pixelcanon
cp -r pixelcanon/skills/pixelcanon ~/.claude/skills/
```

This replaces any edits you made to the installed copy. See the [changelog](../CHANGELOG.md) for what changed.

## Uninstall

**Plugin marketplace:**

```bash
claude plugin uninstall pixelcanon@pixelcanon
claude plugin marketplace remove pixelcanon
```

**Manual install:**

```bash
rm -rf ~/.claude/skills/pixelcanon   # global
rm -rf .claude/skills/pixelcanon     # project
```

## Troubleshooting

| Problem | Try |
|---|---|
| `/plugin` isn't recognized | Update Claude Code |
| Plugin installed, but the skill is missing | Run `/reload-plugins`, or start a new session |
| Manual install isn't in `/skills` | Check the path to `SKILL.md`, then run `/reload-skills` |
| The skill is listed twice | You used both options. Remove one |
| `/pixelcanon` isn't found | With the plugin, the command is `/pixelcanon:pixelcanon` |
| It's listed, but Claude doesn't use it | Call it directly, or mention UI, layout or design in your request |

Still stuck? [Open an issue](https://github.com/imtiazepu/pixelcanon/issues) with your operating system and the output of `claude --version`.
