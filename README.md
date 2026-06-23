# github-free-only-killswitch

A defensive GitHub cleanup/audit tool for people who want GitHub to be only a free source-code backup, issue tracker, and pull-request host.

It does not delete repositories, branches, tags, commits, issues, pull requests, source files, or local clones.

It can audit and optionally clean:

- GitHub Actions execution
- Actions artifacts
- Actions caches
- Actions workflow run history/logs
- Codespaces
- GitHub Packages, only when explicitly unlocked
- Root `.gitattributes` Git LFS rules

## Usage

Audit:

```bash
github-free-only-killswitch --owner yourgithubuser --audit
```

Interactive cleanup:

```bash
github-free-only-killswitch --owner yourgithubuser --apply
```

GitHub Packages audit requires:

```bash
gh auth refresh -h github.com -s read:packages
```

GitHub Packages deletion requires:

```bash
gh auth refresh -h github.com -s read:packages,delete:packages
```

Package deletion also requires:

```bash
--allow-package-delete
```
