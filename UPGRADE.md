# Upgrade Notes

## 3.7.186

### OpenTelemetry receiver configuration moved to `receivers.otlp.protocols.grpc`

The chart's default `otel.yaml` now configures the OTLP gRPC listener under `receivers.otlp.protocols.grpc`. The new defaults require Netdata Agent v2.13.0 or newer.

**Who is affected**

Users with `netdataOpentelemetry` enabled are affected if they use an older `netdataOpentelemetry.configs.otel.data` override, including the `endpoint.tls_*` TLS example from earlier chart READMEs, or pin `image.tag` to an Agent older than v2.13.0. Users who upgrade with `helm upgrade --reuse-values` are affected too: that flag keeps the previous release's `otel.yaml`, which may still contain the old keys.

**What to do**

If you upgrade with `helm upgrade --reuse-values`, Helm keeps the previous release's `netdataOpentelemetry.configs.otel.data` and ignores the new chart default. Upgrade without `--reuse-values` and pass your values again with `-f`, or set the block explicitly, for example with `--set-file netdataOpentelemetry.configs.otel.data=otel.yaml`. On Helm 3.14 or newer, `--reset-then-reuse-values` also picks up the new default.

On v2.13.0 or newer, migrate any custom `endpoint` settings using the mapping below. The old `endpoint` section still works on v2.13.0 and is deprecated.

| Old key | New key |
| --- | --- |
| `endpoint.path` | `receivers.otlp.protocols.grpc.endpoint` |
| `endpoint.tls_cert_path` | `receivers.otlp.protocols.grpc.tls.cert_file` |
| `endpoint.tls_key_path` | `receivers.otlp.protocols.grpc.tls.key_file` |
| `endpoint.tls_ca_cert_path` | `receivers.otlp.protocols.grpc.tls.client_ca_file` |

Remove the following old keys from the override. On Agent v2.13.0 these keys prevent the `otel` plugin from starting, and nothing listens on the OTLP service port even if the pod reports Ready. Agent builds that include [netdata/netdata#24907](https://github.com/netdata/netdata/pull/24907) (merged after v2.13.0) log a warning, ignore these keys and run on their defaults, so the old values are lost without an error. On v2.13.0 any other key the plugin does not know, such as a typo, `logs.tempo`, `traces.tempo` or `traces.journal_dir`, also stops it.

- Under `logs`, remove `size_of_journal_file`, `entries_of_journal_file`, `duration_of_journal_file`, `number_of_journal_files`, `size_of_journal_files`, `duration_of_journal_files`, and `store_otlp_json`. Use `logs.rotation` and `logs.retention` to configure the current storage engine (mapping below). On Agent v2.13.0, `logs.journal_dir` can still point to the old journals for reading; builds that include [netdata/netdata#24907](https://github.com/netdata/netdata/pull/24907) no longer read them and treat `logs.journal_dir` as an unknown key.
- Under `metrics`, remove `print_flattened`, `buffer_samples`, and `throttle_charts`.

| Old `logs` key | New key |
| --- | --- |
| `size_of_journal_file` | `logs.rotation.default.max_file_size` |
| `entries_of_journal_file` | `logs.rotation.default.max_entries` |
| `duration_of_journal_file` | `logs.rotation.default.max_file_duration` |
| `number_of_journal_files` | `logs.retention.default.max_files` |
| `size_of_journal_files` | `logs.retention.default.max_total_size` |
| `duration_of_journal_files` | `logs.retention.default.max_age` |
| `store_otlp_json` | removed, no replacement |

Values do not carry over one to one: the storage engine changed, so choose new values instead of copying the old ones.

If you keep an older Agent image, replace the entire `netdataOpentelemetry.configs.otel.data` block with configuration supported by that version. The example below keeps the gRPC listener on `netdataOpentelemetry.service.port` (`4317` by default) with Agent v2.12.3; the chart renders the block as a template, as it does for its own default. `image.tag` applies to every Netdata pod in the release (parent, children, k8s-state and netdata-otel).

```yaml
image:
  tag: v2.12.3
netdataOpentelemetry:
  enabled: true
  configs:
    otel:
      data: |
        endpoint:
          path: {{ printf "\"0.0.0.0:%v\"" .Values.netdataOpentelemetry.service.port }}
```

See the [OpenTelemetry plugin reference](https://learn.netdata.cloud/docs/opentelemetry/opentelemetry-plugin-reference) and [Securing the OTLP endpoint](https://learn.netdata.cloud/docs/opentelemetry/securing-the-otlp-endpoint).

## 3.7.166

### Parent database default volume size increased to 15Gi

The default value of `parent.database.volumesize` has been increased from `5Gi` to `15Gi`.

This change better reflects the storage requirements of a Netdata parent node across a wider range of real-world deployments.

**Who is affected**

Only users who rely on the default value — i.e., who have not explicitly set `parent.database.volumesize` in their own `values.yaml` or `--set` flags.

**Potential upgrade failure**

If your cluster's StorageClass does not have `allowVolumeExpansion: true`, `helm upgrade` will fail with an error similar to:

```
PersistentVolumeClaims "netdata-parent-database" is forbidden: only dynamically provisioned
pvc can be resized and the storageclass that provisions the pvc must support resize
```

**How to avoid this**

Pin the volume size to your current value to prevent any resize attempt:

```yaml
parent:
  database:
    volumesize: 5Gi
```

Or, if you want to expand but your StorageClass does not support automatic expansion, manually resize the PVC before running `helm upgrade`:

```bash
kubectl patch pvc netdata-parent-database -p '{"spec":{"resources":{"requests":{"storage":"15Gi"}}}}'
```

Note that manual resizing also requires the StorageClass to support volume expansion. On clusters where expansion is not supported at all, keep the old value pinned in your values.
