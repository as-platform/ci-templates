# ci-templates

[Русская версия](README_RUS.md)

Reusable workflows and composite actions for CI/CD of as-platform services. A service calls them instead of keeping its own pipeline.

## Quickstart

Add `.github/workflows/ci.yml` to a Go service:

```yaml
name: ci
on:
  push: { branches: [main] }
  pull_request:

jobs:
  ci:
    uses: as-platform/ci-templates/.github/workflows/go-ci.yml@main
```

## Features

- **Languages:** Go, Python, Node and monorepos.
- **Images:** build, scan, SBOM and cosign signature.
- **Deploy:** bumps the image tag in the GitOps repository.

## Usage

Pick workflows from [.github/workflows](.github/workflows). Image builds need the variable `ZOT_REGISTRY` and the secrets `ZOT_USER`, `ZOT_PASSWORD`, `COSIGN_PRIVATE_KEY`, `COSIGN_PASSWORD`. Deploy needs `PLATFORM_TOKEN`.

## Structure

```text
.
├── .github
│   └── workflows
│       ├── deploy-bump.yml
│       ├── go-ci.yml
│       ├── image-build.yml
│       ├── monorepo-ci.yml
│       ├── node-ci.yml
│       ├── python-ci.yml
│       └── security.yml
├── actions
│   ├── bump-image-tag
│   │   └── action.yml
│   ├── cosign-sign
│   │   └── action.yml
│   ├── select-images
│   │   ├── action.yml
│   │   └── select.sh
│   └── zot-login
│       └── action.yml
├── LICENSE
├── README_RUS.md
├── README.md
└── renovate.json
```

## License

[MIT](LICENSE)
