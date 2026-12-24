# ec2metadata.go

Provides easy access to AWS EC2 metadata service in a single binary

A similar command line tool exists as a Bash script, but this project
makes it more portable and has no dependencies.

## Installation

Download from the Releases page and run it.

## GitHub Actions lockfile

Every action used by the workflows is pinned to a commit in `.github/workflows/actions.lock`, and the `verify-lockfile` workflow fails if it is out of date. After adding a workflow or changing a `uses:` line, regenerate it and commit both together:

```sh
gh extension install github/gh-actions-lock
gh actions-lock
```

## License

This project is released under the [MIT License](LICENSE).

