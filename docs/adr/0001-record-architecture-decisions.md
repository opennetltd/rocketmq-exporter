<!-- legacy-redirect: index/openspec.md#rocketmq-exporter-adr -->
# Moved to sre-hub

Open it: https://github.com/opennetltd/sre-hub/blob/master/index/openspec.md#rocketmq-exporter-adr
(the hub index entry, the stable link; the archive files are linked below)

The architecture decisions that were in this file moved to sre-hub on 2026-11-30 (SRE-17161, D101):

https://github.com/opennetltd/sre-hub/tree/master/openspec/changes/archive/2026-11-30-rocketmq-exporter-adr

- ADR-001 -> Use Guava in-memory cache with TTL instead of direct Prometheus Gauge
- ADR-002 -> OTLP gRPC ingest on port 5559

They are frozen there; a new decision goes to a hub change (`openspec/changes/<slug>/` in sre-hub), not here.
