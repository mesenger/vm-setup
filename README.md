# vm-setup

Personal dotfiles, managed with [chezmoi](https://www.chezmoi.io/), plus a
bootstrap script that takes a fresh machine to a working setup and can be run
repeatedly without changing anything the second time.

## New machine

Needs `git` and `curl` (on a bare VM: `sudo apt-get install -y git curl`).

```sh
git clone https://github.com/mesenger/vm-setup ~/dotfiles
~/dotfiles/bootstrap.sh
```

Git identity is set in `home/dot_gitconfig.tmpl`: a display name and your
GitHub noreply address (public by design, so it is safe in a public repo).
Nothing is prompted; edit that file to change it.

Options: `--dry-run` shows what would happen, `--skip-packages` applies only the
dotfiles (no root needed), `CHEZMOI_VERSION=v2.73.0` pins the chezmoi release.

## What it does

1. Detects `apt`, `dnf` or `brew` and installs whatever is **missing** from
   `packages/<manager>.txt` (checks first, so a satisfied run touches nothing,
   not even `apt-get update`).
2. Installs chezmoi to `~/.local/bin` if absent.
3. `chezmoi init --apply` from this checkout.

What it deliberately **does not** do:

- **Import GPG keys or initialise `pass`.** See [Secrets](#secrets).
- **`chsh` to fish.** bash stays the login shell; see [Shell](#shell).

## Making changes

The repo, not `$HOME`, is the source of truth. Commands below that start with
`git` or `pre-commit` are run from the checkout (`~/dotfiles`).

### Once per machine you commit from

Enable the hooks (`pre-commit` itself was installed by the bootstrap):

```sh
pre-commit install
```

The first commit afterwards is slow while pre-commit builds the hook
environments; later ones are fast.

Cloning needs no credentials, but pushing does. Use a separate SSH key per
machine:

```sh
ssh-keygen -t ed25519
cat ~/.ssh/id_ed25519.pub    # add under GitHub → Settings → SSH and GPG keys
git remote set-url origin git@github.com:mesenger/vm-setup.git
```

Avoid letting `gh auth login` configure git: it writes to `~/.gitconfig`, which
chezmoi manages.

### Add a bash alias

Aliases live in `home/dot_bash_aliases`, installed as `~/.bash_aliases`. The
default Ubuntu and Debian `.bashrc` already loads that file (Fedora and macOS do
not).

```sh
chezmoi edit --apply ~/.bash_aliases
```

Open a new bash shell, then [publish](#publish-then-update-other-machines).

### Add a fish function

One function per file. `funcsave` writes a function defined in your current
shell to `~/.config/fish/functions/`:

```sh
funcsave mkcd
chezmoi add ~/.config/fish/functions/mkcd.fish
```

Add your own functions one by one rather than the whole directory, which may
also hold files installed by plugins.

### Change a managed file

| File | How to change it |
|---|---|
| `.bash_aliases`, fish functions | Edit the live file, then `chezmoi re-add` |
| `config.fish`, `.gitconfig` (templates) | `chezmoi edit --apply <file>` |
| `.bashrc` block | Edit `home/modify_dot_bashrc`, then `chezmoi apply` |

- `re-add` skips templates, so live edits to `config.fish` or `.gitconfig` are
  not copied into the repo.
- **Never `chezmoi add ~/.bashrc`.** It replaces `modify_dot_bashrc` with a full
  copy of one machine's `.bashrc`.
- To stop managing a file but keep it on disk: `chezmoi forget <file>`. Copies
  already on other machines stay there.

### Add a package

Add a line to `packages/apt.txt` (and `dnf.txt` / `brew.txt` if wanted), then run
`./bootstrap.sh`.

### Publish, then update other machines

This repo is public: check for hostnames, IP addresses and tokens first.

```sh
git add home packages
git commit -m "Describe the change"
git push
```

On every other machine, to pull and apply:

```sh
chezmoi update
```

`chezmoi update` does not install packages. If the package lists changed, use
`git pull && ./bootstrap.sh` instead.

## Layout

```
bootstrap.sh              POSIX sh (fish isn't installed yet on a fresh box)
packages/{apt,dnf,brew}.txt
home/                     chezmoi source root (set by .chezmoiroot)
  .chezmoi.toml.tmpl        points chezmoi at this checkout
  dot_gitconfig.tmpl        identity + defaults; osxkeychain helper on macOS
  dot_bash_aliases          aliases, bash only
  dot_config/fish/          config.fish.tmpl, and functions/ once you add some
  modify_dot_bashrc         owns one marked block in ~/.bashrc, nothing else
tests/                    idempotency check (see below)
.github/workflows/ci.yml  lint + gitleaks + idempotency on every push
```

## Shell

`~/.bashrc` is not replaced. A marker-delimited block is appended (and replaced,
never duplicated, on re-apply) that sets `GPG_TTY` and starts fish for
interactive shells. Because bash remains the login shell, a broken fish cannot
lock you out.

- Need bash? Type `bash` inside fish; a bash started from fish is left alone.
- `~/.bash_aliases` applies to bash only. For fish, use a function, or add an
  `abbr` to `config.fish`.
- `DOTFILES_NO_FISH=1` in the environment skips the handoff. If a broken fish
  closes every new terminal, start `bash --norc`.

## Idempotency

The claim is: run the bootstrap twice and the second run changes nothing. It is
checked, not assumed. `tests/idempotency.sh` starts a clean container, creates
an unprivileged user with sudo, runs the bootstrap twice, and asserts that:

- every file under `$HOME` has identical content after run 2 (chezmoi's own
  state DB excluded);
- the installed package set is identical;
- run 2 never reached an install step;
- `chezmoi managed` lists the expected files, and `chezmoi diff` is empty and
  `chezmoi verify` passes;
- `.bashrc` contains exactly one managed block.

Run it locally (rootless podman is fine) or with docker:

```sh
tests/idempotency.sh              # ubuntu:24.04
tests/idempotency.sh ubuntu:26.04
```

CI runs the same script on Ubuntu 24.04 and 26.04 for every push. To check just
the dotfiles half without a container engine:

```sh
HOME=$(mktemp -d) BOOTSTRAP_ARGS=--skip-packages sh tests/assert.sh
```

Coverage: CI exercises the `apt` path. The `dnf` and `brew` paths are
implemented but not yet covered by CI.

## Secrets

This repo is public, so it contains no tokens, no private hostnames, and no real
email. [gitleaks](https://github.com/gitleaks/gitleaks) runs as a pre-commit hook
([enable it once per clone](#once-per-machine-you-commit-from)) and over full
history in CI. It catches secrets, not hostnames or IP addresses. Run every hook
on demand with `pre-commit run --all-files`.

Your GPG **private key never goes in any repo.** The bootstrap installs `gpg`
and `pass` and stops. Import is a deliberate manual step:

```sh
# on the machine that holds the key; move the file over a trusted channel
gpg --export-secret-keys --armor <key-id> > key.asc

# on the new machine
gpg --import key.asc && shred -u key.asc
gpg --edit-key <key-id> trust        # set trust to ultimate
```

The password store itself lives in a **separate private repo**: entry names are
metadata, even though the contents are encrypted. Clone the existing store, or
start a fresh one:

```sh
git clone <private-store-url> ~/.password-store   # existing store: no init needed
pass init <key-id>                                # brand-new store only
```
