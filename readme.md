# City Building Game Documentation

## Overview

This wiki is auto-generated from a private Obsidian Vault and should not be edited directly via the GitHub wiki interface. All content is published via an automated conversion script.

## Workflow

The publishing process follows these steps:

- Content is staged in the `wikidraft/` folder of the private Obsidian Vault repository
- The `commit_city_wiki.sh` script (to be implemented) converts Obsidian wikilinks to standard Markdown
- Converted files are pushed to this wiki repository with proper formatting
- Images referenced in the markdown files are automatically copied to `wikiimages/`

## Usage Instructions

To publish content to this wiki, use the commit script with the following syntax:

```bash
./commit_city_wiki.sh msg='your commit message'
```

Or specify a branch:

```bash
./commit_city_wiki.sh branch=dev1 msg='your message'
```

## Directory Structure

This wiki is organized into the following main sections:

- **design/**: Contains design documentation including gameplay mechanics, AI and pathfinding, engine architecture, project planning documents, and world generation notes
- **tech reference/**: Contains technical documentation including technology notes, library references, AI-generated implementation plans, optimization guidelines, and other technical resources
- **code examples/**: Contains code examples and reference implementations such as Python scripts for acceleration lane design, street generation algorithms, and other practical code samples

## Important Notes

⚠️ **Manual edits to this wiki repository will be overwritten by the next script run.** All edits should be made in the private Obsidian Vault's `wikidraft/` folder.

For the main project repository, visit: [citydocs-wiki](https://github.com/royaljsanders/citydocs-wiki)

