# SOVR GitHub Action

Add AI responsibility layer to your CI/CD pipeline. Automatically audit and block dangerous AI operations in your codebase.

## Usage

```yaml
name: SOVR AI Safety Check

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  sovr-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: SOVR AI Safety Scan
        uses: sovr-ai/sovr-action@v1
        with:
          api-key: ${{ secrets.SOVR_API_KEY }}
          mode: enforce
          industry: fintech
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `api-key` | SOVR API key | Yes | - |
| `mode` | `audit` (log only) or `enforce` (block violations) | No | `audit` |
| `industry` | Compliance template: `fintech`, `healthtech`, `legaltech`, `devtools` | No | - |
| `config-file` | Path to `.sovr.yml` config file | No | `.sovr.yml` |
| `fail-on-violation` | Fail workflow if violations found | No | `true` |
| `scan-paths` | Paths to scan (comma-separated) | No | `.` |
| `exclude-paths` | Paths to exclude | No | `node_modules,venv,.git` |

## Outputs

| Output | Description |
|--------|-------------|
| `violations-count` | Number of violations found |
| `audit-report-url` | URL to the audit report |
| `compliance-status` | Overall compliance status |

## Configuration File

Create `.sovr.yml` in your repo root:

```yaml
version: 1

# Industry-specific compliance
industry: fintech

# Custom rules
rules:
  - id: custom-001
    name: block-prod-deletion
    pattern: "rm.*production|DROP.*prod"
    action: block
    message: "Production resource deletion not allowed"

# Paths to scan
include:
  - src/
  - scripts/

# Paths to exclude
exclude:
  - node_modules/
  - tests/

# Risk thresholds
thresholds:
  critical: block
  high: warn
  medium: log
```

## Examples

### Basic Audit Mode

```yaml
- uses: sovr-ai/sovr-action@v1
  with:
    api-key: ${{ secrets.SOVR_API_KEY }}
    mode: audit
```

### Strict Enforcement

```yaml
- uses: sovr-ai/sovr-action@v1
  with:
    api-key: ${{ secrets.SOVR_API_KEY }}
    mode: enforce
    fail-on-violation: true
```

### Healthcare Compliance

```yaml
- uses: sovr-ai/sovr-action@v1
  with:
    api-key: ${{ secrets.SOVR_API_KEY }}
    mode: enforce
    industry: healthtech
```

### Custom Scan Paths

```yaml
- uses: sovr-ai/sovr-action@v1
  with:
    api-key: ${{ secrets.SOVR_API_KEY }}
    scan-paths: 'src/,scripts/'
    exclude-paths: 'tests/,node_modules/'
```

## What It Scans

- **Code patterns**: Dangerous operations (file deletion, DB drops, etc.)
- **Secrets**: API keys, credentials in code
- **AI tool calls**: LangChain, AutoGen, custom agent code
- **Compliance**: Industry-specific rules (HIPAA, SOX, etc.)

## Report Example

```json
{
  "summary": {
    "files_scanned": 42,
    "violations_found": 3,
    "risk_score": 7.5,
    "compliance_status": "warning"
  },
  "violations": [
    {
      "severity": "critical",
      "rule_id": "SEC001",
      "file": "src/utils.py",
      "line": 45,
      "message": "Potential credential exposure",
      "suggestion": "Use environment variables"
    }
  ]
}
```

## Links

- [Documentation](https://docs.sovrapp.com/github-action)
- [Get API Key](https://sovrapp.com/signup)
- [Support](https://discord.gg/sovr)
