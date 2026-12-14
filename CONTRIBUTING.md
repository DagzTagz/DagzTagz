# Contributing to the DagzTagz profile

This repository holds the DagzTagz GitHub profile page ([README.md](README.md)) and the [DagzTagz ethos](ETHOS.md). Most changes here are wording or link fixes.

## How to suggest a change

1. **Fork the repository.** Open https://github.com/DagzTagz/DagzTagz and click the **Fork** button in the top right corner. Then click **Create fork**.
2. **Clone your fork** and create a branch named after the change:

   ```bash
   git clone https://github.com/YOUR-USERNAME/DagzTagz.git
   cd DagzTagz
   git checkout -b docs/short-description
   ```

3. Make your change, then open your fork on GitHub and click **Compare & pull request**. Check that it goes to `DagzTagz/DagzTagz`, branch `main`, and describe what changed and why.

## Sign off your commits

Every commit in a pull request must have a sign-off. This is required. An automatic check named `dco` runs on each pull request and fails if any commit in that pull request is missing one. The check looks only at the commits in the pull request, not at older history on `main`.

A sign-off is one line at the end of the commit message:

```text
Signed-off-by: Your Name <your.email@example.com>
```

By adding it, you certify the Developer Certificate of Origin (DCO), a short statement that you wrote the change or otherwise have the right to submit it under this project's license. You can read it at https://developercertificate.org/.

Add it when you commit. The `-s` option (a lowercase s) adds the sign-off:

```bash
git commit -s -m "docs: short description of the change"
```

Git uses the name and email from your git settings for that line. If you have not set them yet, run these once, with your own name and email:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

If a commit is missing the sign-off:

- On your most recent commit, run `git commit --amend -s --no-edit`. This adds the sign-off to that commit without changing its message.
- On older commits in your branch, run `git rebase --signoff main`. This adds the sign-off to each of your commits since `main`.

If you already pushed the branch, push again with `git push --force-with-lease`.

### Cryptographic signatures (preferred, not required)

A cryptographic signature is different from a sign-off. It is made with a GPG or SSH key, and GitHub shows it as a green **Verified** badge next to the commit. Cryptographically signed commits are preferred but not required. The `Signed-off-by` line above is still required either way. To set up signing, see GitHub's guide: [Signing commits](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits).

## Security issues

Report security problems privately by following [SECURITY.md](SECURITY.md).

Please be patient while a pull request is reviewed, and avoid extra comments that ping the maintainer when there is nothing new to say.
