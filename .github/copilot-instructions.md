# Copilot Instructions for google.aip.dev

This repository contains API Improvement Proposals (AIPs) - design documents providing API development guidance. The site is built using a custom Python site generator and deployed to GitHub Pages.

## Project Architecture

**Content Structure:**
- `aip/*/` - AIP documents organized by domain (general, auth, client-libraries, etc.)
- `pages/` - Static content pages (FAQ, news, etc.)
- `config/` - Site configuration (navigation, URLs, hero content)

**AIP Organization:**
- Each domain has a `scope.yaml` defining categories and ordering
- AIPs are numbered (e.g., `0121.md`, `4110.md`) within their domain
- Frontmatter includes `id`, `state`, `created`, and `placement` fields

## Development Workflows

**Local Development:**
```bash
./serve.sh  # Builds Docker image and serves on localhost:4000
```

**Content Creation:**
- AIPs must have YAML frontmatter with required fields (`id`, `state`, `created`, `placement`)
- Use `placement.category` to organize within domain scope
- State values: `draft`, `reviewing`, `approved`, `withdrawn`

**Build Process:**
- Uses `aip-site-generator` Python package
- Test build: `aip-site-gen . /out`
- Auto-deploys to GitHub Pages from master branch

## Content Conventions

**AIP Structure:**
```markdown
---
id: 121
state: approved
created: 2019-01-26
placement:
  category: resource-design
  order: 10
---

# Title

Brief description...

## Guidance

Core guidance with **should**/**must** language...
```

**Domain Areas:**
- `general/` - Core API design principles (0xxx numbers)
- `auth/` - Authentication patterns (41xx numbers)  
- `client-libraries/` - Client library guidance (42xx numbers)
- `cloud/`, `firebase/`, `apps/` - Product-specific guidance

**Navigation:**
- `config/header.yaml` defines main navigation
- `scope.yaml` files control category organization within domains
- Categories have optional `title` and `default` properties

## Key Files to Reference

- `aip/general/0001.md` - AIP purpose and guidelines (meta-AIP)
- `aip/general/0121.md` - Resource-oriented design (core pattern)
- `aip/general/scope.yaml` - Example of category organization
- `CONTRIBUTING.md` - Contribution guidelines and setup instructions