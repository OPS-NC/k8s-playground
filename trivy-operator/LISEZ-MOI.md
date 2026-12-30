<!-- i18n -->
[English](README.md) · **Français**
<!-- /i18n -->

# 🔎 `trivy-operator/` — scanner de sécurité continu (Aqua Trivy Operator)

> **Le volet détectif de la sécurité du lab.** Trivy Operator scanne en boucle ce qui tourne
> (images, configs, secrets, RBAC) et écrit ses conclusions dans des **CRD de rapport**. Le
> plugin `trivy` de Policy Reporter les remonte dans la **même UI que Kyverno** → un seul
> tableau de bord sécurité.

## 🎯 À quoi ça sert

- Répondre à « **quelles CVE tournent chez moi, maintenant** » sans pipeline CI.
- Compléter Kyverno : **Kyverno = préventif** (bloque/mute/génère à l'admission),
  **Trivy = détectif** (scanne l'existant). Les deux partagent l'UI Policy Reporter.
- Fournir la matière d'un module « gestion des vulnérabilités » : rapports par workload, filtre
  par sévérité, CVE corrigeables uniquement.

### Ce qui est scanné (et ce qui ne l'est pas)

| CRD | Contenu | État dans ce lab |
|---|---|---|
| `VulnerabilityReport` | **CVE** des images des workloads | ✅ actif |
| `ConfigAuditReport` | **mauvaises configs** (Pod Security, bonnes pratiques) | ✅ actif |
| `ExposedSecretReport` | **secrets en clair** trouvés dans les images | ✅ actif |
| `RbacAssessmentReport` | **RBAC** trop permissif | ✅ actif |
| `InfraAssessmentReport` | configuration des composants du **node** | ✅ actif |
| `ClusterComplianceReport` | conformité **CIS / NSA / PSS** au niveau cluster | ✅ actif |

> ⚠️ **Le node-collector demande un pod privilégié — c'est LE point à connaître ici.** Les
> deux derniers scanners passent par un pod `node-collector` qui bind-monte `/etc/systemd`,
> `/lib/systemd`, `/etc/kubernetes` et exige `hostPID`. Ces chemins existent et sont lisibles
> sur les nodes Debian 13 : les deux scanners sont donc **activés** dans `values.yaml`
> (`infraAssessmentScannerEnabled: true`, `clusterComplianceEnabled: true`). Mais ce pod n'est
> **pas** admissible sous PodSecurity `baseline`/`restricted` : kubeadm n'applique aucun niveau
> au niveau cluster par défaut, il passe donc tel quel — si tu durcis l'admission, étiquette le
> namespace en `privileged`. Sur des VM très modestes, les repasser à `false` reste un
> arbitrage légitime ; les scans images / config / secrets / RBAC ne sont **pas** affectés.

> ⚠️ **Les scans passent par un serveur partagé, et c'est une correction de justesse, pas un
> réglage d'échelle.** `operator.builtInTrivyServer: true` ajoute un StatefulSet `trivy-server`
> qui détient la base de CVE ; les jobs de scan ne font que lui envoyer une référence d'image.
> Dans le mode **`Standalone`** par défaut du chart, l'operator crée au contraire **un conteneur
> `trivy` par conteneur du workload scanné** dans le même pod de scan, tous montant le même cache
> `/tmp` : ils se disputent un unique verrou, le premier gagne, les autres meurent sur
> `Failed to acquire cache or database lock`. Un workload avec un sidecar n'obtient alors un
> rapport que pour **un** de ses conteneurs, voire aucun. Rien n'a l'air cassé : les rapports
> existent, ils sont juste incomplets : un « 0 CRITICAL » ne voudrait donc rien dire. Voir les
> [Pièges](#️-pièges).

## 📋 Prérequis

| Prérequis | Pourquoi | Vérifier |
|---|---|---|
| [`../kyverno/`](../kyverno/LISEZ-MOI.md) installé | il fournit **Policy Reporter + l'UI** ; sans lui le script le signale et continue — Trivy tourne, mais l'UI unifiée n'a pas la source « trivy » | `helm -n kyverno status policy-reporter` |
| StorageClass `longhorn-r1` ([`../longhorn/`](../longhorn/LISEZ-MOI.md)) | le **PVC de 5Gi du serveur de CVE partagé** (cf. [Talos vs kubeadm](#-talos-vs-kubeadm)) ; `require_sc` arrête le script s'il manque | `kubectl get sc longhorn-r1` |
| Accès Internet depuis les nodes | le serveur télécharge la **base de CVE** (une fois, et non une fois par job) | `kubectl -n trivy-system logs sts/trivy-server` |
| Un namespace où le node-collector est admissible | il exige `hostPID` + des `hostPath` ; kubeadm n'applique aucun niveau PodSecurity par défaut | `kubectl -n trivy-system get pods` |

> 💡 **Pas de Longhorn dans ton lab ?** Mets `trivy.storageClassEnabled: false` dans `values.yaml`
> et retire la ligne `require_sc longhorn-r1` du script : le serveur garde alors sa base dans un
> `emptyDir` et la retélécharge à chaque redémarrage. Rien d'autre ne change.

## ⚡ Installation

Via le point d'entrée du dépôt :
```bash
./install.sh <distro> trivy     # <distro> = talos | kubeadm
```

```bash
./trivy-operator/trivy-operator-up.sh <distro>
```

Versions épinglées dans le script : chart `aqua/trivy-operator` **`0.34.0`** (app **v0.32.0**) et
`policy-reporter` **`3.9.1`** (`TRIVY_OPERATOR_VERSION` / `POLICY_REPORTER_VERSION`
surchargeables). Idempotent.

## 🧬 Talos vs kubeadm

Une différence, portée par `TRIVY_NODE_COLLECTOR` (profils) :

| | Talos | kubeadm |
|---|---|---|
| `operator.infraAssessmentScannerEnabled` | `false` | `true` |
| `operator.clusterComplianceEnabled` | `false` | `true` |
| Pourquoi | le pod `node-collector` bind-monte `/etc/systemd`, `/lib/systemd`, `/etc/kubernetes` : Talos n'a pas de systemd et `/` + `/etc` sont en lecture seule ⇒ `CreateContainerError: mkdir /etc/systemd: read-only file system` (et refus PodSecurity `baseline` sur `hostPID` avant même ça) | ces chemins existent et sont lisibles ; le pod passe tel quel (aucun niveau PodSecurity appliqué) |
| Conséquence | pas de rapports « node » (infra assessment, cluster compliance) — les scans **images / config / secrets / RBAC** continuent normalement | rapports complets, au prix d'un pod de collecte par node à chaque cycle |

`values.yaml` est commun et porte le cas kubeadm ; le script surcharge les deux clés sur Talos.
Sur des VM très modestes, `TRIVY_NODE_COLLECTOR=false` reste un arbitrage légitime même sur
kubeadm.

Tout le reste est **identique sur les deux labs** : le serveur de CVE partagé et son PVC
`longhorn-r1`, ainsi que la tolération control-plane du node-collector — inerte sur Talos (le
collecteur y est de toute façon coupé), gardée dans le fichier commun plutôt que dans une variable
de profil parce que rien là-dedans ne dépend de la distribution.

## 🎓 Pas à pas guidé (formation)

> Les commandes ci-dessous sont **exactement** ce que fait le script tout-en-un, dans
> l'ordre. Prépare d'abord l'environnement (une fois par session) :
> ```bash
> export KUBECONFIG=../Vagrant-Talos/kubeconfig        # ou ../Vagrant-KubeADM/kubeconfig
> export LAB_DOMAIN=talos.lab.example.io               # ou ton domaine (cf. lab.env du lab)
> ```

### 1. Prérequis : l'UI vient de l'addon kyverno

```bash
helm -n kyverno status policy-reporter >/dev/null && echo "Policy Reporter présent"
```

### 2. Trivy Operator — **les deux derniers `--set` dépendent de la distribution**

```bash
helm repo add aqua https://aquasecurity.github.io/helm-charts/ && helm repo update aqua
helm upgrade --install trivy-operator aqua/trivy-operator -n trivy-system --create-namespace \
  --version 0.34.0 \
  --values trivy-operator/values.yaml \
  --set operator.infraAssessmentScannerEnabled=false \   # Talos : false — kubeadm : true
  --set operator.clusterComplianceEnabled=false           # Talos : false — kubeadm : true
kubectl -n trivy-system rollout status deploy/trivy-operator --timeout=180s
kubectl -n trivy-system rollout status statefulset/trivy-server --timeout=300s
```

Le StatefulSet vient de `operator.builtInTrivyServer: true` dans `values.yaml` ; il télécharge la
base de CVE une fois et chaque job de scan l'interroge. Vérifie que la bascule a bien eu lieu :
c'est la ConfigMap qui tranche, la sortie de Helm ne dit rien.

```bash
kubectl -n trivy-system get cm trivy-operator-trivy-config \
  -o jsonpath='{.data.trivy\.mode}{" | "}{.data.trivy\.serverURL}{"\n"}'
# attendu : ClientServer | http://trivy-service.trivy-system:4954
```

### 3. Brancher la source Trivy dans l'UI Policy Reporter

Même release et même fichier de valeurs que [`../kyverno/`](../kyverno/LISEZ-MOI.md). Il porte
déjà `plugin.trivy.enabled: true`, c'est donc une réapplication, pas une seconde configuration :

```bash
helm repo add policy-reporter https://kyverno.github.io/policy-reporter && helm repo update policy-reporter
helm upgrade --install policy-reporter policy-reporter/policy-reporter -n kyverno \
  --version 3.9.1 --values kyverno/policy-reporter-values.yaml
kubectl -n kyverno rollout status deploy/policy-reporter-trivy-plugin --timeout=180s
```

### 4. Laisser tourner, puis lire les rapports (quelques minutes)

```bash
kubectl get vulnerabilityreports -A | head
kubectl get configauditreports -A | head
kubectl get exposedsecretreports -A | head
kubectl get rbacassessmentreports -A | head
# kubeadm uniquement (scanners « node » activés) :
kubectl get infraassessmentreports -A ; kubectl get clustercompliancereports
```

### 5. Un rapport lisible pour une image donnée

```bash
kubectl get vulnerabilityreports -A -o custom-columns=\
'NS:.metadata.namespace,IMAGE:.report.artifact.repository,CRIT:.report.summary.criticalCount,HIGH:.report.summary.highCount'
echo "UI : https://kyverno.${LAB_DOMAIN}  (onglet source « Trivy »)"
```

## 🔧 Ce que fait le script

1. installe **Trivy Operator** dans `trivy-system` avec `values.yaml`, puis attend **deux**
   rollouts : le Deployment de l'operator, et le StatefulSet `trivy-server` qui détient la base
   de CVE partagée ;
2. si la release `policy-reporter` existe dans `kyverno`, la **réapplique** avec le
   `../kyverno/policy-reporter-values.yaml` de cet addon (qui déclare déjà le plugin `trivy`) ;
   sinon il l'annonce et continue.

### Les réglages de `values.yaml`

| Réglage | Valeur | Pourquoi |
|---|---|---|
| `operator.scanJobsConcurrentLimit` | **1** (défaut : 10) | scans **sérialisés** : jamais de pic CPU/RAM sur des VM modestes. Sérialise les **jobs**, pas les conteneurs d'un même job — cf. le piège du verrou de cache |
| `operator.scannerReportTTL` | **30m** | un rapport plus vieux est ré-évalué → re-scan ~toutes les 30 min, par vagues, puis repos |
| `operator.builtInTrivyServer` | **true** (défaut : `false`) | serveur de CVE partagé : le seul moyen de scanner **tous** les conteneurs d'un workload multi-conteneurs (voir l'encart). ⚠️ cette clé exactement — `trivy.builtInTrivyServer` n'existe pas |
| `operator.infraAssessmentScannerEnabled` | **true** | le node-collector fonctionne sur des nodes Debian (voir l'encart) |
| `operator.clusterComplianceEnabled` | **true** | idem : la conformité agrège les données de node collectées ci-dessus |
| `nodeCollector.tolerations` | control-plane `NoSchedule` | sans elle, le collecteur du CP reste `Pending` et le control plane n'est jamais audité |
| `trivy.mode` | `Standalone` | **valeur de repli uniquement** : `builtInTrivyServer` force `ClientServer` + `serverURL`. Laissée ici pour que couper le serveur dégrade au lieu d'échouer sur un `serverURL` manquant |
| `trivy.storageClassName` | `longhorn-r1` | le PVC de 5Gi du serveur. Une base de CVE est reconstructible → 1 réplica ; sans cette clé il part sur la SC par défaut (`longhorn`, 3 réplicas) |
| `trivy.ignoreUnfixed` | **true** | n'affiche que les CVE **corrigeables** — réduit le bruit en formation |
| `trivy.severity` | `HIGH,CRITICAL` | on se concentre sur ce sur quoi on peut agir |
| `serviceMonitor.enabled` | **false** | le CRD `ServiceMonitor` n'existe pas avant l'addon observability (sinon le chart échoue) |

### Fichiers

| Fichier | Rôle |
|---------|------|
| `values.yaml` | les réglages ci-dessus (serveur de CVE partagé, scans sérialisés, node-collector tolérant le CP, bruit réduit) |
| `trivy-operator-up.sh` | installe Trivy + réactive le plugin trivy de Policy Reporter |

## ✅ Vérifier

Les scans démarrent seuls ; les premiers rapports arrivent en quelques minutes (un job à la fois).

```bash
kubectl -n trivy-system get pods                  # trivy-operator + trivy-server Running (+ jobs scan-* éphémères)
kubectl -n trivy-system get cm trivy-operator-trivy-config \
  -o jsonpath='{.data.trivy\.mode}{" | "}{.data.trivy\.serverURL}{"\n"}'   # ClientServer | http://trivy-service…
kubectl get vulnerabilityreports -A               # CVE par workload
kubectl get configauditreports -A                 # audits de config
kubectl get exposedsecretreports -A               # secrets exposés
kubectl get rbacassessmentreports -A              # RBAC trop permissif
kubectl -n kyverno get pods | grep trivy-plugin   # policy-reporter-trivy-plugin Running
# UI unifiée (Kyverno + Trivy) : https://kyverno.lab.example.io → source « trivy »
```

**Chaque** conteneur d'un workload multi-conteneurs a son propre rapport : une ligne par sidecar,
pas une seule par pod :

```bash
# le nom du rapport se termine par le CONTENEUR couvert : un workload avec un sidecar doit
# afficher plusieurs lignes, et son pod de scan lire 2/2 (pas 1/2 Error)
kubectl get vulnerabilityreports -A --no-headers | awk '{print $1"\t"$2}'
kubectl -n trivy-system logs deploy/trivy-operator | grep -c 'acquire cache or database lock'  # 0
```

Top des images les plus vulnérables :

```bash
kubectl get vulnerabilityreports -A -o json | jq -r \
  '.items[] | "\(.report.summary.criticalCount + .report.summary.highCount)\t\(.metadata.namespace)/\(.metadata.name)"' \
  | sort -rn | head
```

## 🧪 Scénarios

### 1. Trouver les images vulnérables du lab

Après quelques minutes, l'UI (source « trivy ») ou la commande ci-dessus listent les CVE
HIGH/CRITICAL **corrigeables** par image. Enchaîne sur la question qui compte : quelle image
mettre à jour en premier, et à quel tag.

### 2. Boucler préventif + détectif (Kyverno × Trivy)

Trivy **détecte** une image en `:latest` ou porteuse de CVE ; Kyverno peut **empêcher** son
admission (`disallow-latest-tag`, ou vérification de signature Cosign). Démonstration nette du
« je constate → j'empêche ». Les apps de démo de `../envoy-gateway/GW-Example.yml` font de
parfaits cobayes (l'une est en `:latest`).

### 3. Lire un `ConfigAuditReport` comme un audit PSS

À côté du `ClusterComplianceReport` (vue cluster), les `ConfigAuditReport` donnent la vue
par workload : ils portent les contrôles de type Pod Security sur chaque workload.

```bash
kubectl -n kyverno get configauditreports -o json | jq -r \
  '.items[0].report.checks[] | select(.success==false) | "\(.severity)\t\(.checkID)\t\(.title)"'
```

> 💡 **Le scénario « scan de conformité CIS » fonctionne ici.**
> `kubectl get clustercompliancereport` liste les définitions `k8s-cis-*`, `k8s-nsa-*`,
> `k8s-pss-*` livrées par le chart, et leur `status` **est** alimenté : le contrôleur de
> conformité est actif et le node-collector peut lire `/etc/kubernetes` et les unités systemd
> des nodes Debian. Compte quelques minutes et un pod collecteur par node avant le premier
> `status.summary`.

## 📈 Intégration Prometheus (après l'addon observability)

Trivy Operator expose des métriques (compteurs de vulnérabilités par workload). Une fois
**kube-prometheus-stack** installé (CRD `ServiceMonitor` présent), passe
`serviceMonitor.enabled: true` dans `values.yaml` puis relance le script : les compteurs
deviennent scrapables et alertables. Voir [`../observability/`](../observability/LISEZ-MOI.md).

## ⚠️ Pièges

- **Rapports fantômes après avoir coupé le node-collector.** Si tu repasses
  `infraAssessmentScannerEnabled`/`clusterComplianceEnabled` à `false`, les
  `InfraAssessmentReport` et les `ClusterComplianceReport` déjà écrits **restent en base, figés**.
  Ils donnent l'illusion d'un scan actif. À nettoyer si tu veux un état honnête :
  `kubectl delete infraassessmentreports -A --all`.
- **`operator.builtInTrivyServer`, jamais `trivy.builtInTrivyServer`.** La seconde n'existe pas
  dans ce chart. Helm accepte `--set trivy.builtInTrivyServer=true` **sans le moindre
  avertissement**, écrit une clé inutilisée, et rien ne change : le mode reste `Standalone`, aucun
  serveur n'est créé. La seule chose qui tranche est la ConfigMap
  (`kubectl -n trivy-system get cm trivy-operator-trivy-config -o jsonpath='{.data.trivy\.mode}'`).
- **Workloads multi-conteneurs scannés à moitié** — la panne que les défauts de ce composant
  existent pour éviter. En mode `Standalone`, le pod de scan lance un conteneur `trivy` par
  conteneur de la cible, tous partageant le même cache `/tmp` ; ils se disputent un seul verrou et
  seul le gagnant produit un rapport :
  ```
  ERROR  Failed to acquire cache or database lock
  FATAL  unable to initialize fs cache: cache may be in use by another process: timeout
  ```
  Symptômes : un pod `scan-vulnerabilityreport-*` bloqué en `1/2 Error`, et des rapports qui
  existent mais **ne couvrent jamais les sidecars** — un Deployment à deux sidecars peut finir à
  zéro rapport. Rien n'échoue bruyamment : un « 0 CRITICAL » ressemble à une bonne nouvelle alors
  qu'il signifie « pas scanné ». `scanJobsConcurrentLimit: 1` **n'y change rien** : il sérialise
  les jobs, pas les conteneurs d'un même job. Le correctif est
  `operator.builtInTrivyServer: true` (activé par défaut ici).
- **Le `node-collector` d'un node taint-é reste `Pending`, et semble clignoter.** Le collecteur
  est épinglé à son node par un `nodeSelector` : il doit donc tolérer les taints de ce node, et
  kubeadm taint le control plane en `node-role.kubernetes.io/control-plane:NoSchedule`. Sans
  tolération : `FailedScheduling: 1 node(s) had untolerated taint(s)`, et l'operator **recrée le
  pod en boucle** avec un nouveau suffixe à chaque fois — il a donc l'air d'apparaître et de
  disparaître plutôt que d'être bloqué, et le control plane n'est silencieusement jamais audité.
  `nodeCollector.tolerations` dans `values.yaml` couvre le CP ; ajoute tes propres clés si tu
  taintes d'autres nodes.
- **Jobs de scan en `Pending` / OOM** → la concurrence est déjà à 1 et la base de CVE n'est plus
  téléchargée par job ; ajoute de la RAM, ou allonge `scannerReportTTL`.
- **Pas de rapports après 10 min** → `kubectl -n trivy-system logs sts/trivy-server` d'abord
  (c'est là que se fait désormais le téléchargement de la base), puis
  `logs deploy/trivy-operator`. C'est presque toujours la base de CVE qui n'arrive pas à se
  télécharger (réseau, registre, rate-limit Docker Hub).
- **`require_sc longhorn-r1` refuse de démarrer** → soit installe
  [`../longhorn/`](../longhorn/LISEZ-MOI.md), soit bascule le serveur sur un `emptyDir`
  (`trivy.storageClassEnabled: false`) et retire le contrôle.
- **Bruit trop important** → `trivy.severity` et `trivy.ignoreUnfixed` sont les deux
  molettes ; à l'inverse, mettre `severity: "LOW,MEDIUM,HIGH,CRITICAL"` pour une démo « tout voir ».
- **Le scan consomme du réseau et du CPU par vagues** (`scannerReportTTL: 30m`). Sur un lab
  chargé, allonger le TTL (`24h`) plutôt que de désactiver l'operator.

## 📚 Références

- [Trivy Operator — documentation](https://aquasecurity.github.io/trivy-operator/latest/)
- [`aquasecurity/k8s-node-collector`](https://github.com/aquasecurity/k8s-node-collector) — le
  composant derrière les deux scanners « node » (voir ses montages `hostPath` et son `hostPID`)
- [Policy Reporter — plugin Trivy](https://kyverno.github.io/policy-reporter/)
- [`../kyverno/LISEZ-MOI.md`](../kyverno/LISEZ-MOI.md) — le volet **préventif**, et l'UI partagée
