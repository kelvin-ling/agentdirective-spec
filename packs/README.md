# Control Packs

Control Packs are versioned, machine-readable safeguards. Files use the
JSON-compatible subset of YAML so the starter can load them without an external
dependency; conventional YAML is supported when PyYAML is available.

Every pack is validated against `schemas/control-pack-v1.schema.json` before it
can participate in deterministic applicability matching. Changes that affect
applicability or requirements must create a new pack version.

Pack evidence references are checked against the active source entries in
`evidence/sources.json`. Every current pack is marked `review` until its
independent technical and evidence review records are completed.
