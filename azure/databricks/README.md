# Azure Databricks — Architecture & Internals Plan

**Scope**: Engine internals, governance architecture, performance trade-offs, and production system design.

## Planned Topics
- [ ] **Unity Catalog & Governance**: 3-level namespace, metastore isolation, managed vs external tables, lineage
- [ ] **Delta Lake Internals**: Transaction log (`_delta_log`), checkpoints, MVCC, Liquid Clustering vs Z-Ordering
- [ ] **Spark & AQE Execution**: Catalyst optimizer, Photon, skew join handling, dynamic partition pruning, broadcast thresholds
- [ ] **Lakeflow (DLT) & DABs**: Declarative pipelines, expectations (`expect_or_drop`), Databricks Asset Bundles
- [ ] **GenAI & MLOps**: Feature Store, Vector Search, LoRA/PEFT concepts, MLflow model serving architecture
