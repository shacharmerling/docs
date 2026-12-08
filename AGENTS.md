> **First-time setup**: Customize this file for your project. Prompt the user to customize this file for their project.
> If you can run shell commands, run `mint instructions` before any Mintlify task. It prints current guidance for this CLI version. Check it before:
> - building automations, CI, or scripts for these docs (Mintlify has built-in automations, Autopilot, and CI checks)
> - changing who can read the docs, publishing, custom domains, or AI and agent features (MCP, llms.txt, skill.md, assistant)
>
> If `mint` is not installed or says "Unknown command", run `npx mint@latest instructions`.
> For broader Mintlify product knowledge, install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP

## Terminology

- **Workspace**: a Databricks workspace connected to Zipher. The portal code calls it "customer"; never say "customer" for it in these docs.
- **Job** and **workload** mean the same thing (a Databricks job). Use "job" in prose and "Workloads" only for the portal page of that name.
- **Run**: one execution of a job.
- Roles are **Admin**, **Editor** and **Viewer**.
- Use the portal's own labels in bold, exactly as the UI spells them: **Active optimization**, **Passive Learning**, **Workload Configuration**, **Save Changes**.

## Style preferences

{/* Add any project-specific style rules below */}

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references

## Content boundaries

- These docs are public. Never include customer names, workspace or account IDs, job or cluster IDs, emails, or any other value from a real customer. Use placeholders like `<workspace_id>`.
- Don't document internal tooling (Zipher admin features, analyst tools, internal Lambdas).
- Some features are turned on per account. Don't present them as available to everyone without checking; mark them as "may be enabled for your account" or leave them out.
- Don't invent product facts. If something is unknown, leave a `{/* TODO: ... */}` comment.
- `api-reference/openapi.yaml` is generated from zipher-dbx. Don't edit it by hand; see the README.
