# Helm Releases, Charts, and GUI Deployment Tools for O-RAN SMO

## Question 1: Is Helm 'Release' Different from Helm 'Chart'?

### Short Answer
**Yes, they are completely different concepts.**

---

### Detailed Explanation

#### Helm Chart (Template/Package)
A **Helm chart** is like a **blueprint** or **template package**. It's a collection of files that describe a set of Kubernetes resources.

**Chart Structure**:
```
chart-name/
├── Chart.yaml          # Metadata (name, version, dependencies)
├── values.yaml         # Default configuration values
├── templates/          # Kubernetes manifest templates
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── configmap.yaml
│   └── _helpers.tpl    # Template helpers
├── charts/             # Dependent charts (subcharts)
│   ├── subchart1/
│   └── subchart2/
└── README.md
```

**Characteristics**:
- **Static**: Just files on disk or in a repository
- **Reusable**: Can be installed multiple times
- **Versioned**: Has a version number (e.g., 14.0.0)
- **Shareable**: Can be packaged as .tgz and distributed

**Example - ONAP Chart**:
```
onap/                        # Chart name
├── Chart.yaml              # name: onap, version: 14.0.0
├── values.yaml             # Default values for all components
├── templates/              # Parent chart templates (minimal)
└── charts/                 # Subcharts
    ├── sdnc/               # SDNC subchart
    ├── cps/                # CPS subchart
    ├── policy/             # Policy subchart
    ├── strimzi/            # Strimzi subchart
    └── mariadb-galera/     # MariaDB subchart
```

**Location**: Charts exist in:
- Local filesystem: `/path/to/chart`
- Chart repositories: `oran-snapshot/onap`, `bitnami/redis`
- OCI registries: `oci://registry.example.com/charts/app`

---

#### Helm Release (Deployed Instance)
A **Helm release** is an **instance** of a chart that has been **deployed** to a Kubernetes cluster.

**Characteristics**:
- **Active**: Running in a Kubernetes cluster
- **Named**: Has a unique release name (e.g., `dev-onap`, `prod-onap`)
- **Stateful**: Stores configuration, history, and metadata
- **Tracked**: Managed by Helm (can be upgraded, rolled back, deleted)
- **Cluster-bound**: Exists within a specific namespace

**Release Metadata Storage**:
Helm stores release information in Kubernetes:
- **Helm 2**: ConfigMaps in kube-system namespace
- **Helm 3**: Secrets in the same namespace as the release

**Example - Release Metadata**:
```yaml
# Kubernetes Secret: sh.helm.release.v1.dev-onap.v1
apiVersion: v1
kind: Secret
metadata:
  name: sh.helm.release.v1.dev-onap.v1
  namespace: onap
  labels:
    name: dev-onap
    owner: helm
    status: deployed
    version: "1"
type: helm.sh/release.v1
data:
  release: <base64-encoded release data>
  # Contains:
  # - Chart used
  # - Values provided
  # - Rendered Kubernetes manifests
  # - Release status (deployed/failed/pending)
  # - Release history
```

**Release History**:
```bash
# Each upgrade creates a new version
helm list -n onap
# NAME       NAMESPACE  REVISION  STATUS    CHART         
# dev-onap   onap       3         deployed  onap-14.0.0

helm history dev-onap -n onap
# REVISION  STATUS      CHART         DESCRIPTION
# 1         superseded  onap-14.0.0   Initial install
# 2         superseded  onap-14.0.0   Upgrade with new values
# 3         deployed    onap-14.0.0   Rollback to revision 1
```

---

### Analogy

| Concept | Chart | Release |
|---------|-------|---------|
| **Analogy** | Docker Image | Docker Container |
| **Nature** | Template/Blueprint | Running Instance |
| **Location** | Repository/Filesystem | Kubernetes Cluster |
| **Reusability** | Can create many releases | Unique instance |
| **State** | Static files | Active, has runtime state |
| **Lifecycle** | Version, publish, store | Install, upgrade, rollback, delete |

**Example**:
```bash
# 1. Chart (template) - exists in repository
Chart: bitnami/redis version 17.0.0

# 2. Multiple releases (instances) from same chart
Release 1: "my-cache" (namespace: cache) - using bitnami/redis
Release 2: "session-store" (namespace: web) - using bitnami/redis
Release 3: "queue" (namespace: jobs) - using bitnami/redis

# Same chart, three different running instances with different configs
```

---

### Key Differences

| Aspect | Chart | Release |
|--------|-------|---------|
| **What is it?** | Package of templates | Deployed instance |
| **Where does it exist?** | Chart repo or filesystem | Kubernetes cluster |
| **Can you have multiple?** | Yes (different versions) | Yes (different names/namespaces) |
| **Has configuration?** | Default values.yaml | Merged values + overrides |
| **Has state?** | No | Yes (deployed, failed, pending) |
| **Can be upgraded?** | No (charts are versioned) | Yes (using same or different chart version) |
| **Lifecycle operations** | Package, version, publish | Install, upgrade, rollback, uninstall |

---

### ONAP Example

**Chart**:
```bash
# The ONAP chart package
Chart name: onap
Chart version: 14.0.0
Location: oran-snapshot/onap or local/onap
```

**Releases** (multiple instances from same chart):
```bash
# Development instance
Release name: dev-onap
Namespace: onap
Chart: onap-14.0.0
Values: dev-values.yaml

# Test instance
Release name: test-onap
Namespace: onap-test
Chart: onap-14.0.0
Values: test-values.yaml

# Production instance
Release name: prod-onap
Namespace: onap-prod
Chart: onap-14.0.0
Values: prod-values.yaml
```

Same chart (blueprint), three different releases (running instances).

---

## Question 2: When Running `helm deploy --debug onap oran-snapshot/onap --namespace onap`, Does It Create a Release or Is the Release Already Created in the Helm Repo?

### Short Answer
**It CREATES new releases.** Releases are NEVER stored in Helm repositories - only charts are stored there.

---

### Detailed Explanation

#### What's in the Helm Repository?

**Helm Repository** (`oran-snapshot`):
```
oran-snapshot/
├── index.yaml              # Chart index (metadata)
└── charts/
    ├── onap-14.0.0.tgz    # Chart package (just templates and files)
    ├── onap-13.0.0.tgz    # Older version
    └── nonrtric-1.0.0.tgz # Another chart
```

**Chart package contents** (`onap-14.0.0.tgz`):
```
onap/
├── Chart.yaml          # Metadata only
├── values.yaml         # Default values only
├── templates/          # Template files only
└── charts/             # Subchart packages only
```

**What's NOT in the repository**:
- ❌ No releases
- ❌ No deployed instances
- ❌ No runtime state
- ❌ No Kubernetes resources
- ❌ No ConfigMaps/Secrets

---

#### What Happens When You Run the Command?

```bash
helm deploy --debug onap oran-snapshot/onap --namespace onap
```

**Step-by-step execution**:

**Step 1: Download Chart from Repository**
```bash
# Helm downloads the chart package from oran-snapshot repository
# Location: oran-snapshot/onap (version: latest or specified)
# Downloads to: ~/.cache/helm/repository/onap-14.0.0.tgz
```

**Step 2: Extract Chart**
```bash
# Extracts chart to temporary location
# ~/.cache/helm/repository/onap/
```

**Step 3: Deploy Plugin Creates Parent Release**
```bash
# Plugin runs (internally):
helm install onap ./onap \
  --namespace onap \
  --set sdnc.enabled=false \
  --set cps.enabled=false \
  --set policy.enabled=false \
  # ... disable all subcharts

# This CREATES a new Helm release named "onap"
# Stores release metadata in Kubernetes Secret:
# sh.helm.release.v1.onap.v1
```

**Step 4: Deploy Plugin Creates Subchart Releases**
```bash
# For each enabled component, plugin runs:

helm install onap-sdnc ./onap/charts/sdnc --namespace onap
# CREATES release: onap-sdnc
# Stores in Secret: sh.helm.release.v1.onap-sdnc.v1

helm install onap-cps ./onap/charts/cps --namespace onap
# CREATES release: onap-cps
# Stores in Secret: sh.helm.release.v1.onap-cps.v1

helm install onap-policy ./onap/charts/policy --namespace onap
# CREATES release: onap-policy
# Stores in Secret: sh.helm.release.v1.onap-policy.v1

# ... and so on for each component
```

**Step 5: Kubernetes Resources Created**
```bash
# Each release creates actual Kubernetes resources:
# - Deployments
# - Services
# - ConfigMaps (for app config, not Helm metadata)
# - Secrets
# - StatefulSets
# - etc.
```

---

#### Verification

**Before running command**:
```bash
helm list -n onap
# NAME  NAMESPACE  REVISION  STATUS  CHART

# No releases exist
```

**After running command**:
```bash
helm list -n onap
# NAME             NAMESPACE  REVISION  STATUS    CHART
# onap             onap       1         deployed  onap-14.0.0
# onap-sdnc        onap       1         deployed  sdnc-14.0.0
# onap-cps         onap       1         deployed  cps-14.0.0
# onap-policy      onap       1         deployed  policy-14.0.0
# onap-strimzi     onap       1         deployed  strimzi-14.0.0
# onap-mariadb     onap       1         deployed  mariadb-galera-14.0.0

# Multiple releases CREATED from the chart
```

**Check Kubernetes Secrets**:
```bash
kubectl get secrets -n onap | grep helm.release
# sh.helm.release.v1.onap.v1
# sh.helm.release.v1.onap-sdnc.v1
# sh.helm.release.v1.onap-cps.v1
# sh.helm.release.v1.onap-policy.v1
# sh.helm.release.v1.onap-strimzi.v1
# sh.helm.release.v1.onap-mariadb.v1

# Each release has its own metadata Secret
```

---

### Key Takeaway

**Helm repositories store CHARTS (templates)**
- Charts are static packages
- No runtime information
- No deployed state

**Helm releases are CREATED during deployment**
- Stored in Kubernetes (Secrets)
- Track deployment state
- Manage runtime configuration

**The command creates releases FROM the chart in the repository**

```
Repository (oran-snapshot)     Kubernetes Cluster (onap namespace)
┌──────────────────────┐       ┌──────────────────────────────────┐
│                      │       │                                  │
│  Chart: onap-14.0.0  │ ───>  │  Release: onap (newly created)   │
│  (just templates)    │ deploy│  Release: onap-sdnc (created)    │
│                      │       │  Release: onap-cps (created)     │
└──────────────────────┘       │  Release: onap-policy (created)  │
                               │  + Kubernetes resources running  │
                               └──────────────────────────────────┘
```

---

## Question 3: Can I Use Devtron (or Similar GUI Tool) to Deploy SMO?

### Short Answer
**Partially possible, but with significant challenges due to the custom Helm deploy plugin dependency.**

---

### Current State: Challenges with GUI Tools

#### Challenge 1: Custom Helm Plugin Dependency

**The Problem**:
- O-RAN SMO installation **requires** the custom `helm deploy` plugin
- Most GUI tools (Devtron, ArgoCD, Rancher, etc.) use **standard Helm**
- They don't natively support custom Helm plugins

**What standard Helm GUIs do**:
```bash
# Internally, GUI tools run:
helm install <release> <chart> -n <namespace> -f <values>

# NOT:
helm deploy <release> <chart> -n <namespace> -f <values>
```

**Result**: 
- Installation will fail with ConfigMap size limit error
- GUI shows: "Error: data: Too long: must have at most 1048576 bytes"

---

#### Challenge 2: Multi-Chart Deployment Coordination

Even if you manually split the deployment, you face:

**Dependency Management**:
- SDNC needs MariaDB + Kafka running first
- Policy needs Kafka + MariaDB running first
- Entity Operator needs Kafka cluster ready
- etc.

**Deployment Order**:
GUI tools may not enforce the strict ordering required by ONAP/SMO components.

---

### Possible Workarounds

#### Workaround 1: Manual Chart Splitting in GUI (Labor Intensive)

**Approach**: Deploy each component as a separate Helm release manually

**In Devtron**:
1. Create application for parent chart (with all subcharts disabled)
2. Create separate applications for each component:
   - Application: "onap-strimzi" → Chart: local/onap/charts/strimzi
   - Application: "onap-mariadb" → Chart: local/onap/charts/mariadb-galera
   - Application: "onap-sdnc" → Chart: local/onap/charts/sdnc
   - Application: "onap-cps" → Chart: local/onap/charts/cps
   - Application: "onap-policy" → Chart: local/onap/charts/policy
   - (30+ applications for full SMO!)

**Configuration for each**:
```yaml
# onap-override-strimzi.yaml (for Strimzi app)
enabled: true
replicaCount: 1
# ... strimzi-specific config

# onap-override-mariadb.yaml (for MariaDB app)
enabled: true
replicaCount: 1
# ... mariadb-specific config
```

**Challenges**:
- ❌ 30+ applications to manage manually
- ❌ Must manually enforce deployment order
- ❌ Complex dependency management
- ❌ Tedious to maintain
- ❌ Error-prone

---

#### Workaround 2: Use ArgoCD with Sync Waves (Better)

**ArgoCD** supports **sync waves** for ordering deployments.

**Approach**: Create an ArgoCD Application for each component with sync wave annotations

**Example ArgoCD Application Manifests**:

```yaml
# 1-infrastructure.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: onap-strimzi
  namespace: argocd
  annotations:
    argocd.argoproj.io/sync-wave: "1"  # Deploy first
spec:
  project: default
  source:
    repoURL: https://nexus3.onap.org/repository/onap-helm-release
    targetRevision: 14.0.0
    chart: strimzi
    helm:
      valueFiles:
        - values.yaml
      parameters:
        - name: enabled
          value: "true"
        - name: replicaCount
          value: "1"
  destination:
    server: https://kubernetes.default.svc
    namespace: onap
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
---
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: onap-mariadb
  namespace: argocd
  annotations:
    argocd.argoproj.io/sync-wave: "2"  # Deploy after Strimzi
spec:
  project: default
  source:
    repoURL: https://nexus3.onap.org/repository/onap-helm-release
    targetRevision: 14.0.0
    chart: mariadb-galera
    helm:
      valueFiles:
        - values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: onap
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
---
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: onap-sdnc
  namespace: argocd
  annotations:
    argocd.argoproj.io/sync-wave: "3"  # Deploy after MariaDB
spec:
  project: default
  source:
    repoURL: https://nexus3.onap.org/repository/onap-helm-release
    targetRevision: 14.0.0
    chart: sdnc
    helm:
      valueFiles:
        - values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: onap
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

**Sync Wave Order**:
```
Wave 1: Infrastructure (Strimzi, OpenEBS, Ingress)
Wave 2: Databases (MariaDB, PostgreSQL)
Wave 3: Core Services (SDNC, CPS)
Wave 4: Policy Framework
Wave 5: DCAE Services
```

**Advantages**:
- ✅ Automated deployment ordering
- ✅ GitOps workflow
- ✅ Better suited for production
- ✅ Built-in health checks and sync status

**Challenges**:
- ⚠️ Still requires splitting into 30+ Applications
- ⚠️ Complex initial setup
- ⚠️ Must understand all dependencies

---

#### Workaround 3: Use Helmfile with Devtron/ArgoCD (Recommended)

**Helmfile** is a declarative spec for deploying Helm charts.

**Create helmfile.yaml**:
```yaml
# helmfile.yaml
releases:
  # Wave 1: Infrastructure
  - name: strimzi
    namespace: onap
    chart: local/onap/charts/strimzi
    values:
      - helm-override/default/onap-override.yaml
    wait: true
    timeout: 600

  - name: mariadb
    namespace: onap
    chart: local/onap/charts/mariadb-galera
    values:
      - helm-override/default/onap-override.yaml
    needs:
      - onap/strimzi
    wait: true
    timeout: 600

  # Wave 2: Databases
  - name: postgres
    namespace: onap
    chart: local/onap/charts/postgres
    values:
      - helm-override/default/onap-override.yaml
    needs:
      - onap/mariadb
    wait: true

  # Wave 3: Core Services
  - name: cps
    namespace: onap
    chart: local/onap/charts/cps
    values:
      - helm-override/default/onap-override.yaml
    needs:
      - onap/postgres
    wait: true

  - name: sdnc
    namespace: onap
    chart: local/onap/charts/sdnc
    values:
      - helm-override/default/onap-override.yaml
    needs:
      - onap/mariadb
      - onap/strimzi
    wait: true

  - name: policy
    namespace: onap
    chart: local/onap/charts/policy
    values:
      - helm-override/default/onap-override.yaml
    needs:
      - onap/mariadb
      - onap/strimzi
    wait: true

  # ... continue for all components
```

**Deploy with Helmfile**:
```bash
# Install all releases in order
helmfile sync

# Or apply from ArgoCD pointing to Git repo with helmfile.yaml
```

**Advantages**:
- ✅ Single declarative file
- ✅ Automatic dependency ordering
- ✅ Can be managed in Git
- ✅ ArgoCD can sync helmfile repositories
- ✅ Production-grade solution

**Challenges**:
- ⚠️ Requires creating and maintaining helmfile.yaml
- ⚠️ Need to map all ONAP dependencies

---

#### Workaround 4: Wrapper Script in Devtron Job

**Approach**: Use Devtron's Job/Hook feature to run the install script

**In Devtron**:
1. Create a Job that runs a container with Helm + deploy plugin
2. Container executes the standard SMO installation scripts
3. Job runs as pre-deploy hook

**Job Container**:
```dockerfile
FROM alpine/helm:latest

# Install deploy plugin
RUN mkdir -p /root/.local/share/helm/plugins && \
    # Copy plugin files
    # ...

# Copy installation scripts
COPY scripts/ /scripts/

# Run installation
CMD ["/scripts/install-onap.sh"]
```

**Devtron Configuration**:
```yaml
# devtron-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: smo-installer
  annotations:
    devtron.ai/pre-deploy: "true"
spec:
  template:
    spec:
      containers:
      - name: installer
        image: smo-installer:latest
        command: ["/scripts/install-onap.sh"]
        env:
          - name: KUBECONFIG
            value: /etc/kubeconfig
```

**Advantages**:
- ✅ Reuses existing installation scripts
- ✅ No need to split charts manually
- ✅ Works with deploy plugin

**Challenges**:
- ⚠️ Not truly using Devtron's Helm integration
- ⚠️ Devtron UI won't show individual components
- ⚠️ Loses GUI benefits

---

### Comparison of GUI Tool Options

| Tool | Native Helm Plugin Support | Dependency Ordering | GitOps | Complexity | Recommendation |
|------|---------------------------|---------------------|---------|------------|----------------|
| **Devtron** | ❌ No | ⚠️ Manual | ✅ Yes | High | Not ideal |
| **ArgoCD** | ❌ No | ✅ Sync Waves | ✅ Yes | Medium | Best option |
| **Rancher** | ❌ No | ❌ No | ⚠️ Limited | High | Not recommended |
| **Flux** | ❌ No | ✅ Dependencies | ✅ Yes | Medium | Good option |
| **Helmfile + ArgoCD** | ✅ Via Helmfile | ✅ Yes | ✅ Yes | Medium | **Recommended** |

---

### Recommended Approach for Production

**Option 1: ArgoCD + Helmfile (Best for Production)**

**Setup**:
1. Create `helmfile.yaml` with all ONAP/NONRTRIC components
2. Store in Git repository
3. Configure ArgoCD to sync the helmfile repository
4. ArgoCD will handle deployment ordering via Helmfile

**Benefits**:
- ✅ Production-grade
- ✅ GitOps workflow
- ✅ Automated ordering
- ✅ Easy rollback/upgrades
- ✅ Full visibility in ArgoCD UI

---

**Option 2: ArgoCD with Manual Apps + Sync Waves**

**Setup**:
1. Create ArgoCD Application manifest for each component
2. Use sync wave annotations for ordering
3. Store manifests in Git
4. ArgoCD syncs from Git

**Benefits**:
- ✅ Full ArgoCD integration
- ✅ Fine-grained control
- ✅ GitOps workflow

**Drawbacks**:
- ⚠️ 30+ Application manifests to maintain
- ⚠️ Complex dependency mapping

---

### Why Standard GUI Tools Struggle with O-RAN SMO

**Fundamental Issues**:
1. **Monolithic Design**: ONAP was designed as a monolithic umbrella chart before microservices best practices
2. **Size**: Too large for single Helm release (ConfigMap limit)
3. **Complex Dependencies**: Tight coupling between components
4. **Custom Tooling**: Requires custom Helm plugin

**What SMO/ONAP Needs**:
- Chart architecture refactoring (break into independent charts)
- Looser coupling between components
- Standardization on tools like Helmfile or Kustomize
- Better Helm chart practices (smaller, focused charts)

---

### Conclusion

**Can you use Devtron?**
- **Simple answer**: Not easily with current SMO architecture
- **With workarounds**: Possible but loses many GUI benefits

**Better alternatives**:
1. **ArgoCD + Helmfile**: Best production option
2. **ArgoCD + Sync Waves**: More work but full ArgoCD integration
3. **Continue with CLI**: Simplest for now, proven to work

**Future**: 
- ONAP community is aware of these limitations
- Moving towards more modular, cloud-native architectures
- Future versions may work better with standard GitOps tools

**Recommendation**: 
If you need GUI for production, invest time in **ArgoCD + Helmfile** setup. It's a one-time effort that pays off with GitOps benefits, automated deployments, and better operational visibility.

---

**END OF DOCUMENT**
