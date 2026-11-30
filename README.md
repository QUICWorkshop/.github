# QUIC Workshop GitHub configuration

Shared configuration for the [QUIC Workshop](https://quicworkshop.org)
repositories.

`.github/workflows/lint.yml` is a reusable workflow that runs actionlint,
zizmor, markdownlint-cli2, yamllint and lychee. Each repository calls it from
its own CI workflow:

```yaml
jobs:
  lint:
    name: lint
    permissions:
      contents: read  # to check out the repository
    uses: QUICWorkshop/.github/.github/workflows/lint.yml@<commit>
```

The calling repository provides `.yamllint.yml`, `.markdownlint-cli2.yaml` and,
if needed, `.lycheeignore`.
