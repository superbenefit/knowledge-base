# AGENTS.md

Instructions for AI agents working in the SuperBenefit Knowledge Base, an Obsidian vault of markdown files.

## Link Format

All internal links must use markdown syntax with absolute paths from the vault root.

**Correct format:**
```markdown
[DAOs](data/concepts/daos.md)
[Patterns](data/resources/patterns/index.md)
[Guide](docs/dao-primitives/guides/implementation-guide.md)
```

**Do not use:**
- Wikilinks (`[[page]]` or `[[path/to/page]]`) — not supported by publishing
- Relative paths (`../../data/concepts/file.md`) — break when files move
- Leading slashes (`/data/concepts/file.md`) — incompatible with static hosting

When creating or editing content, convert any non-compliant links to the correct format.

## Structure

- `docs/`: working documents, one folder per authoring group
- `data/`: structured records, one folder per content type
- `archive/`: older material, kept for reference
- `drafts/`: private drafts; everything here except `drafts/readme.md` is gitignored
- `tools/types/`: FileClass definitions (metadata schemas) for each content type
- `tools/templates/layouts/`: a starting template for each content type

### Type System

- **file**: root type with core fields (title, description, date, publish, permalink, aliases, tags, relatesTo)
- **resource** (extends file): parent of pattern, practice, primitive, protocol, playbook
- **story** (extends file): parent of article, study, guide
- Direct children of file: concept, link, person, group, project, place, gathering, question, index

## Checks on pull requests

`.github/workflows/` runs these on pull requests that change markdown:

- `frontmatter-lint.yml`: required frontmatter fields in `data/` and `docs/`
- `link-check.yml`: internal markdown link targets
- `tag-check.yml`: new single-use tags and quoted duplicates

`fetch-discord-urls.yml` runs only by hand and commits fetched pages to `tools/workflows/library/data/fetched-batches/`.

## Obsidian MCP Tools

If you use the Obsidian MCP server, always name the file: use `get_vault_file`, `create_vault_file`, `patch_vault_file`, `append_to_vault_file`, `delete_vault_file`, `search_vault_simple` and `list_vault_files`. Don't use the active-file methods (`get_active_file`, `update_active_file`, `append_to_active_file`, `patch_active_file`, `delete_active_file`); they depend on whatever the Obsidian window has open.

## Content Modification Protocol

1. **Present changes first**: show proposed modifications and explain what will change before making edits.
2. **Request permission**: don't modify files without explicit consent. Confirm file paths before operations.
3. **Work incrementally**: when making bulk changes, modify one file first to verify success before proceeding.
4. **If a file gets corrupted**: stop, record its exact state, and restore the original content with `create_vault_file` (never an active-file method).

Published content follows the content standard in sb-website's `docs/relaunch/brief.md` (branch `feature/relaunch`).

## References

- [Type System Documentation](tools/types/readme.md)
- [Templates Overview](tools/templates/readme.md)
- [Metadata Menu Reference](tools/plugin-notes/metadata-menu/index.md)
- [Contributing Guide](CONTRIBUTING.md)
