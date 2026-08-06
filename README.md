# Palette VerteX Pre-Upgrade Health Check v2

`upgrade-check.sh` evaluates a Palette VerteX management cluster before an
upgrade, captures recovery artifacts, and produces a post-upgrade checklist.
Version 2 keeps the original safety coverage but separates complex operations
into focused helpers so the main workflow is easier to review and maintain.

The script is a preflight tool, not an upgrade tool. It does not install or
upgrade VerteX, change MongoDB data, resolve detected failures, or prove that an
upgrade will succeed.

## Quick start

Confirm the intended Kubernetes context first:

```bash
kubectl config current-context
```

Run interactively. Without `--output`, artifacts are stored beneath the
project's timestamped `artifacts/` directory:

```bash
./upgrade-check.sh \
  --target 4.9.38
```

The interactive workflow displays the current and target versions, then asks
you to confirm that you reviewed:

- [The supported VerteX upgrade paths](https://docs.spectrocloud.com/vertex/upgrade/)
- [VerteX breaking changes](https://docs.spectrocloud.com/release-notes/breaking-changes/)

The script displays these links but does not open a browser.

For an unattended run, review both pages first and provide the confirmations:

```bash
./upgrade-check.sh \
  --context edge-admin@edge1 \
  --target 4.9.38 \
  --confirm-path \
  --confirm-breaking-changes \
  --output /secure/vertex/preupgrade-4.9.38
```

To include system- and tenant-level OCI, Helm, and Pack registry checks:

```bash
VERTEX_API_KEY='<tenant-api-key>' \
./upgrade-check.sh \
  --target 4.9.38 \
  --api-url https://vertex.example.com
```

Use `--insecure` only when the registry API certificate cannot be verified by
the workstation:

```bash
VERTEX_API_KEY='<tenant-api-key>' \
./upgrade-check.sh --target 4.9.38 \
  --api-url https://vertex.example.com --insecure
```

The API URL must be the base URL, without `/system`. If no URL is supplied, the
script uses the detected Traefik LoadBalancer hostname or IP.

## Usage

```text
Palette VerteX pre-upgrade health check v2

Usage:
  ./upgrade-check.sh [options]
  ./upgrade-check.sh --help

Upgrade review:
  -t, --target VERSION              Target VerteX version; prompted when omitted
      --confirm-path                Confirm the documented upgrade path was reviewed
      --confirm-breaking-changes    Confirm applicable breaking changes were addressed

Cluster selection:
  -c, --context NAME                kubectl context (default: current context)
  -n, --namespace NAME              Palette namespace (default: hubble-system)
      --mongo-namespace NAME        MongoDB namespace (default: Palette namespace)
      --piraeus-namespace NAME      Piraeus namespace (default: piraeus-system)

Connectivity:
      --api-url URL                 VerteX API base URL, without /system
  -k, --insecure                    Skip TLS verification for registry API checks

Recovery and output:
  -o, --output PATH                 Artifact directory (default: local artifacts folder)
      --skip-etcd-snapshot          Run checks without creating an etcd snapshot
      --no-color                    Disable colored status labels

General:
  -h, --help                        Show this help
      --version                     Print the script version

Examples:
  ./upgrade-check.sh -t 4.9.38 -o ./preupgrade-artifacts

  ./upgrade-check.sh -c edge-admin@edge1 -t 4.9.38 \
    --confirm-path --confirm-breaking-changes

  VERTEX_API_KEY='...' ./upgrade-check.sh -t 4.9.38 \
    --api-url https://vertex.example.com --insecure

Credentials and advanced settings are supplied through environment variables.
See README.md for the complete list, artifacts, behavior, and exit codes.

Exit codes:
  0  No blocking failures or unknown results
  1  One or more failed checks
  2  Invalid invocation, missing prerequisite, or inconclusive checks
```

The cleaner v2 names are preferred. These v1 options remain accepted as
compatibility aliases:

| v1 option | v2 option |
|---|---|
| `--target-version` | `--target` |
| `--output-dir` | `--output` |
| `--upgrade-path-confirmed` | `--confirm-path` |
| `--breaking-changes-confirmed` | `--confirm-breaking-changes` |
| `--skip-backup` | `--skip-etcd-snapshot` |

## What the script checks

The report is organized into seven sections:

| Section | Coverage |
|---|---|
| Installation and upgrade review | API access, permissions, context, managed/unmanaged cluster classification, current and target versions, supported-path confirmation, and breaking-change confirmation |
| Cluster and Palette health | Node readiness, provider-aware control-plane reporting, worker-node metrics, Palette pod readiness, crash/image-pull failures, workload replicas, Helm Secret count, and Helm client version |
| MongoDB and storage | MongoDB pod readiness, authenticated TLS replica-set primary, MongoDB and cluster PVCs, node DiskPressure, and Piraeus/LINSTOR pod readiness |
| Certificates and ingress | cert-manager, custom TLS Secrets, Traefik pods and LoadBalancer endpoint, endpoint certificate, legacy Nginx, Traefik CRDs, and IngressClass |
| Connectivity and registries | Zot NodePort and EndpointSlices, CoreDNS, in-cluster DNS, Palette API health, and system/tenant OCI, Helm, and Pack synchronization |
| Recovery readiness | Local etcd health and optional snapshot, Kubernetes recovery artifacts, image-pull Secrets, TLS Secrets, LINSTOR passphrase, version metadata, and MongoDB backup reminder |
| Post-upgrade plan | A rendered checklist using the configured Palette, MongoDB, and Piraeus namespaces |

Pod checks evaluate both Kubernetes phase and container readiness. A `Running`
pod with unready containers is not treated as healthy. Completed one-shot pods
are accepted.

## MongoDB backup responsibility

The script validates MongoDB health but does **not** create or restore a MongoDB
backup and does not invoke `mongodump` or `mongorestore`.

Before any upgrade activity:

1. Create a fresh backup through the supported Palette VerteX System Console
   workflow or your organization's approved method.
2. Confirm that it completed for the intended cluster and maintenance window.
3. Store it outside the cluster on approved encrypted storage.
4. Verify that it is readable and document or test the restore procedure.
5. Retain it for the complete rollback window.

`--skip-etcd-snapshot` affects only the etcd snapshot. It does not waive the
MongoDB backup requirement.

## Cluster type and managed control planes

The script classifies Amazon EKS, Azure Kubernetes Service (AKS), Google
Kubernetes Engine (GKE), and Oracle Kubernetes Engine (OKE) from Kubernetes
version, API endpoint, context, and node metadata. It also recognizes K3s,
RKE2, EKS Anywhere, visible control-plane nodes, and cloud provider IDs as
self-managed or IaaS signals. The result and control-plane mode are recorded in
`pre-upgrade-values.env`.

This is a metadata-based classification. A cluster without recognizable
markers is reported as unclassified rather than being incorrectly assumed to
be managed or unmanaged.

Managed Kubernetes services do not expose their control-plane nodes, their
control-plane resource metrics, or etcd as workload objects. Those expected
limitations are displayed as `INFO` and do not increase the warning or unknown
counts. Worker-node readiness and `kubectl top nodes` are still checked. When
the in-cluster metrics API is absent on a managed cluster, the report points the
operator to the provider monitoring service for resource-headroom review.

## etcd behavior

For clusters exposing local `etcd-*` pods, the script checks endpoint health and
creates a snapshot unless `--skip-etcd-snapshot` is set. It transfers the
snapshot using these methods in order:

1. Direct `kubectl exec` stream using `cat`.
2. `kubectl cp`, which requires `tar` in the etcd image.
3. A temporary read-only helper pod for minimal images containing neither tool.

The helper fallback resolves the writable hostPath backing the etcd data
directory, creates a second snapshot there, and mounts only that exact file into
a temporary pod on the same node. The helper:

- Uses `ETCD_HELPER_IMAGE` (`busybox:1.28` by default).
- Has no mounted service-account token.
- Drops every Linux capability.
- Uses a read-only root filesystem and snapshot mount.
- Is deleted after the transfer or by the exit cleanup handler.

The hostPath snapshot remains on the control-plane node because the helper has
read-only access. Its node and path are recorded in `pre-upgrade-values.env`.
Retain it for the rollback window, then remove it through your approved
node-access process.

When the cluster is recognized as a managed control plane and no local etcd pod
exists, local etcd health and snapshot checks are reported as not applicable at
`INFO` level. Use the provider-supported backup and recovery workflow. On an
unmanaged or unclassified cluster, a missing local etcd pod remains `UNKNOWN`
because the script cannot prove the control-plane health or recovery path. If
policy blocks helper pods or hostPath mounts, a local snapshot transfer fails
and the script reports a blocking failure.

If `etcdutl` is installed locally, the downloaded snapshot receives an
additional integrity check before it is accepted.

## Registry synchronization

Registry checks are read-only. Supply one credential through the environment:

- `VERTEX_API_KEY` — preferred for a tenant API key.
- `VERTEX_AUTH_TOKEN` — authorization header value when an API key is unavailable.

A tenant API key can return tenant registries and system registries inherited by
that tenant. Run once per tenant when you need coverage for multiple tenants.
The helper checks OCI, Helm, and Pack registries for:

- System or tenant scope.
- Failure, recovery, interruption, or long-running status.
- Missing successful synchronization history.
- A last successful sync older than `REGISTRY_MAX_AGE_HOURS`.
- Error text returned by the API.

Credentials are not written to logs or reports. `registry-sync-status.json`
contains registry metadata and synchronization results but no supplied token.

## Configuration

Command-line options take precedence over environment defaults.

| Variable | Default | Purpose |
|---|---|---|
| `MGMT_NAMESPACE` | `hubble-system` | Palette management namespace |
| `MONGO_NAMESPACE` | Palette namespace | MongoDB namespace |
| `PIRAEUS_NAMESPACE` | `piraeus-system` | Piraeus/LINSTOR namespace |
| `MONGO_SECRET` | `spectromongosecret` | Secret containing `mongoRootPassword` |
| `MONGO_POD` | `mongo-0` | Pod used for the replica-set query |
| `TARGET_VERSION` | unset | Target VerteX version |
| `OUTPUT_DIR` | `<project>/artifacts/palette-preupgrade-<timestamp>` | Artifact directory |
| `KUBE_CONTEXT` | current context | Explicit kubectl context |
| `VERTEX_API_URL` | detected Traefik endpoint | VerteX base URL without `/system` |
| `VERTEX_API_KEY` | unset | Tenant API key for registry checks |
| `VERTEX_AUTH_TOKEN` | unset | Authorization header for registry checks |
| `INSECURE_TLS` | `false` | Disable registry API certificate validation |
| `CONFIRM_PATH` | `false` | Non-interactive upgrade-path confirmation |
| `CONFIRM_BREAKING` | `false` | Non-interactive breaking-change confirmation |
| `SKIP_ETCD_SNAPSHOT` | `false` | Skip local etcd snapshot creation |
| `NO_COLOR` | `false` | Disable colored output |
| `ZOT_NODE_PORT` | `30003` | Expected Zot NodePort, searched cluster-wide |
| `REGISTRY_MAX_AGE_HOURS` | `48` | Maximum age of a successful registry sync |
| `REGISTRY_RUNNING_WARN_HOURS` | `1` | Warn after a registry remains syncing this long |
| `ETCD_HELPER_IMAGE` | `busybox:1.28` | Image for the read-only etcd transfer helper |
| `DNS_TEST_IMAGE` | `busybox:1.28` | Image for the temporary DNS test pod |
| `UPGRADE_URL` | official upgrade page | Upgrade-path reference displayed to the operator |
| `BREAKING_URL` | official breaking-changes page | Breaking-change reference displayed to the operator |

## Requirements and permissions

The workstation needs:

- Bash
- `kubectl`
- Helm
- Python 3
- `curl`
- `openssl`
- `base64`, `awk`, `sed`, and `grep`
- Optional: `etcdutl` for local snapshot integrity validation

The Kubernetes identity needs permission to read cluster and namespaced health
resources, Secrets, ConfigMaps, storage resources, CRDs, IngressClasses, and
EndpointSlices. Full operation also requires permission to:

- Execute commands in MongoDB and local etcd pods.
- Create and delete the temporary DNS pod.
- Create, wait for, execute in, and delete the etcd helper pod when needed.
- Mount the exact hostPath snapshot file into that helper pod.

Cluster-admin-equivalent access is commonly required for the full workflow.
Air-gapped environments must make `DNS_TEST_IMAGE` and `ETCD_HELPER_IMAGE`
available to the applicable nodes.

## Artifacts

The output directory is created with mode `700`, and generated files inherit a
restrictive umask.

| Artifact | Contents |
|---|---|
| `preupgrade-check.log` | Complete report and detailed command diagnostics |
| `pre-upgrade-values.env` | Context, cluster type/control-plane mode, versions, namespaces, ingress, and recovery values |
| `registry-sync-status.json` | Sanitized registry synchronization details, when checked |
| `etcd-snapshot-*.db` | Local etcd snapshot, when local etcd is available and enabled |
| `secrets-<namespace>.yaml` | Palette management Secrets |
| `configmaps-<namespace>.yaml` | Palette management ConfigMaps |
| `image-pull-secret-*.yaml` | Image-pull Secrets found in Palette-related namespaces |
| `tls-secrets-backup.yaml` | TLS Secrets, when present |
| `linstor-passphrase-backup.yaml` | LINSTOR passphrase, when present |
| `palette-version-info.yaml` | Detected Palette version ConfigMap; prefers `spectro-mgmt-version`, then compatible legacy/generated names |
| `palette-version-snapshot.txt` | Version/release/build excerpts from ConfigMaps |
| `post-upgrade-checklist.md` | Namespace-aware post-upgrade validation checklist |

These files can contain credentials, private keys, and sensitive cluster state.
Do not commit them to source control. Move durable recovery artifacts to approved
encrypted storage and apply your organization's access and retention controls.

## Results and exit codes

The final summary reports `PASS`, `WARN`, `FAIL`, and `UNKNOWN` counts.

| Code | Meaning |
|---|---|
| `0` | No failures or unknown checks; warnings still require review |
| `1` | One or more failures; do not begin the upgrade |
| `2` | Invalid usage, missing prerequisites, or one or more unknown results |

A warning does not change an otherwise successful exit code. A successful exit
is a preflight signal, not authorization to ignore change-management or backup
requirements.

## Recommended workflow

1. Confirm the maintenance window and intended kubectl context.
2. Review the upgrade-path and breaking-change pages.
3. Create and verify the separate MongoDB backup.
4. Run `upgrade-check.sh` with a durable encrypted output directory.
5. Resolve every `FAIL` and `UNKNOWN`; evaluate every `WARN`.
6. Verify the etcd/provider backup and all critical exported Secrets.
7. Copy recovery artifacts to approved off-cluster storage.
8. Perform the upgrade.
9. Complete the generated post-upgrade checklist before closing the window.

## Project layout

```text
upgrade-check-v2/
├── .gitignore
├── upgrade-check.sh                    Main CLI and seven-section workflow
├── artifacts/
│   └── .gitkeep                        Runtime artifact root
├── lib/
│   ├── etcd.sh                         etcd health and snapshot handling
│   ├── kube_inspect.py                 Small Kubernetes JSON queries
│   └── registry_check.py               VerteX registry API checks
├── templates/
│   └── post-upgrade-checklist.md       Generated checklist source
└── README.md
```
# upgrade-check-v2
