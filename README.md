# pre-commit-sops hook

[![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white)](https://github.com/pre-commit/pre-commit)
[![pre-commit](https://github.com/fauust/pre-commit-sops/workflows/pre-commit/badge.svg)](https://github.com/fauust/pre-commit-sops/actions)

[pre-commit](http://pre-commit.com/) hook to make sure that secrets stays secret (don't end up in git history).

## Usage

`.pre-commit-config.yaml` example:

```yaml
- repo: https://github.com/fauust/pre-commit-sops
  rev: v1.0
  hooks:
    - id: check-sops
      name: check SOPS Encryption Compliance
      language: script
```

## License

GNU General Public License v3.0
