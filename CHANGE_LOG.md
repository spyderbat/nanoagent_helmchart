# Change Log

## 2026-12-02 — Add ORAN mode to cluster monitor (model: claude-opus-5-5)

- Add `oranmode` to `values.yaml` (default `false`).
- When `oranmode` is true, the cluster monitor gets `ORANMONITOR=yes` instead of `K8SMONITOR=yes`.
