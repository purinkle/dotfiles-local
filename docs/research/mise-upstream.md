# Would thoughtbot take mise?

Research for #208, part of map #205. Checked on 2026-11-28.

## Answer

No one has proposed swapping asdf for mise in `thoughtbot/laptop` or
`thoughtbot/dotfiles`. No one has discussed it or turned it down either.
mise comes up in one place across both repos: Rob's own aside in
thoughtbot/laptop#662, where he gives "Someone may want to install `mise`
instead of `asdf`" as an example of what `.laptop.local` is for. No one
replied to that line. The maintainer's reply to the PR as a whole treated
`.laptop.local` as the right home for personal choices.

So there is no ruling to lean on. What the record does show:

- asdf has been the default since 2017. thoughtbot/laptop#502 and
  thoughtbot/dotfiles#534 adopted it so that one tool covers Ruby, Node
  and the rest. mise offers the same thing, so that reason does not
  favour either tool.
- Breaking upstream changes in asdf have cost these repos real
  maintenance. The 0.16 rewrite broke both:
  - thoughtbot/laptop#652, where cpytel was "skeptical that it is worth
    the effort to make the script run reliably on both versions"
  - thoughtbot/laptop#655
  - thoughtbot/laptop#669, merged 2026-08-12
  - thoughtbot/dotfiles#757 and #758
  - thoughtbot/dotfiles#774

  That history is the strongest argument a mise proposal could make, and
  also the strongest argument against one, because another migration
  costs the same again.
- The maintainer pushes back on scope (laptop#662): "client specific
  concerns are better handled at the project level". A swap for the
  whole company would need an argument that applies to everyone, not
  one person's taste.

Verdict for the map: **unknown, never asked.** An upstream PR is the only
way to find out. It would be a clean swap across both repos, and every
existing `.tool-versions` would keep working, which helps its chances.
Until then, the "would thoughtbot merge this as a default?" test has no
evidence for yes. The cautious path is to run mise from `laptop.local`
and `zshrc.local` here first. Then open an issue on `thoughtbot/laptop`
before writing the PR, which matches how #662 was handled.

## How this was searched

- `gh search issues --repo thoughtbot/{laptop,dotfiles} --include-prs`
  for `mise`, `rtx`, `asdf` and `version manager`. `rtx` (mise's old
  name) returned nothing. `mise` returned only laptop#662.
- Read every asdf thread from 2025 onwards in full, plus the two 2017
  adoption PRs.
- `grep` over the local mirrors, confirmed to sit at the same commit as
  `origin/main` (dotfiles `939a270`, laptop `6723ed1`).
- The dotfiles mirror has uncommitted changes. The one `mise` line in it
  (`git_template/hooks/prepare-commit-msg`) comes from a lefthook-generated
  hook. Upstream's copy does not have it (checked with `gh api .../contents`).

## What a switch would touch

### `thoughtbot/laptop`

- `mac` lines 158-204: the "Configuring asdf version manager" block. It
  includes `brew install asdf` / `brew upgrade asdf`, the shims `PATH`
  line written by `append_to_zshrc`, `add_or_update_asdf_plugin` for ruby
  and nodejs, and `install_asdf_language`, which finds the newest version
  by scraping `asdf list all` and then runs `asdf install` and
  `asdf set --home`. With mise all of that shrinks to roughly
  `brew install mise` and `mise use -g ruby@latest node@latest`. mise
  needs no plugin step for either language.
- `README.md` line 113, which lists asdf-vm among the installed tools.
- `CHANGELOG`, which their PR template asks for.

### `thoughtbot/dotfiles`

- `zshrc` line 43: `export PATH="${ASDF_DATA_DIR:-$HOME/.asdf}/shims:$PATH"`.
  This would become `eval "$(mise activate zsh)"`, the line mise's
  getting-started guide gives, or `mise activate zsh --shims` to keep
  the shim model.
- `zsh/configs/post/path.zsh` lines 4-9 source `asdf.sh`. asdf 0.16
  no longer ships that file (dotfiles#757), so these lines are already
  dead code on any current install. Removing them is a tidy-up worth
  doing whatever happens with mise.
- `asdfrc` (`legacy_version_file = yes`). mise does not read `.asdfrc`.
  The same behaviour comes from the `idiomatic_version_file_enable_tools`
  setting, which is off by default for Ruby.
- `README.md` line 231 ("Load the ASDF version manager") and
  `README-ES.md` line 220.

### `.tool-versions`

Nothing needs to change. "mise reads `.tool-versions` files and can run
asdf plugins" ([comparison to asdf][cmp]). Projects can keep the file,
and colleagues still on asdf are unaffected, as long as nobody adds
mise-only syntax such as `aqua:` backends to it. One caveat: tools listed
only in `.tool-versions` are not written to `mise.lock`, and `--locked`
does not check them ([cmp][cmp]).

The real compatibility gap is `.ruby-version` and `.nvmrc`. The thoughtbot
`asdfrc` turns these on for asdf. mise reads them only once enabled per
tool, e.g. `mise settings add idiomatic_version_file_enable_tools ruby`
([Ruby][ruby]). Omarchy sets exactly this
(`bin/omarchy-install-dev-env` line 58). Many thoughtbot Rails apps ship
`.ruby-version`, so a mise PR would need this setting, or Ruby versions
would silently stop matching.

mise keeps its own install directories and does not reuse `~/.asdf`
([cmp][cmp]). Every Ruby and Node would be reinstalled once.

## What mise gives that asdf does not

From mise's own docs, except where noted:

- **Precompiled Ruby.** On macOS arm64, mise installs prebuilt CRuby
  binaries and falls back to ruby-build only when no binary exists
  ([Ruby][ruby]). By contrast, "under the hood, asdf-ruby uses
  ruby-build to build and install Ruby" ([asdf-ruby][asdf-ruby]). On a
  fresh laptop this is the biggest win: no compile step on the common
  path.
- **No plugins for common tools.** Registry tools install without a
  plugin step. "An asdf plugin is a shell script that runs on your
  machine whenever you install a tool", while mise's built-in backends
  can check checksums, cosign, SLSA or attestations ([cmp][cmp]).
- **PATH activation instead of per-call shims.** "asdf resolves a tool
  through a shim each time you call it." `mise activate` updates `PATH`
  at each prompt and on `cd`, and shims stay available for editors and
  GUI apps ([shims][shims]).
- **More than versions.** `[env]` per directory, tasks, and `mise exec`
  for scripts and CI ([shims][shims]). Omarchy uses `[env]` to put every
  project's `./bin` on `PATH` (`install/config/mise-work.sh`). That
  overlaps with the thoughtbot `.git/safe/../../bin` trick in `path.zsh`.
- **One command, `mise use`**, for project and global versions, in place
  of asdf 0.16's `asdf set`. Beware that `mise set` is unrelated: it sets
  environment variables ([cmp][cmp]).

Costs to name in any proposal: a second migration for every thoughtbot
laptop, reinstalling every runtime, the idiomatic-files setting, and
`~/.default-gems`. That file is deprecated in mise from 2026.11.0, and
mise stops reading it in 2027.11.0 ([Ruby][ruby]).

## How Omarchy uses it

mise is in the base package list (`install/omarchy-base.packages` line 83).
It is activated with `eval "$(mise activate bash)"` in `default/bash/init`,
and with `--shims` for the desktop session in `config/uwsm/env`.
`omarchy-install-dev-env` installs each language with `mise use --global
<lang>@latest` and sets `ruby.compile false` plus the Ruby idiomatic-file
setting. On macOS, the zsh equivalent is the `mise activate zsh` line above.

[cmp]: https://mise.jdx.dev/dev-tools/comparison-to-asdf.html
[ruby]: https://mise.jdx.dev/lang/ruby.html
[shims]: https://mise.jdx.dev/dev-tools/shims.html
[asdf-ruby]: https://github.com/asdf-vm/asdf-ruby
