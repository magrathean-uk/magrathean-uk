# Magrathean UK profile

This repository is the public profile of the `magrathean-uk` GitHub account. GitHub shows `README.md` at the top of the account page, so a commit on `main` is live at once. The page is the reader's route to the projects: a linked name and one plain line for each, with an icon in the grids. There is no application here, and nothing to build, install or run.

## Layout

| Path | What it is |
| --- | --- |
| `README.md` | The profile page, written by hand |
| `.github/icon.png` | The mark in the page header |
| `assets/icons/` | Product icons kept here. The page loads an icon from the product's own repository where there is one |
| Branch `graphs` | The two generated contribution graphs, shown at the end of the page, and a copy of `LICENSE`, which names their makers. The branch holds nothing else |
| `.github/workflows/profile-3d.yml` | Regenerates the graphs once a day and replaces the single commit on the branch `graphs` |
| `.github/*.md`, `.github/ISSUE_TEMPLATE/` | This repository's own community files, which replace the account-wide defaults |
| `LICENSE` | The proprietary licence of this repository |
| `.clean-development.json` | Development cache settings; it declares no build |

## Checks

There is no build, test suite, linter or preview server. Run these from the repository root in `bash` or `zsh`.

Whitespace and conflict markers. The first command covers uncommitted edits to tracked files, so stage a new file before you run it. The second covers the branch:

```sh
git diff --check HEAD
git fetch origin && git diff --check origin/main...HEAD
```

Relative paths, with exact case, because GitHub is case-sensitive and a Mac disk usually is not. No output means that every path is in Git and on disk:

```sh
for f in README.md AGENTS.md .github/*.md .github/ISSUE_TEMPLATE/*.md; do
  grep -oE '(\]\(|(src|href)=")[^":)#]+(#[^")]*)?[")]' "$f" | sed -E 's/^(\]\(|[a-z]+=")//; s/(#.*)?[")]$//' |
    while read -r p; do
      q="$(dirname "$f")/$p"
      git ls-files --error-unmatch "$q" > /dev/null
      [ -e "$q" ] || echo "not on disk: $q"
    done
done
```

Links and remote images, signed out. Every line must start with `200 0`:

```sh
grep -ohE 'https:/[/][^]"<>`|),* ]+' README.md AGENTS.md .github/*.md .github/ISSUE_TEMPLATE/* | sort -u |
  xargs -P 8 -I{} curl -sL -o /dev/null --max-time 20 -w '%{http_code} %{num_redirects} %{url_effective} {}\n' {}
```

A second number above 0 is a redirect. Replace the link with its target, or explain it: a redirect to a sign-in page also ends in 200. The App Store links redirect on purpose: an address with only the app's number opens the store of the reader's own country.

Then look at the page as GitHub renders it on the pushed branch, in light and dark and at phone width, with the icons at the size they are shown. Report the link check and the preview separately, because a page can look right while one of its links is dead.

## What must stay true

- **Only what is public.** Every name, availability claim, icon and link matches what a signed-out visitor finds. For availability the public release decides: the store page for an app, the releases page or package index for a tool. If a product's README or website says something else, follow the release and report the contradiction.
- **Nothing internal.** No internal project name, private repository, unreleased product or link that needs a sign-in. The same goes for commit messages, because the history of a public repository keeps what was once pushed.
- **One page standard.** The layout follows the account profile paragraph of [README-STANDARD.md](https://github.com/magrathean-uk/.github/blob/main/README-STANDARD.md), and the wording follows its Writing section. Every repository of the account uses that standard, so a different layout is agreed there first.
- **Grids line up.** The cells of a three-column grid are `width="33%"`. A grid of two has `width="282"`, a third of the profile page on a desktop; on a phone the cells still shrink. Keep a description to about 40 characters, so that it takes at most five lines on a phone.
- **Generated files stay generated.** Do not edit the files on the branch `graphs` by hand: the next run replaces them, and nothing on `main` depends on their history. The workflow checks and keeps only the two graphs that `README.md` shows. To show another one, add it there as well, both to the check step and to the `git add` line.
- **Actions stay pinned.** The workflow names each action by its full commit, with the version as a comment. Nothing updates these by itself: compare the new version's changes, then change the commit and the comment together.
- **`main` moves only by hand.** The daily run writes to the branch `graphs` and never to `main`. It is scheduled for 18:00 UTC, but GitHub often starts it hours later.
- **A run replaces the live graphs.** A merge that touches `profile-3d.yml` starts one by itself, so workflow changes get a pull request of their own.
- **Search before you rename or remove a file in `assets/icons/`.** Other repositories can load these files by raw URL, and a missing one breaks there, not here. Search the whole account for `magrathean-uk/magrathean-uk/main/assets/icons/`.

## What needs the owner's approval

- Merging to `main`, because that publishes the page.
- Adding or removing a project, or changing what the page says about availability.
- The workflow file and its permissions, because the job has write access to the repository.
- `LICENSE`, `.github/SECURITY.md`, the legal links and the contact address.
- Pins, the account name, the bio and the avatar. They are set on github.com, not in this repository.

## Where decisions live

The reason for a past change is in its commit message: `git log -- README.md`. New decisions go in an issue or a pull request. The page standard lives in the public `.github` repository.

## Done

The checks above pass, the rendered page has been looked at, and the diff holds nothing unrelated and no generated file. The pull request says what was checked and what was not.
