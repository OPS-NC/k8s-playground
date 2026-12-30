<!-- i18n -->
**English** · [Français](LISEZ-MOI.md)
<!-- /i18n -->

# 🔎 `trivy-operator/` — continuous security scanner (Aqua Trivy Operator)

> **The detective side of the lab's security.** Trivy Operator scans what runs, in a loop
> (images, configs, secrets, RBAC), and writes its findings into **report CRDs**. Policy
> Reporter's `trivy` plugin surfaces them in the **same UI as Kyverno** → a single security
> dashboard.

## 🎯 Purpose

- Answer "**which CVEs are running here, right now**" without a CI pipeline.
- Complement Kyverno: **Kyverno = preventive** (blocks/mutates/generates at admission),
  **Trivy = detective** (scans what already runs). Both share the Policy Reporter UI.
- Provide the raw material for a "vulnerability management" module: reports per workload, filter
  by severity, fixable CVEs only.

### What is scanned (and what is not)

| CRD | Contents | Status in this lab |
|---|---|---|
| `VulnerabilityReport` | **CVEs** in the workload images | ✅ active |
| `ConfigAuditReport` | **misconfigurations** (Pod Security, best practices) | ✅ active |
| `ExposedSecretReport` | **plaintext secrets** found in the images | ✅ active |
| `RbacAssessmentReport` | overly permissive **RBAC** | ✅ active |
| `InfraAssessmentReport` | configuration of the **node** components | ✅ active |
| `ClusterComplianceReport` | cluster-level **CIS / NSA / PSS** compliance | ✅ active |

> ⚠️ **The node-collector needs a privileged pod — THE thing to know here.** The last two
> scanners go through a `node-collector` pod that bind-mounts `/etc/systemd`, `/lib/systemd`,
> `/etc/kubernetes` and requires `hostPID`. Those paths exist and are readable on the Debian 13
> nodes, so both scanners are enabled in `values.yaml`
> (`infraAssessmentScannerEnabled: true`, `clusterComplianceEnabled: true`). But that pod is
> **not** admissible under PodSecurity `baseline`/`restricted`: kubeadm enforces no level
> cluster-wide by default, so it runs as-is — if you harden admission, label the namespace
> `privileged`. On very small VMs, turning both back to `false` is a legitimate trade-off; the
> image / config / secret / RBAC scans are **not** affected either way.

> ⚠️ **The scans go through a shared server, and that is a correctness fix, not a scale tweak.**
> `operator.builtInTrivyServer: true` adds a `trivy-server` StatefulSet holding the CVE database;
> the scan jobs just send it an image reference. In the chart's default **`Standalone`** mode, the
> operator instead puts **one `trivy` container per container of the scanned workload** inside the
> same scan pod, all mounting the same `/tmp` cache. They race for a single cache lock, the first
> wins and the rest die with `Failed to acquire cache or database lock`. A workload with a sidecar
> then gets a report for **one** of its containers, or none. Nothing looks broken: the reports
> exist, they are just incomplete, so a "0 CRITICAL" would be meaningless. See
> [Pitfalls](#️-pitfalls).

## 📋 Prerequisites

| Prerequisite | Why | Verify |
|---|---|---|
| [`../kyverno/`](../kyverno/README.md) installed | it provides **Policy Reporter + the UI**; without it the script says so and carries on — Trivy runs, but the unified UI has no "trivy" source | `helm -n kyverno status policy-reporter` |
| `longhorn-r1` StorageClass ([`../longhorn/`](../longhorn/README.md)) | the **5Gi PVC of the shared CVE server** (see [Talos vs kubeadm](#-talos-vs-kubeadm)); `require_sc` stops the script if it is missing | `kubectl get sc longhorn-r1` |
| Internet access from the nodes | the server downloads the **CVE database** (once, not once per job) | `kubectl -n trivy-system logs sts/trivy-server` |
| A namespace where the node-collector is admissible | it needs `hostPID` + `hostPath`; kubeadm enforces no PodSecurity level by default | `kubectl -n trivy-system get pods` |

> 💡 **No Longhorn in your lab?** Set `trivy.storageClassEnabled: false` in `values.yaml` and drop
> the `require_sc longhorn-r1` line from the script: the server then keeps its database in an
> `emptyDir` and re-downloads it on every restart. Everything else is unchanged.

## ⚡ Install

Through the repository entry point:
```bash
./install.sh <distro> trivy     # <distro> = talos | kubeadm
```

```bash
./trivy-operator/trivy-operator-up.sh <distro>
```

Versions pinned in the script: chart `aqua/trivy-operator` **`0.34.0`** (app **v0.32.0**) and
`policy-reporter` **`3.9.1`** (`TRIVY_OPERATOR_VERSION` / `POLICY_REPORTER_VERSION` can be
overridden). Idempotent.

## 🧬 Talos vs kubeadm

One difference, driven by `TRIVY_NODE_COLLECTOR` (profiles):

| | Talos | kubeadm |
|---|---|---|
| `operator.infraAssessmentScannerEnabled` | `false` | `true` |
| `operator.clusterComplianceEnabled` | `false` | `true` |
| Why | the `node-collector` pod bind-mounts `/etc/systemd`, `/lib/systemd`, `/etc/kubernetes`: Talos has no systemd and `/` + `/etc` are read-only ⇒ `CreateContainerError: mkdir /etc/systemd: read-only file system` (and a `baseline` PodSecurity rejection on `hostPID` before that) | those paths exist and are readable; the pod runs as-is (no PodSecurity level enforced) |
| Consequence | no "node" reports (infra assessment, cluster compliance) — **image / config / secret / RBAC** scans keep working | full reports, at the cost of one collector pod per node per cycle |

`values.yaml` is shared and encodes the kubeadm case; the script overrides both keys on Talos.
On very small VMs, `TRIVY_NODE_COLLECTOR=false` remains a legitimate trade-off even on kubeadm.

Everything else is **identical on both labs**: the shared CVE server and its `longhorn-r1` PVC,
and the control-plane toleration of the node-collector — inert on Talos (the collector is off
there anyway), kept in the shared file rather than in a profile variable because nothing about it
depends on the distribution.

## 🎓 Guided walkthrough (step by step)

> The commands below are **exactly** what the all-in-one script does, in order.
> Set up your shell first (once per session):
> ```bash
> export KUBECONFIG=../Vagrant-Talos/kubeconfig        # or ../Vagrant-KubeADM/kubeconfig
> export LAB_DOMAIN=talos.lab.example.io               # or your own (see the lab's lab.env)
> ```

### 1. Prerequisite: the UI comes from the kyverno add-on

```bash
helm -n kyverno status policy-reporter >/dev/null && echo "Policy Reporter present"
```

### 2. Trivy Operator — **the last two `--set` flags depend on the distribution**

```bash
helm repo add aqua https://aquasecurity.github.io/helm-charts/ && helm repo update aqua
helm upgrade --install trivy-operator aqua/trivy-operator -n trivy-system --create-namespace \
  --version 0.34.0 \
  --values trivy-operator/values.yaml \
  --set operator.infraAssessmentScannerEnabled=false \   # Talos: false — kubeadm: true
  --set operator.clusterComplianceEnabled=false           # Talos: false — kubeadm: true
kubectl -n trivy-system rollout status deploy/trivy-operator --timeout=180s
kubectl -n trivy-system rollout status statefulset/trivy-server --timeout=300s
```

The StatefulSet comes from `operator.builtInTrivyServer: true` in `values.yaml`; it downloads the
CVE database once and every scan job queries it. Check the switch really happened: the ConfigMap
decides, Helm's output tells you nothing:

```bash
kubectl -n trivy-system get cm trivy-operator-trivy-config \
  -o jsonpath='{.data.trivy\.mode}{" | "}{.data.trivy\.serverURL}{"\n"}'
# expected: ClientServer | http://trivy-service.trivy-system:4954
```

### 3. Wire the Trivy source into the Policy Reporter UI

Same release, same values file as [`../kyverno/`](../kyverno/README.md). It already carries
`plugin.trivy.enabled: true`, so this is a re-apply, not a second configuration:

```bash
helm repo add policy-reporter https://kyverno.github.io/policy-reporter && helm repo update policy-reporter
helm upgrade --install policy-reporter policy-reporter/policy-reporter -n kyverno \
  --version 3.9.1 --values kyverno/policy-reporter-values.yaml
kubectl -n kyverno rollout status deploy/policy-reporter-trivy-plugin --timeout=180s
```

### 4. Let it run, then read the reports (a few minutes)

```bash
kubectl get vulnerabilityreports -A | head
kubectl get configauditreports -A | head
kubectl get exposedsecretreports -A | head
kubectl get rbacassessmentreports -A | head
# kubeadm only ("node" scanners enabled):
kubectl get infraassessmentreports -A ; kubectl get clustercompliancereports
```

### 5. A readable report for a given image

```bash
kubectl get vulnerabilityreports -A -o custom-columns=\
'NS:.metadata.namespace,IMAGE:.report.artifact.repository,CRIT:.report.summary.criticalCount,HIGH:.report.summary.highCount'
echo "UI: https://kyverno.${LAB_DOMAIN}  (source tab \"Trivy\")"
```

## 🔧 What the script does

1. installs **Trivy Operator** in `trivy-system` with `values.yaml`, then waits for **two**
   rollouts: the operator Deployment, and the `trivy-server` StatefulSet that holds the shared
   CVE database;
2. if the `policy-reporter` release exists in `kyverno`, **re-applies** it with that add-on's own
   `../kyverno/policy-reporter-values.yaml` (which already declares the `trivy` plugin);
   otherwise it says so and carries on.

### The `values.yaml` settings

| Setting | Value | Why |
|---|---|---|
| `operator.scanJobsConcurrentLimit` | **1** (default: 10) | **serialized** scans: never a CPU/RAM spike on modest VMs. Serialises the **jobs**, not the containers inside a job — see the cache-lock pitfall |
| `operator.scannerReportTTL` | **30m** | an older report gets re-evaluated → re-scan roughly every 30 min, in waves, then idle |
| `operator.builtInTrivyServer` | **true** (default: `false`) | shared CVE server: the only way to scan **every** container of a multi-container workload (see the callout). ⚠️ this exact key — `trivy.builtInTrivyServer` does not exist |
| `operator.infraAssessmentScannerEnabled` | **true** | the node-collector works on Debian nodes (see the callout) |
| `operator.clusterComplianceEnabled` | **true** | same: compliance aggregates the node data collected above |
| `nodeCollector.tolerations` | control-plane `NoSchedule` | without it the CP's collector stays `Pending` and the control plane is never audited |
| `trivy.mode` | `Standalone` | **fallback only**: `builtInTrivyServer` forces `ClientServer` + `serverURL`. Left here so that turning the server off degrades instead of failing on a missing `serverURL` |
| `trivy.storageClassName` | `longhorn-r1` | the server's 5Gi PVC. A CVE database is reconstructible → 1 replica; without this key it lands on the default SC (`longhorn`, 3 replicas) |
| `trivy.ignoreUnfixed` | **true** | shows only **fixable** CVEs — cuts the noise in a training context |
| `trivy.severity` | `HIGH,CRITICAL` | focus on what you can act on |
| `serviceMonitor.enabled` | **false** | the `ServiceMonitor` CRD does not exist before the observability addon (otherwise the chart fails) |

### Files

| File | Purpose |
|---------|------|
| `values.yaml` | the settings above (shared CVE server, serialized scans, node-collector tolerating the CP, less noise) |
| `trivy-operator-up.sh` | installs Trivy + re-enables Policy Reporter's trivy plugin |

## ✅ Verify

Scans start on their own; the first reports land within a few minutes (one job at a time).

```bash
kubectl -n trivy-system get pods                  # trivy-operator + trivy-server Running (+ ephemeral scan-* jobs)
kubectl -n trivy-system get cm trivy-operator-trivy-config \
  -o jsonpath='{.data.trivy\.mode}{" | "}{.data.trivy\.serverURL}{"\n"}'   # ClientServer | http://trivy-service…
kubectl get vulnerabilityreports -A               # CVEs per workload
kubectl get configauditreports -A                 # config audits
kubectl get exposedsecretreports -A               # exposed secrets
kubectl get rbacassessmentreports -A              # overly permissive RBAC
kubectl -n kyverno get pods | grep trivy-plugin   # policy-reporter-trivy-plugin Running
# unified UI (Kyverno + Trivy): https://kyverno.lab.example.io → "trivy" source
```

**Every** container of a multi-container workload has its own report: one line per sidecar, not
just one per pod:

```bash
# the report name ends with the CONTAINER it covers: a workload with a sidecar must show
# several lines, and its scan pod must read 2/2 (not 1/2 Error)
kubectl get vulnerabilityreports -A --no-headers | awk '{print $1"\t"$2}'
kubectl -n trivy-system logs deploy/trivy-operator | grep -c 'acquire cache or database lock'  # 0
```

Top of the most vulnerable images:

```bash
kubectl get vulnerabilityreports -A -o json | jq -r \
  '.items[] | "\(.report.summary.criticalCount + .report.summary.highCount)\t\(.metadata.namespace)/\(.metadata.name)"' \
  | sort -rn | head
```

## 🧪 Scenarios

### 1. Find the lab's vulnerable images

After a few minutes, the UI ("trivy" source) or the command above lists the **fixable**
HIGH/CRITICAL CVEs per image. Move on to the question that matters: which image to update first,
and to which tag.

### 2. Close the loop, preventive + detective (Kyverno × Trivy)

Trivy **detects** an image on `:latest` or carrying CVEs; Kyverno can **prevent** its admission
(`disallow-latest-tag`, or Cosign signature verification). A clean demo of "I observe → I
prevent". The demo apps in `../envoy-gateway/GW-Example.yml` make perfect guinea pigs (one of
them is on `:latest`).

### 3. Read a `ConfigAuditReport` as a PSS audit

Next to the cluster-wide `ClusterComplianceReport`, `ConfigAuditReport` objects give the
per-workload view: they carry the Pod Security-style checks on every workload.

```bash
kubectl -n kyverno get configauditreports -o json | jq -r \
  '.items[0].report.checks[] | select(.success==false) | "\(.severity)\t\(.checkID)\t\(.title)"'
```

> 💡 **The "CIS compliance scan" scenario works here.** `kubectl get clustercompliancereport`
> lists the `k8s-cis-*`, `k8s-nsa-*`, `k8s-pss-*` definitions shipped by the chart, and their
> `status` **is** populated: the compliance controller is on and the node-collector can read
> `/etc/kubernetes` and the systemd units of the Debian nodes. Expect a few minutes and one
> collector pod per node before the first `status.summary` shows up.

## 📈 Prometheus integration (after the observability addon)

Trivy Operator exposes metrics (vulnerability counters per workload). Once
**kube-prometheus-stack** is installed (the `ServiceMonitor` CRD is present), set
`serviceMonitor.enabled: true` in `values.yaml` and re-run the script: the counters become
scrapable and alertable. See [`../observability/`](../observability/README.md).

## ⚠️ Pitfalls

- **Ghost reports after turning the node-collector off.** If you set
  `infraAssessmentScannerEnabled`/`clusterComplianceEnabled` back to `false`, the
  `InfraAssessmentReport` and `ClusterComplianceReport` objects already written **stay stored,
  frozen**. They give the illusion of an active scan. Clean them up if you want an honest state:
  `kubectl delete infraassessmentreports -A --all`.
- **`operator.builtInTrivyServer`, never `trivy.builtInTrivyServer`.** The second one does not
  exist in this chart. Helm accepts `--set trivy.builtInTrivyServer=true` **without a single
  warning**, writes an unused key, and nothing changes: the mode stays `Standalone`, no server is
  created. The only thing that settles it is the ConfigMap
  (`kubectl -n trivy-system get cm trivy-operator-trivy-config -o jsonpath='{.data.trivy\.mode}'`).
- **Half-scanned multi-container workloads** — the failure this component's defaults exist to
  prevent. In `Standalone` mode the scan pod runs one `trivy` container per container of the
  target, all sharing the same `/tmp` cache; they race for one lock and only the winner produces
  a report:
  ```
  ERROR  Failed to acquire cache or database lock
  FATAL  unable to initialize fs cache: cache may be in use by another process: timeout
  ```
  Symptoms: a `scan-vulnerabilityreport-*` pod stuck at `1/2 Error`, and reports that exist but
  **never cover the sidecars** — a Deployment with two sidecars can end up with zero. Nothing
  fails loudly, so a "0 CRITICAL" reads as good news when it only means "not scanned".
  `scanJobsConcurrentLimit: 1` does **not** help: it serialises jobs, not the containers inside
  one. The fix is `operator.builtInTrivyServer: true` (on by default here).
- **The `node-collector` of a tainted node stays `Pending`, and looks like it is flapping.** The
  collector is pinned to its node by a `nodeSelector`, so it must tolerate that node's taints;
  kubeadm taints the control plane `node-role.kubernetes.io/control-plane:NoSchedule`. Without a
  toleration: `FailedScheduling: 1 node(s) had untolerated taint(s)`, and the operator **recreates
  the pod in a loop** with a new suffix each time — so it seems to appear and disappear rather
  than stay stuck, and the control plane is silently never audited. `nodeCollector.tolerations`
  in `values.yaml` covers the CP; add your own keys if you taint other nodes.
- **Scan jobs `Pending` / OOM** → concurrency is already at 1 and the CVE database is no longer
  downloaded per job; add RAM, or stretch `scannerReportTTL`.
- **No reports after 10 min** → `kubectl -n trivy-system logs sts/trivy-server` first (the
  database download happens there now), then `logs deploy/trivy-operator`. It is almost always
  the CVE database failing to download (network, registry, Docker Hub rate-limit).
- **`require_sc longhorn-r1` refuses to start** → either install
  [`../longhorn/`](../longhorn/README.md), or switch the server to an `emptyDir`
  (`trivy.storageClassEnabled: false`) and drop the check.
- **Too much noise** → `trivy.severity` and `trivy.ignoreUnfixed` are the two knobs; conversely,
  set `severity: "LOW,MEDIUM,HIGH,CRITICAL"` for a "show everything" demo.
- **Scanning eats network and CPU in waves** (`scannerReportTTL: 30m`). On a loaded lab, stretch
  the TTL (`24h`) rather than disabling the operator.

## 📚 References

- [Trivy Operator — documentation](https://aquasecurity.github.io/trivy-operator/latest/)
- [`aquasecurity/k8s-node-collector`](https://github.com/aquasecurity/k8s-node-collector) — the
  component behind the two node scanners (look at its `hostPath` mounts and its `hostPID`)
- [Policy Reporter — Trivy plugin](https://kyverno.github.io/policy-reporter/)
- [`../kyverno/README.md`](../kyverno/README.md) — the **preventive** side, and the shared UI
