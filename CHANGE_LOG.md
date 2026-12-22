# Change Log

## 2026-12-22 - Name the cloud user behind a k8sAudit record (spyderbat/bats#1889)

- Add `k8sAudit.identity.provider` and `k8sAudit.identity.regions`. Off by default.

## 2026-12-16 — Grant endpointslices access (issue #20) (model: claude-opus-5-5)

- Grant `list` and `watch` on `endpointslices` (`discovery.k8s.io`) in the write and read-only cluster roles, so ricroll can find an xApp's pods.

## 2026-12-02 — Add ORAN mode to cluster monitor (model: claude-opus-5-5)

- Add `oranmode` to `values.yaml` (default `false`).
- When `oranmode` is true, the cluster monitor gets `ORANMONITOR=yes` instead of `K8SMONITOR=yes`.
