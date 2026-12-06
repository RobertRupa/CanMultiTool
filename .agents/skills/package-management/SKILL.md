---
name: package-management
description: Implement package trust, install/update lifecycle and rollback.
---
# package-management
Read EXTENSIONS, VEHICLE_PACKS and SECURITY. Validate schema, relative paths, size, hashes, signatures, dependencies and trust; stage atomically, review grants, rollback on failure. Reject archive traversal/bombs, unsigned production apps and implicit privilege escalation. Test interrupted install, uninstall, update and data preservation.
