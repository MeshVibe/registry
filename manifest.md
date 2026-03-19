---
name: registry
description: Service catalog, health checks, and discovery for the MeshVibe ecosystem
cli: registry
version: 0.1.0
data_dir: none
health_check: registry list
depends_on: []
---

Registry discovers MeshVibe projects by scanning ~/IdeaProjects/*/manifest.md and provides a unified view of installed services, their health, and capabilities.
