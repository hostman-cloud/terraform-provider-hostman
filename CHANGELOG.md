# Changelog

[v0.0.3] - 17.12.2026

## Kubernetes

### hm_k8s_preset (data source)
- fix: switched preset selection to the current catalog and added real-time availability checks — unavailable and retired presets are now skipped instead of failing cluster or node group creation.
- fix: the `location` attribute is now populated in state even when omitted in filters, so it can be referenced by other resources (such as worker node groups) to keep them in the same region.
- perf: reduced redundant API requests when using multiple `hm_k8s_preset` data sources in the same configuration.

### hm_k8s_configurator (data source)
- fix: switched configurator selection to the current catalog with real-time availability checks so unavailable configurators and regions are not selected during `plan` / `apply`.
- fix: fixed `node_type` (`master`, `worker`) filtering for current Kubernetes configurators.
- perf: reduced redundant API requests when using multiple `hm_k8s_configurator` data sources in the same configuration.

### hm_k8s_cluster
- fix: removed the deprecated `ingress` argument that is no longer accepted by the API when creating clusters.

# [v0.0.2] - 23.12.2025
* Support of hostnames in VDS.

# [v0.0.1] - 18.08.2025
* Initial release of the Hostman Terraform provider.