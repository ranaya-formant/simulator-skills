---
name: json-schema-validation
description: Information on how to validate a schema
license: MIT
compatibility: opencode
metadata:
  audience: agent
---


npm install -g ajv-cli
ajv validate -s schema.json -d data.json