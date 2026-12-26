# Install

```bash
git clone git@github.com:TheGodZeno/dotfiles.git ~/dotfiles
cd ~/dotfiles
./scripts/bootstrap
```

What bootstrap does:

```text
install OS packages
install mise and starship if missing
prepare tmux TPM
prepare local Git config files
stow dotfiles into $HOME
select default Starship theme
run mise install
```

Useful commands:

```bash
./scripts/bootstrap --no-tools     # relink dotfiles only
./scripts/bootstrap-tools          # install system tools + mise/starship
./scripts/bootstrap-git            # create local Git identity files
./scripts/doctor                   # check setup
```

mise wrappers from repo root:

```bash
mise run bootstrap
mise run bootstrap:no-tools
mise run doctor
mise run tools:install
```

After bootstrap, helper commands such as `~/.local/bin/starship-theme` and `~/.local/bin/kubectl-krew` should exist. If only the theme command is missing, relink the Starship package:

```bash
stow -R -t "$HOME" starship
```

If only the `kubectl-krew` wrapper is missing, relink the mise package:

```bash
stow -R -t "$HOME" mise
```

## Optional AI setup

The `ai/` submodule pins a commit of [ai-config](https://github.com/TheGodZeno/ai-config).
You need SSH access to that repository and Python 3.11+ for its tools.
From a fresh dotfiles clone, run these commands in Linux or WSL.

```bash
cd ~/dotfiles
git submodule update --init -- ai
./ai/scripts/bootstrap --check
./ai/bin/codex-skills list
```

Open `ai/README.md` in the initialized checkout for CLI installation,
optional Codex defaults and local skill sets. The 20 community skills
in `ai/docs/skills.md` are separate downloads. The dotfiles bootstrap and
doctor skip the submodule.

### Update an existing checkout

After pulling dotfiles, run `git submodule update --init -- ai` to check out
the pinned AI revision. Save any work in `ai/` first. Git may leave the
submodule on a detached HEAD, which is normal when using a pinned revision.

### Publish changes to both repositories

Before editing, run `git -C ai status -sb` and switch to a working branch
inside `ai/` if necessary. Commit and push the AI changes there first. Then
record the updated commit in dotfiles. For example, from `~/dotfiles` after
editing the AI guides on `main`, run the following.

```bash
git -C ai add README.md docs/skills.md
git -C ai diff --cached --stat
git -C ai commit -m "docs: update AI setup and skill commands"
git -C ai push origin main
git add ai
git diff --cached --submodule=short
git commit -m "chore: update ai-config submodule"
git push origin main
```

The parent stores the AI commit ID. A change inside `ai/` must be committed
there before `git add ai` can record a new revision.
