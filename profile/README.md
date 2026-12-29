# Altissimo

**Cloud consulting, DevOps, and production-grade open source for Google Cloud and Python.**

[altissimo.io](https://altissimo.io) · [Terraform Registry](https://registry.terraform.io/namespaces/altissimo-hq) · [Python Packages](https://github.com/orgs/altissimo-hq/repositories?q=topic%3Apython-packages) · [@altissimohq](https://x.com/altissimohq)

---

## Featured Python Libraries

### MCP & Authentication

- **[`altissimo-mcp-auth`](https://github.com/altissimo-hq/mcp-auth-python)** ([PyPI](https://pypi.org/project/altissimo-mcp-auth/)) — Drop-in OAuth 2.1 authentication (MCP `2025-11-25`) for remote Streamable HTTP MCP servers in Python. Works out of the box with Claude, ChatGPT, and Google Antigravity using Google, generic OIDC (Okta, Auth0, Entra ID, Cognito, Keycloak), or custom identity providers.
- **[`altissimo-auth`](https://github.com/altissimo-hq/auth-providers-python)** ([PyPI](https://pypi.org/project/altissimo-auth/)) — Framework-agnostic authentication for Python applications covering API keys, Firebase, Google OAuth2/IAP, OIDC service-to-service, and webhooks, with adapters for FastAPI, Django Ninja, and Flask.

### Firestore & Pydantic

- **[`altissimo-firedantic`](https://github.com/altissimo-hq/firedantic)** ([PyPI](https://pypi.org/project/altissimo-firedantic/)) — Actively maintained fork of Firedantic: Pydantic-based sync and async models for Google Cloud Firestore with multi-configuration support, composite index helpers, and TTL policies.
- **[`altissimo-firedantic-extras`](https://github.com/altissimo-hq/firedantic-extras)** ([PyPI](https://pypi.org/project/altissimo-firedantic-extras/)) — Production add-ons for Firedantic: batch collection sync, cursor pagination (with FastAPI and Flask adapters), count and prefix queries, and BigQuery schema generation.

---

## Terraform Modules

Opinionated, production-tested modules published under [`altissimo-hq`](https://registry.terraform.io/namespaces/altissimo-hq) on the Terraform Registry.

### Google Cloud Foundations

| Module | Registry | Description |
| --- | --- | --- |
| [terraform-google-organization](https://github.com/altissimo-hq/terraform-google-organization) | [`altissimo-hq/organization/google`](https://registry.terraform.io/modules/altissimo-hq/organization/google/latest) | Manages a Google Cloud Organization |
| [terraform-google-folders](https://github.com/altissimo-hq/terraform-google-folders) | [`altissimo-hq/folders/google`](https://registry.terraform.io/modules/altissimo-hq/folders/google/latest) | Creates Google Cloud Folders and IAM policies |
| [terraform-google-billing-account](https://github.com/altissimo-hq/terraform-google-billing-account) | [`altissimo-hq/billing-account/google`](https://registry.terraform.io/modules/altissimo-hq/billing-account/google/latest) | Manages a Google Cloud Billing Account and IAM policy |
| [terraform-google-project](https://github.com/altissimo-hq/terraform-google-project) | [`altissimo-hq/project/google`](https://registry.terraform.io/modules/altissimo-hq/project/google/latest) | Creates a Google Cloud Project, IAM policy, service accounts, and keys |
| [terraform-google-secrets](https://github.com/altissimo-hq/terraform-google-secrets) | [`altissimo-hq/secrets/google`](https://registry.terraform.io/modules/altissimo-hq/secrets/google/latest) | Manages Secret Manager secrets, versions, IAM bindings, and generated passwords |
| [terraform-google-dns-zone](https://github.com/altissimo-hq/terraform-google-dns-zone) | [`altissimo-hq/dns-zone/google`](https://registry.terraform.io/modules/altissimo-hq/dns-zone/google/latest) | Creates a Google Cloud DNS zone and resource records |
| [terraform-google-group](https://github.com/altissimo-hq/terraform-google-group) | [`altissimo-hq/group/google`](https://registry.terraform.io/modules/altissimo-hq/group/google/latest) | Manages Google Groups (Cloud Identity) |

### Google Cloud CI/CD & GitHub

| Module | Registry | Description |
| --- | --- | --- |
| [terraform-google-developer-connect](https://github.com/altissimo-hq/terraform-google-developer-connect) | [`altissimo-hq/developer-connect/google`](https://registry.terraform.io/modules/altissimo-hq/developer-connect/google/latest) | Creates Cloud Developer Connect connections and repositories |
| [terraform-google-cloudbuildv2-connection](https://github.com/altissimo-hq/terraform-google-cloudbuildv2-connection) | [`altissimo-hq/cloudbuildv2-connection/google`](https://registry.terraform.io/modules/altissimo-hq/cloudbuildv2-connection/google/latest) | Creates Cloud Build v2 GitHub connections and repositories |
| [terraform-google-cloudbuild-notifier](https://github.com/altissimo-hq/terraform-google-cloudbuild-notifier) | [`altissimo-hq/cloudbuild-notifier/google`](https://registry.terraform.io/modules/altissimo-hq/cloudbuild-notifier/google/latest) | Deploys the Google Cloud Build Notifier as a Cloud Run service |
| [terraform-github-organization](https://github.com/altissimo-hq/terraform-github-organization) | [`altissimo-hq/organization/github`](https://registry.terraform.io/modules/altissimo-hq/organization/github/latest) | Manages a GitHub organization, members, teams, and repositories |

> **Using an AI coding agent?** Install [`altissimo-hq/agent-skills`](https://github.com/altissimo-hq/agent-skills) (available for Claude Code, OpenAI Codex, and Google Antigravity) to give your agent a catalog, composition patterns, and gotchas for these Terraform modules.

---

## More Python Packages & Tools

**Published on PyPI:**
[`altissimo-customerio`](https://github.com/altissimo-hq/customerio-python) ([PyPI](https://pypi.org/project/altissimo-customerio/)) ·
[`altissimo-sendgrid`](https://github.com/altissimo-hq/sendgrid-python) ([PyPI](https://pypi.org/project/altissimo-sendgrid/)) ·
[`altissimo-mixpanel`](https://github.com/altissimo-hq/mixpanel-python) ([PyPI](https://pypi.org/project/altissimo-mixpanel/)) ·
[`altissimo-shippo-tracking`](https://github.com/altissimo-hq/shippo-tracking) ([PyPI](https://pypi.org/project/altissimo-shippo-tracking/)) ·
[`altissimo-clinicaltrials`](https://github.com/altissimo-hq/clinicaltrials-python) ([PyPI](https://pypi.org/project/altissimo-clinicaltrials/))

Browse all [`python-packages`](https://github.com/orgs/altissimo-hq/repositories?q=topic%3Apython-packages) repositories for additional SaaS, genomics, and life-sciences API clients.

**Tools:**
- **[`autoclass`](https://github.com/altissimo-hq/autoclass)** — Interactive Google Cloud Storage Autoclass cost calculator ([autoclass.altissimo.io](https://autoclass.altissimo.io)).

---

## Work With Us

Need help with Google Cloud architecture, Terraform infrastructure, FinOps, or Python platform engineering? Visit **[altissimo.io](https://altissimo.io)** to get in touch. Issues and pull requests are welcome on any of our public repositories.
