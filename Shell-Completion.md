# Shell Completion

Rune provides tab completion for Bash, Zsh, and Fish.

## Setup

### Zsh

Add to your `~/.zshrc`:

```bash
source <(rune completion zsh)
```

### Bash

Add to your `~/.bashrc`:

```bash
source <(rune completion bash)
```

### Fish

Add to your `~/.config/fish/config.fish`:

```fish
rune completion fish | source
```

## What Gets Completed

| Input | Completion |
| :--- | :--- |
| `rune bu<TAB>` | `build` |
| `rune d<TAB>` | `db` |
| `rune build --<TAB>` | `--race` |
| `rune in<TAB>` | `info`, `warn`, `done`, `error`, `help`, `list` |
| `rune --<TAB>` | `--dry-run`, `--help`, `--yes`, etc. |
