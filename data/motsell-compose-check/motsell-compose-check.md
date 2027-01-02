## Overview

MOTSELL Compose Check (`@motsell/compose-check`) is an MIT-licensed command-line tool for Node.js 22 or newer, with a browser version that processes its input in the tab. It compares two Docker Compose JSON exports (`docker compose config --format json`) before you move a service, rename a project or split a stack. Remove secrets from the exports first.

## Key capabilities

- Flags project-name shifts that silently switch named volumes despite identical YAML, alongside bind mounts, host paths, exposed ports, network attachment, and service dependencies
- Runs fully offline from local files with deterministic exit codes (`1` only on `important`, `0` on `review`, `2` on input error)
- Compares configuration only: it does not check restored data, validate Compose files or scan for vulnerabilities

## Links

- Repository: https://github.com/motsell/compose-check
- Browser checklist (EN): https://motsell.com/tools/motsell-compose-check-en.html
- npm package: https://www.npmjs.com/package/@motsell/compose-check
