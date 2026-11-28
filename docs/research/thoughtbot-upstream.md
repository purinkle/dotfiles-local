# What thoughtbot merges upstream

Research for #207, part of map #205. Checked on 2026-11-28 with `gh pr
list` and `gh pr view` against `thoughtbot/laptop` and
`thoughtbot/dotfiles` (the most recent 120 merged PRs and 300 closed PRs
on each), plus the READMEs in the local mirrors. Neither repository has a
`CONTRIBUTING.md`. The only written contribution rule is the laptop PR
template: update `CHANGELOG`, and `README.md` if needed.

## The answer

thoughtbot merges a default when it is **already what most of the team
uses**, it is **generic** (anyone outside thoughtbot could use it), and it
**costs nobody else anything** (no new dependency, no slower start, no
broken muscle memory). Fixes to something the setup already promises are
merged almost without discussion. Taste, one person's habits, and
"tools we hope people will use" are sent to `*.local`.

The two repositories draw the line in different places:

- **laptop installs system dependencies, not taste.** It does not change
  macOS settings and does not add handy CLI tools for their own sake.
- **dotfiles configures the tools thoughtbot people use every day.** A
  setting goes in only when the team broadly shares it.

## The test: would thoughtbot merge this as a default?

Answer each question. One "no" sends the change to a `*.local` file.

1. **Does it fix something the setup already promises?** A broken
   install, a deprecation, a missing dependency the other repo expects.
   If yes, send it upstream now. The rest of the test does not apply.
2. **Do most thoughtbot developers already use it?** Not "should use",
   not "I use it". If the honest answer is "some of us", it stays local.
3. **Is it generic?** Nothing named after a client, a company service or
   one person's folders.
4. **Does it cost the people who do not want it nothing?** No new
   external dependency, no slower startup, no rebinding of a key someone
   relies on, no change to macOS system settings.
5. **Is it in the right repo?** laptop: a compiler, package manager,
   language runtime or version manager, database or large system
   dependency, usable without manual steps afterwards. dotfiles:
   configuration for a tool laptop already installs.
6. **If it replaces a tool, has the team already moved?** Replacements
   land after the old tool is dead or the team has switched, and ideally
   keep a fallback for the old one.

## Evidence

### Fixes to existing promises are merged quickly

- laptop #669 "Fix asdf issue on clean installs", #671 "Use updated
  Bundler config subcommand syntax", #665 parity install broken in
  Homebrew, #654 removed the deprecated `homebrew/services` tap, #670
  "Remove cruft" (old workarounds).
- laptop #658 added `fzf` because dotfiles already configured it and
  laptop did not install it ("a dependency gap"). Maintainer `cpytel`
  only asked for a README line.
- dotfiles #786 `b` alias to `bundle install` (Bundler deprecation),
  #789 `clear-port` with several PIDs, #782 Homebrew location on Intel,
  #758 asdf v0.16 path.

### "Tools we are using, not tools we hope to use"

- laptop #411, install Docker. `jferris`: "We're designing it for
  ourselves, so we should install anything we want to use ... I think it
  makes sense to have the laptop script install tools that we are using,
  rather than tools that we're hoping to use." Closed in favour of #450,
  which only documents Docker as a `laptop.local` example.
- dotfiles #614, `cd` aliases. `composerinteralia`: "These dotfiles are
  based on what many of us use here at thoughtbot. Since we aren't using
  these `cd` aliases, I am going to close this."
- dotfiles #439, replace `g` with gitsh. Closed because "there are
  enough folks who are very heavily leaning on `g`."

### laptop is system setup, not taste

- laptop #340, install `tree`. `croaky`: "Laptop should be responsible
  for setting up the compilers, system package manager, programming
  language version managers & installers, large system dependencies such
  as Postgres, and any critical config for those tools that is often
  overlooked." `tree` went into the README as a `laptop.local` example
  (#342). #341 removed Parity, Suspenders and Rails on the same grounds.
- laptop #228, map Caps Lock to Control, and #229, fastest key repeat.
  `jferris`: "it seems a little weird to remap a users' system keyboard
  while installing development tools ... Changing the system settings in
  subtle ways feels like it crosses the line." Both closed; `croaky`
  pointed to `~/.laptop.local`.
- laptop #372, install GPG. Closed because the user would still need
  many manual steps: "if the user has to take 10 steps to do thing X
  anyway, what is the value in laptop doing the brew install x step for
  them?"
- laptop #435, generate an SSH key. Closed: "Nice to have, not a need."
- laptop #661 (Rob), upgrade everything in Homebrew. `cpytel`: "I
  wouldn't want to run this script and have it update everything on my
  system installed via homebrew." The script should touch only what it
  installed.
- laptop #662 (Rob), a `client.local` tier. `cpytel`: client concerns
  belong in each project's own setup script, and `.laptop.local` already
  does the job.
- laptop #519, Linux support. `derekprior`: nobody would maintain it;
  "makes the most sense to maintain as a fork."

### dotfiles: no taste where the team is split

- dotfiles #508, git status in the prompt: "works better as an opt-in
  rather than a global default."
- dotfiles #474, `hub` in `g`: "enough split ... that this makes sense
  to maintain as a personal customization."
- dotfiles #410 persistent undo and #490 swap files: closed on
  difference of opinion; "fairly easy for users to override ... in their
  `vimrc.local`."
- dotfiles #565, rebind Ctrl-N: closed after `mike-burns` objected on
  muscle memory.
- dotfiles #734 and #735 (Rob), Downloads and Desktop aliases.
  `mikegee`: "more like personal preference that belongs in your
  `.aliases.local`." #729 and #614 were dropped because `setopt autocd`
  already does it.
- dotfiles #763, a personal keymap. Rob, as reviewer, redirected it to
  `vimrc.local`.

### dotfiles: no extra weight for everyone

- dotfiles #559, CtrlP to FZF (2017). `geoffharcourt`: "I'm reluctant
  to force another dependency on users." Closed.
- dotfiles #503, `editorconfig-vim`: "expanded my Vim startup time by
  40% ... better fit as an opt-in."
- dotfiles #485, vim-polyglot: "our current approach is to consider
  individual packages carefully before putting them into everyone's
  coding environment."
- dotfiles #700, bash shebangs: `mike-burns`: "I don't have GNU Bash
  installed on most of my computers." The scripts stay POSIX `sh`.
- dotfiles #415, a tbot.io Trello helper: "our dotfiles have always been
  things anyone could use." Too thoughtbot-specific.

### Replacements land once the team has moved

- dotfiles #636, CtrlP to FZF (2019), merged two years after #559 was
  turned down, because people kept migrating colleagues by hand.
- laptop #576, hub to GitHub CLI: held open until `gh` left beta.
- laptop #502 and dotfiles #534, asdf for every language. `derekprior`
  turned down nvm (#456) and pyenv (#472) because one version manager
  beats one per language.
- dotfiles #535, Syntastic to ALE; laptop #649 the same.
- dotfiles #762 (Rob), ripgrep with an `ag` fallback, because `ag` is
  unmaintained.

### Small, harmless additions do get in

- dotfiles #431 `git pf`: "as this doesn't impact anyone's existing git
  operations and just layers on top, I think this is safe."
- dotfiles #632 tmux split keys: merged once another reviewer said many
  thoughtbot people already used them and the keys were unbound.
- dotfiles #768 zsh history settings and #773 a default Vim
  `colorscheme` were merged.

## What this means for map #205

- No PR proposes mise, Neovim as the editor, Starship (laptop #648 was
  closed by its own author with no discussion), Ghostty or any macOS
  `defaults write`. There is no precedent either way for the big swaps.
- By questions 2 and 6, swapping asdf, Vim, tmux or the terminal is not
  a default until thoughtbot has broadly moved. Those slices start in
  `*.local`, and can be proposed later with evidence of team adoption.
- By #228 and #229, macOS settings, tiling, launchers and keyboard
  remaps never go into laptop. They live here for good.
- Small CLI tools fail #340 unless dotfiles already depends on them
  (the `fzf` route in #658).
- Upstream is realistic for fixes and for tidying what exists, such as
  a deprecated install or a missing dependency.

## Things worth knowing

- Rob is now a reviewer and merger on both repositories (dotfiles #763,
  #768, #789). Merged PRs by him prove access, not team agreement.
- laptop is quiet: 17 merged PRs since the start of 2024, several of
  them bot README updates. `cpytel` does most of the merging and tests
  on a fresh macOS install first (#670).
- Several closed PRs are personal forks opened against upstream by
  mistake and closed by their own authors (laptop #664, #667, #668,
  dotfiles #769, #797). They are not rejections.
