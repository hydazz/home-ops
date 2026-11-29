# Talos

The cluster machine configuration is composed from multi-document patches:

- `cluster.yaml.j2` contains configuration shared by every node.
- `controlplane.yaml.j2` contains control-plane-only configuration.
- `nodes/<role>/<node>.yaml.j2` contains the hostname and hardware selectors.
- `schematic.yaml.j2` defines the shared Image Factory schematic.

`mise run //talos:render-config <node>` renders each layer through strict Minijinja
and merges the documents with `talosctl machineconfig patch`.

Templates read secrets by key path, for example `{{ certs.os.crt }}`, from the
bundle that `talosctl gen secrets` writes. It is the 1Password document
`talos-secrets` in the `K8s` vault. If a template names a missing key, the
`minijinja-cli` error can print nearby secret values.

The task restores the explicit empty DNS-search list after merging because
Talos drops it when re-encoding. Apply the complete rendered config; `patch mc`
or `edit mc` can lose the override again. Existing pods need recreation to pick
up the changed search list. Hugepages remain reserved for PostgreSQL.

All current nodes are control planes. Adding a worker requires a
`workers.yaml.j2` role patch and a node file under `nodes/workers/`.

The CA certificate and key fields merge as a unit. Role patches that add a CA
key must repeat the certificate or the patch will blank it.

Common commands:

```sh
mise run //talos:render-config <node>
mise run //talos:apply-node <node>
mise run //talos:upgrade-node <node>
mise run //talos:upgrade-k8s <version>
mise run //talos:download-image <version>
mise run //talos:validate
mise run //talos:gen-talosconfig
```

`validate` checks every node's config against a throwaway bundle, so it needs no
1Password access. Any running control plane node can rebuild the real bundle:

```sh
talosctl -n <node> get machineconfig v1alpha1 -o jsonpath='{.spec}' |
    talosctl gen secrets --from-controlplane-config /dev/stdin -o -
```
