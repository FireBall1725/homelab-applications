# tradingagents

[TradingAgents](https://github.com/TauricResearch/TradingAgents) is a terminal app: one executable with a TUI, no server. This chart serves it in the browser with ttyd.

- URL: `https://tradingagents.k8s.firekatt.ca` (LAN only). User `admin`, password in the Keychain item `tradingagents-ttyd`.
- Model: the local Ollama through `http://ollama.app-ai.svc.cluster.local:11434/v1`, model `qwen3.8:27b`.
- Data: Yahoo Finance only. There is no Tauric key.
- State (`config.json`, sessions, memory) lives on the `/data` PVC. `config.json` is seeded once; edits made in the app stay.

## How it starts

An init container downloads the release binary, checks it against the SHA-256 pinned in `values.yaml`, and puts it on an emptyDir. The main container is `tsl0922/ttyd` running that binary. No image is built.

## Upgrading

Change `TA_VERSION` and the two linux checksums in `initContainers.install.env`, copy them from the release's `SHA256SUMS`, and bump `appVersion`.

## Rotating the password

```bash
pw=$(openssl rand -base64 24 | tr -d '/+=' | cut -c1-24)
security add-generic-password -U -a homelab -s tradingagents-ttyd -w "$pw"
kubectl create secret generic tradingagents-auth -n app-tradingagents \
  --from-literal=TTYD_CREDENTIAL="admin:$pw" --dry-run=client -o yaml \
  | kubeseal --controller-namespace kube-system -o yaml > templates/sealed-secret-auth.yaml
```

Then restart the pod; env vars are read at start.
