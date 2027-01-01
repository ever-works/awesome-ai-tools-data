## Overview

MOTSELL Compose Check (`@motsell/compose-check@0.2.1`) is a zero-dependency, MIT-licensed Node.js (`>=22`) ESM CLI and offline browser checklist that compares two operator-sanitized normalized Docker Compose JSON exports (`docker compose config --format json`) before moving a service, renaming a project, or splitting a stack.

## Key capabilities

- Flags project-name shifts that silently switch named volumes despite identical YAML, alongside bind mounts, host paths, exposed ports, network attachment, and service dependencies
- Runs fully offline from local files with deterministic exit codes (`1` only on `important`, `0` on `review`, `2` on input error)
- Configuration comparison cannot verify restored data and is not a Compose validator or vulnerability scanner

## Links

- Repository: https://github.com/motsell/compose-check
- Browser checklist (EN): https://motsell.com/tools/motsell-compose-check-en.html
- npm registry metadata: https://registry.npmjs.org/@motsell/compose-check/0.2.1
