# Localab LibreChat

This branch tracks LibreChat `v0.8.6` and is used as the customization base for
the MK local Talos cluster.

Runtime deployment lives in:

```text
local-cluster-mk/configs/local-manifests/librechat/
```

The cluster deployment is installed by Helm chart
`oci://ghcr.io/danny-avila/librechat-chart/librechat` version `2.0.5`.

Integrated local endpoints:

- Codex adapter:
  `http://container-codex.codex.svc.cluster.local:8080/v1`
- Ollama Qwen:
  `http://ollama-qwen.llm-local.svc.cluster.local:11434/v1`

Local test URL:

```text
http://192.168.0.100:32116
```
