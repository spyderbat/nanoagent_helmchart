# Change Log

## 2026-12-16 — Monitor-only args and endpointslices access (issue #20) (model: claude-opus-5-5)

- Add `clusterMonitor.extra_args`; when set, the cluster monitor uses it for `EXTRA_ARGS` instead of `agent.extra_args`. Node agents are unchanged.
- Add `clusterMonitor.extraEnv`, appended to the cluster monitor's env only (e.g. ricroll's CAPIF id settings).
- Grant `list` and `watch` on `endpointslices` (`discovery.k8s.io`) in the write and read-only cluster roles, so ricroll can find an xApp's pods.

## 2026-12-02 — Add ORAN mode to cluster monitor (model: claude-opus-5-5)

- Add `oranmode` to `values.yaml` (default `false`).
- When `oranmode` is true, the cluster monitor gets `ORANMONITOR=yes` instead of `K8SMONITOR=yes`.
