# About this fork

This is a fork of [saadkamal/opensky](https://github.com/saadkamal/opensky). This file exists only in the fork, so upstream updates should never conflict with it.

| Name         | What it is                                                             |
| ------------ | ---------------------------------------------------------------------- |
| `upstream`   | The original repo. Pull from it, never push to it.                     |
| `origin`     | This fork, `Ian-Tharp/opensky`.                                        |
| `main`       | An exact copy of upstream's `main`. Don't commit here.                 |
| `my-changes` | Our edits. Work here, or on branches made from it.                     |

## Pull in upstream updates

Commit or stash your work first, then:

```sh
git switch main
git pull --ff-only upstream main
git push origin main
git switch my-changes
git merge main
```

To see what's new before merging, run `git log --oneline my-changes..main`.

Then reinstall, test and push:

```sh
node scripts/check-lockfile.js
npm ci --ignore-scripts
npm run check
git push origin my-changes
```

## Before anything leaves this computer

This fork is public, and GitHub doesn't let a fork of a public repo go private. Anything pushed should be treated as permanently public, even if it's deleted later.

`fork/pre-push` runs on every push and blocks new commits that contain a secret, a real email address, or a path from this computer. GitHub's own push protection is a second check. Git doesn't copy hooks when you clone, so install it once per clone:

```sh
winget install Gitleaks.Gitleaks
cp fork/pre-push .git/hooks/pre-push
git config user.email 64619437+Ian-Tharp@users.noreply.github.com
```

- Keep API keys in Opensky's settings or an ignored `.env` file, never in code.
- Screenshots, recordings and logs aren't reliably checked. Look at them yourself before committing.
- `git push --no-verify` skips the check. Don't use it.
- **If a secret does get pushed, revoke it first.** Cleaning up the history comes second.

GitHub Actions is turned off for this fork. Turn it back on under the repo's **Settings → Actions** if you want CI.

## If something goes wrong

- **Merge conflict:** run `git status` to list the files, fix the `<<<<<<<` sections, `git add` each file, then `git commit`. To back out, run `git merge --abort`.
- **`--ff-only` fails:** `main` has a commit that upstream doesn't. Find it with `git log upstream/main..main` and move it to `my-changes` before going further.

## Set up another computer

```sh
git clone https://github.com/Ian-Tharp/opensky.git
cd opensky
git remote add upstream https://github.com/saadkamal/opensky.git
git remote set-url --push upstream DISABLED
git switch my-changes
```

Then install the push check [as described above](#before-anything-leaves-this-computer).

## Run our version

Use Node.js 24, then `npm ci --ignore-scripts` and `npm start`.

The official Opensky installer doesn't include our changes, and it updates itself from upstream's releases. If you package this fork, turn off **Settings → More → Updates** so an official release doesn't replace it.
