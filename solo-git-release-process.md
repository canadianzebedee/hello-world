Here's a simple process for working solo: **`main` is always what's live in production**, and all work happens on a short-lived branch until you've tested it locally.

## The rule

1. Never edit directly on `main`.
2. Do the work on a branch and test it locally.
3. Merge into `main` only when it works, then tag it and deploy.
4. If something breaks in production, roll back to the previous tag.

## One-time setup

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main

# in your project folder (skip if it's already a repo)
git init
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main
```

Add a `.gitignore` with at least `.env` and `node_modules/` so secrets and dependencies never get committed.

## Every change: the loop

**1. Start from an up-to-date `main` and create a branch**
```bash
git switch main
git pull
git switch -c feature/short-description
```

**2. Work and commit in small steps**
```bash
git status                 # see what changed
git add -A
git commit -m "Add booking form validation"
```

**3. Test locally** (use your project's own commands, for example)
```bash
npm install
npm test
npm start                  # then click through it in the browser
```

**4. Pre-release check**
```bash
git status                 # must say "working tree clean"
git diff main...HEAD       # review everything you're about to release
```

**5. Merge into `main` and re-test**
```bash
git switch main
git pull
git merge --no-ff feature/short-description
npm test                   # quick re-test on main itself
```

**6. Tag the release and push**
```bash
git tag -a v1.0.1 -m "Booking form validation"
git push origin main --tags
```

**7. Deploy.** For a server like EC2, SSH in and pull the tag:
```bash
git fetch --tags
git checkout v1.0.1
# restart the app / web server
```
If your host auto-deploys from `main`, step 6 is the deployment.

**8. Tidy up**
```bash
git branch -d feature/short-description
```

## If production breaks

Fastest fix: put the previous version back on the server.
```bash
git checkout v1.0.0        # the last good tag
```
Then undo the bad change on `main` so it isn't redeployed by mistake:
```bash
git switch main
git revert -m 1 <merge-commit-hash>   # find the hash with: git log --oneline
git push
```

## Optional safety net: block pushes when tests fail

Create the file `.git/hooks/pre-push` containing:
```sh
#!/bin/sh
npm test || { echo "Tests failed - push blocked"; exit 1; }
```
On Mac or Linux, run `chmod +x .git/hooks/pre-push` to make it executable. On Windows, Git runs hooks through its own bash, so the file works as is.

All of these commands work in Git Bash or PowerShell on Windows. Would you like this turned into a one-page doc you can keep open beside your terminal?
