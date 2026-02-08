# Why O-RAN SMO Installation Uses a Custom Helm Deploy Plugin

## Question 1: Why is the Custom Helm Deploy Plugin Required?

---

## The Problem: Helm's 1 MB ConfigMap Limit

### Root Cause
Starting with the ONAP Casablanca release, ONAP became extremely large with many Helm charts (~6x the size of the Amsterdam release). Each Helm chart contains configuration that gets stored in **Kubernetes ConfigMaps**.

**The Critical Issue**:
- Helm stores all chart configurations, values, and metadata in Kubernetes ConfigMaps
- Kubernetes has a **hard limit of 1 MB per ConfigMap**
- ONAP's total configuration (parent chart + all subcharts) **exceeds this 1 MB limit**
- When installed as a single umbrella chart, Helm tries to store all this in one ConfigMap
- **Result**: Installation fails when the ConfigMap size exceeds 1 MB

### Technical Details

When you run a standard `helm install`:
```bash
helm install onap ./onap --namespace onap
```

**What Helm does internally**:
1. Reads the parent chart (`onap`) and all subcharts (sdnc, cps, policy, etc.)
2. Merges all values, templates, and configurations
3. Creates a single Helm **release**
4. Stores the entire release (including all rendered templates and values) in a **ConfigMap** named something like `sh.helm.release.v1.onap.v1`
5. **FAILS** because the ConfigMap exceeds 1 MB

**Example of the problem**:
```
Error: UPGRADE FAILED: create: failed to create: Secret "sh.helm.release.v1.onap.v1" is invalid: 
data: Too long: must have at most 1048576 bytes
```

---

## The Solution: Custom Helm Deploy Plugin

### What the Plugin Does

The **Helm deploy plugin** solves this by:
1. **Splitting the deployment** into multiple smaller Helm releases
2. Installing the **parent chart** as one release
3. Installing **each subchart** as its own separate release
4. Each release gets its own ConfigMap that stays under the 1 MB limit

### How It Works

**Standard Helm Install** (Single Release):
```bash
helm install onap ./onap --namespace onap
```
Creates:
- **1 release**: `onap`
- **1 ConfigMap**: Contains ALL configuration (parent + all subcharts)
- **Size**: > 1 MB → **FAILS**

**Helm Deploy Plugin** (Multiple Releases):
```bash
helm deploy onap local/onap --namespace onap -f override.yaml
```
Creates:
- **1 parent release**: `onap` (lightweight, just references to subcharts)
- **N subchart releases**: `onap-sdnc`, `onap-cps`, `onap-policy`, `onap-strimzi`, etc.
- **N+1 ConfigMaps**: Each under 1 MB
- **Size**: Each ConfigMap < 1 MB → **SUCCESS**

---

## Detailed Behavior of the Deploy Plugin

### Installation Process

When you run:
```bash
helm deploy dev-onap local/onap \
  --namespace onap \
  -f helm-override/default/onap-override.yaml
```

The plugin executes these steps:

**Step 1: Install Parent Chart**
```bash
# Plugin internally runs:
helm install dev-onap local/onap \
  --namespace onap \
  -f helm-override/default/onap-override.yaml \
  --set <subchart1>.enabled=false \
  --set <subchart2>.enabled=false \
  # ... disable all subcharts
```

This creates the parent release with minimal configuration.

**Step 2: Install Each Enabled Subchart**
For each subchart that's `enabled: true` in the override file, the plugin runs:
```bash
# For SDNC:
helm install dev-onap-sdnc local/onap/charts/sdnc \
  --namespace onap \
  -f helm-override/default/onap-override.yaml

# For CPS:
helm install dev-onap-cps local/onap/charts/cps \
  --namespace onap \
  -f helm-override/default/onap-override.yaml

# For Policy:
helm install dev-onap-policy local/onap/charts/policy \
  --namespace onap \
  -f helm-override/default/onap-override.yaml

# ... and so on for each enabled component
```

Each component gets its own Helm release with its own ConfigMap.

**Step 3: Track Dependencies**
The plugin maintains deployment order based on chart dependencies defined in `Chart.yaml` files.

---

## Plugin Installation

### Location
The plugin is located in the ONAP OOM repository:
```
oom/kubernetes/helm/plugins/
├── deploy/
│   ├── plugin.yaml        # Plugin metadata
│   └── deploy.sh          # Main plugin script
└── undeploy/
    ├── plugin.yaml
    └── undeploy.sh
```

### Installation Steps
```bash
# 1. Clone OOM repository (as submodule in smo-install)
git clone --recurse-submodules https://gerrit.o-ran-sc.org/r/it/dep
cd dep/smo-install

# 2. Copy plugins to Helm plugins directory
sudo cp -R ~/oom/kubernetes/helm/plugins/ ~/.helm/

# Or for Helm 3:
sudo cp -R ~/oom/kubernetes/helm/plugins/ ~/.local/share/helm/plugins/

# 3. Verify installation
helm plugin list
# Should show:
# NAME      VERSION    DESCRIPTION
# deploy    1.0.0      Install/upgrade ONAP charts with separate releases
# undeploy  1.0.0      Uninstall ONAP charts deployed with deploy plugin
```

---

## Plugin Commands

### helm deploy
**Syntax**:
```bash
helm deploy <release-name> <chart> [flags]
```

**Example**:
```bash
helm deploy dev-onap local/onap \
  --namespace onap \
  -f helm-override/default/onap-override.yaml \
  --timeout 900s
```

**What it does**:
1. Reads the override file to determine which components are enabled
2. Installs parent chart (with all subcharts disabled)
3. Installs each enabled subchart as a separate release
4. Maintains logs for each component in `~/.helm/plugins/deploy/cache/<release-name>/logs/`

### helm undeploy
**Syntax**:
```bash
helm undeploy <release-name> [flags]
```

**Example**:
```bash
helm undeploy dev-onap --purge
```

**What it does**:
1. Identifies all releases created by the deploy command
2. Uninstalls each subchart release
3. Uninstalls the parent chart release
4. Cleans up resources

---

## Advantages of the Deploy Plugin

### 1. **Overcomes ConfigMap Size Limit**
- Each release has its own ConfigMap
- No single ConfigMap exceeds 1 MB
- Enables deployment of very large umbrella charts

### 2. **Component Isolation**
- Each component is a separate Helm release
- Easier to upgrade individual components
- Failures in one component don't affect others

### 3. **Granular Control**
- Can upgrade/rollback individual components
- Can view status of each component separately

```bash
# Standard Helm (single release):
helm list -n onap
# Shows only 1 release: onap

# With deploy plugin (multiple releases):
helm list -n onap
# Shows:
# dev-onap
# dev-onap-sdnc
# dev-onap-cps
# dev-onap-policy
# dev-onap-strimzi
# dev-onap-mariadb-galera
# ... etc.
```

### 4. **Better Logging and Debugging**
- Separate logs for each component installation
- Logs stored in: `~/.helm/plugins/deploy/cache/<release-name>/logs/`

Example log files:
```
~/.helm/plugins/deploy/cache/dev-onap/logs/
├── onap.log                 # Parent chart log
├── onap-sdnc.log           # SDNC component log
├── onap-cps.log            # CPS component log
├── onap-policy.log         # Policy component log
├── onap-strimzi.log        # Strimzi component log
└── ...
```

### 5. **Selective Component Upgrade**
```bash
# Upgrade only SDNC without touching other components
helm upgrade dev-onap-sdnc local/onap/charts/sdnc \
  --namespace onap \
  -f new-sdnc-override.yaml

# With standard Helm, you'd have to upgrade the entire onap release
```

---

## Disadvantages and Limitations

### 1. **Not Standard Helm**
- Custom plugin, not part of official Helm
- Requires manual installation
- May not be compatible with all Helm tooling

### 2. **More Complex Release Management**
- Multiple releases to track instead of one
- Need to keep track of which releases belong together

### 3. **Dependency Management**
- Plugin handles dependencies, but custom upgrade paths can be tricky
- Must understand the relationship between releases

### 4. **Not Production-Hardened**
From ONAP documentation:
> "The use of deploy and undeploy plugins can be viewed as a temporary solution. 
> In their current state, they have not been hardened (e.g., resilient to networking errors) 
> but are made available to unblock installation of ONAP."

**Recommendations**:
- Run from within the same network as K8s cluster
- Avoid network interruptions during deployment
- Use stable, low-latency connection

---

## Alternative Approaches (Why They Don't Work)

### Alternative 1: Increase ConfigMap Size Limit
**Why not possible**:
- ConfigMap size limit is hardcoded in Kubernetes API server
- Would require recompiling Kubernetes with custom limits
- Not a viable solution for production deployments

### Alternative 2: Split Into Multiple Umbrella Charts
**Why difficult**:
- ONAP components have complex interdependencies
- Would require significant restructuring of chart architecture
- Break existing ONAP OOM structure

### Alternative 3: Use Helm 3 Secrets Backend
**Partial solution**:
- Helm 3 can use Secrets instead of ConfigMaps for storage
- Secrets also have a 1 MB limit in etcd
- Doesn't fundamentally solve the problem for very large deployments

### Alternative 4: Use Helmfile or ArgoCD
**Possible future direction**:
- Tools like Helmfile can manage multiple Helm releases
- ArgoCD can deploy and manage complex applications
- May replace the custom deploy plugin in future

---

## Current Usage in O-RAN SMO Installation

### In `install-onap.sh`
The script uses the deploy plugin like this:
```bash
#!/bin/bash

# Install Helm deploy plugin (if not already installed)
PLUGIN_DIR="$HOME/.local/share/helm/plugins"
if [ ! -d "$PLUGIN_DIR/deploy" ]; then
    mkdir -p "$PLUGIN_DIR"
    cp -R ../onap_oom/kubernetes/helm/plugins/* "$PLUGIN_DIR/"
fi

# Deploy ONAP using the plugin
helm deploy dev-onap local/onap \
  --namespace onap \
  --create-namespace \
  -f ../helm-override/default/onap-override.yaml \
  --timeout 900s

# Wait for all releases to be deployed
helm list -n onap

# Check individual component status
helm status dev-onap-sdnc -n onap
helm status dev-onap-cps -n onap
helm status dev-onap-policy -n onap
```

### Verification
```bash
# List all releases created by deploy plugin
helm list -n onap

# Expected output:
# NAME                    NAMESPACE  REVISION  STATUS    CHART
# dev-onap                onap       1         deployed  onap-14.0.0
# dev-onap-cps            onap       1         deployed  cps-14.0.0
# dev-onap-mariadb-galera onap       1         deployed  mariadb-galera-14.0.0
# dev-onap-policy         onap       1         deployed  policy-14.0.0
# dev-onap-postgres       onap       1         deployed  postgres-14.0.0
# dev-onap-sdnc           onap       1         deployed  sdnc-14.0.0
# dev-onap-strimzi        onap       1         deployed  strimzi-14.0.0
# dev-onap-dcaegen2-services onap    1         deployed  dcaegen2-services-14.0.0

# Each component is a separate release with its own ConfigMap
```

---

## Future Direction

### Potential Replacements

1. **Helmfile**
```yaml
# helmfile.yaml
releases:
  - name: onap-strimzi
    chart: ./charts/strimzi
    namespace: onap
    values:
      - override.yaml
  
  - name: onap-mariadb
    chart: ./charts/mariadb-galera
    namespace: onap
    needs:
      - onap-strimzi
    values:
      - override.yaml
  
  # ... etc.
```

2. **ArgoCD / Flux** (GitOps)
- Define each component as a separate Application
- Manage dependencies through sync waves
- Better production-grade solution

3. **Helm Chart Architecture Refactor**
- Break ONAP into smaller, more manageable charts
- Reduce coupling between components
- Better alignment with microservices architecture

---

## Summary

### Why the Custom Deploy Plugin is Required:

**Problem**:
- ONAP/O-RAN SMO is too large to fit in a single Helm release
- Kubernetes ConfigMaps have a 1 MB size limit
- Standard `helm install` creates one release with one ConfigMap
- Total configuration exceeds 1 MB → Installation fails

**Solution**:
- Custom Helm deploy plugin splits deployment into multiple releases
- Parent chart + each subchart gets its own release and ConfigMap
- Each ConfigMap stays under 1 MB
- Installation succeeds

**Trade-offs**:
- ✅ Solves ConfigMap size limit issue
- ✅ Enables deployment of very large umbrella charts
- ✅ Provides component isolation and granular control
- ❌ Requires custom plugin (not standard Helm)
- ❌ More complex release management
- ❌ Not production-hardened (as per ONAP docs)

**Current Status**:
- Temporary solution acknowledged by ONAP community
- Works reliably for O-RAN SMO installation
- May be replaced by more standard tools (Helmfile, ArgoCD) in future

---

**END OF DOCUMENT**
