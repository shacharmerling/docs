# Zipher docs

Customer-facing documentation, built with [Mintlify](https://mintlify.com).

## Run it locally

```bash
npx mint dev
```

The preview runs at http://localhost:3000.

Before you push, run both checks:

```bash
npx mint validate
npx mint broken-links
```

## Layout

| Path | Contents |
| --- | --- |
| `docs.json` | Site config: theme, colors, logo, navigation |
| `index.mdx`, `get-started/` | Introduction, quickstart, how Zipher works |
| `guides/` | Configuring jobs (portal and tags), portal overview, users, API keys |
| `api-reference/openapi.yaml` | API spec; Mintlify builds the endpoint pages from it |

## Updating the API spec

`api-reference/openapi.yaml` is zipher-dbx's `backend/webapp/openapi.yaml` with the
SQL Warehouses endpoints removed. The portal only shows those endpoints to accounts with
SQL warehouses enabled (`backend/common/openapi_filtering.py`). To refresh it from a
zipher-dbx checkout:

```bash
cd zipher-dbx && python3 -c "
import yaml
from backend.common.openapi_filtering import hide_tags
spec = yaml.safe_load(open('backend/webapp/openapi.yaml'))
yaml.safe_dump(hide_tags(spec, frozenset({'SQL Warehouses'})),
               open('../zipher-docs/api-reference/openapi.yaml', 'w'),
               sort_keys=False, allow_unicode=True)"
```

## Open items

Search the pages for `TODO` comments. The main gaps:

- Onboarding: how a customer connects a workspace (quickstart)
- How long learning takes, and what each optimization preference trades off
- Which settings inherit from the workspace or account
- The bulk-edit CSV format
- How customers get API access, and who can create service keys
- The portal URL (for a navbar "Open Zipher" button)
- Screenshots for the portal pages
- Whether the cluster tags section (`zipher_target_duration_preference`) should be public.
  The portal shows it only to accounts with the cluster target duration flag.
