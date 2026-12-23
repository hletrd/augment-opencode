# Set up augment-opencode with a coding agent

```sh
claude "Set up https://github.com/hletrd/augment-opencode by following its docs/agent-quickstart.md"
```

Start it in an empty folder. Codex and other coding agents take the same text.

## For the agent

- Check that `git`, `node` (24 or newer) and `opencode` exist. If something is missing, tell the user and ask before you install it.
- `auggie login` opens the browser. The user logs in; do not ask for a password or token. Never print `~/.augment/session.json` or `~/.local/share/opencode/auth.json`.
- `setup.sh` changes `~/.config/opencode/opencode.json` and `~/.local/share/opencode/auth.json`. Tell the user first. It backs up an existing `opencode.json`, but not `auth.json`, so copy that one yourself if it exists.
- OpenCode loads the plugin from the clone. Ask the user where the clone may stay.
- Follow [Steps](#steps) and stop there. The setup has worked when its output contains these lines (the second one says `✓ Auth already configured` if there was an entry before):

  ```text
  ✓ Plugin built
  ✓ Auth configured
  Setup Complete!
  ```

- Show the user the real output, say whether it matches, and list what you installed and where.

## What to ask for next

- "Use Claude Sonnet 4.5 by default." The model names are in the [README](../README.md#available-models).
- "Start the standalone server for my other tools." The steps are in the [README](../README.md#advanced-standalone-server).
- "Remove the plugin." The agent takes its folder out of `plugin` in `opencode.json` and the `augment` entry out of `auth.json`.

## Steps

```bash
npm install -g @augmentcode/auggie
auggie login
git clone https://github.com/hletrd/augment-opencode.git
cd augment-opencode
./setup.sh
```

Then the user starts `opencode` and sends a message to a model whose name starts with `augment/`. There is no npm package of this plugin, so do not put the name `opencode-augment-auth` into `opencode.json`.
