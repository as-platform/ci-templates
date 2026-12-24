# ci-templates

[English version](README.md)

Reusable workflows и composite actions для CI/CD сервисов as-platform. Сервис вызывает их и не держит собственный пайплайн.

## Быстрый старт

Добавьте в Go-сервис `.github/workflows/ci.yml`:

```yaml
name: ci
on:
  push: { branches: [main] }
  pull_request:

jobs:
  ci:
    uses: as-platform/ci-templates/.github/workflows/go-ci.yml@main
```

## Возможности

- **Языки:** Go, Python, Node и монорепо.
- **Образы:** сборка, скан, SBOM и подпись cosign.
- **Деплой:** меняет тег образа в GitOps-репозитории.

## Использование

Выберите нужные workflows в [.github/workflows](.github/workflows). Для сборки образов задайте переменную `ZOT_REGISTRY` и секреты `ZOT_USER`, `ZOT_PASSWORD`, `COSIGN_PRIVATE_KEY`, `COSIGN_PASSWORD`. Для деплоя нужен `PLATFORM_TOKEN`.

## Структура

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

## Лицензия

[MIT](LICENSE)
