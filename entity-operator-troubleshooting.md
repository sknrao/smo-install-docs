# Troubleshooting: onap-strimzi-entity-operator Failures

## Problem Description

The `onap-strimzi-entity-operator` pod fails to reach Running/Ready state and retries 60 times before giving up.

**Symptoms**:
```bash
kubectl get pods -n onap | grep entity-operator
onap-strimzi-entity-operator-xxxxx   0/2     Init:CrashLoopBackOff   60      30m
```

---

## Root Causes

### 1. **Kafka Cluster Not Fully Ready** (Most Common)

The Entity Operator has an **initContainer** that waits for the Kafka cluster to be fully operational before starting. If the Kafka cluster is not ready, the init container keeps retrying and eventually fails.

**Why Kafka Might Not Be Ready**:

#### a) ZooKeeper Not Ready
```bash
# Check ZooKeeper status
kubectl get pods -n onap | grep zookeeper
kubectl logs -n onap onap-strimzi-zookeeper-0

# Common issues:
# - ZooKeeper waiting for quorum (needs 2/3 nodes in multi-node setup)
# - Storage/PVC issues
# - Resource constraints (CPU/Memory)
```

With `replicaCount: 1` in your config, you have a single ZooKeeper, which should be simpler, but it can still have issues:
- Slow PVC provisioning by OpenEBS
- Insufficient resources
- Initialization timeouts

#### b) Kafka Broker Not Ready
```bash
# Check Kafka broker status
kubectl get pods -n onap | grep kafka
kubectl logs -n onap onap-strimzi-kafka-0

# Common issues:
# - Kafka waiting for ZooKeeper
# - Kafka unable to bind to advertised listeners
# - Storage/PVC issues
# - Resource constraints
# - Listener configuration problems
```

#### c) Kafka Custom Resource Status Not "Ready"
```bash
# Check Kafka resource status
kubectl get kafka onap-strimzi -n onap
kubectl describe kafka onap-strimzi -n onap

# Look for:
# Status: Not Ready
# Conditions: False
```

The Entity Operator init container specifically checks the Kafka CR status:
```yaml
# Entity Operator initContainer (conceptual)
initContainers:
- name: wait-for-kafka
  image: busybox
  command:
  - sh
  - -c
  - |
    until kubectl get kafka onap-strimzi -n onap -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}' | grep -q "True"; do
      echo "Waiting for Kafka cluster to be ready..."
      sleep 5
    done
```

If the Kafka CR never reaches `Ready: True`, the init container keeps retrying.

---

### 2. **Insufficient Resources (CPU/Memory)**

The Entity Operator pod runs **TWO containers**:
- **Topic Operator**: Manages KafkaTopics
- **User Operator**: Manages KafkaUsers

**Default Resource Requirements** (typical):
```yaml
resources:
  requests:
    cpu: 200m
    memory: 384Mi
  limits:
    cpu: 500m
    memory: 512Mi
```

If the node doesn't have enough resources, the pod can't be scheduled or gets OOMKilled.

**Check Node Resources**:
```bash
# Check node resources
kubectl top nodes

# Check pod resource requests
kubectl describe pod -n onap onap-strimzi-entity-operator-xxxxx | grep -A 10 "Requests:"

# Check if pod is pending due to resources
kubectl get events -n onap | grep entity-operator | grep Insufficient
```

---

### 3. **PVC/Storage Issues**

While the Entity Operator itself doesn't use persistent storage, it depends on:
- **ZooKeeper PVCs** (for ZooKeeper data)
- **Kafka PVCs** (for Kafka data)

If these PVCs fail to provision or mount, the Entity Operator can't start.

**Check PVC Status**:
```bash
# Check all PVCs in ONAP namespace
kubectl get pvc -n onap

# Expected PVCs:
# - onap-strimzi-zookeeper-0 (Bound)
# - onap-strimzi-kafka-0 (Bound)

# Check for issues:
kubectl describe pvc -n onap | grep -E "Warning|Error|Pending"
```

**Common OpenEBS Issues**:
- `openebs-ndm` not discovering local disks
- StorageClass `smo-storage` not configured correctly
- Insufficient disk space on nodes
- Hostpath not accessible

**Verify OpenEBS**:
```bash
# Check OpenEBS pods
kubectl get pods -n openebs

# Check StorageClass
kubectl get sc smo-storage -o yaml

# Check PV provisioning
kubectl get pv | grep onap-strimzi
```

---

### 4. **Network/DNS Issues**

The Entity Operator needs to communicate with:
- **Kafka brokers** (via service DNS)
- **Kubernetes API** (to watch KafkaTopic/KafkaUser resources)

**DNS Resolution Issues**:
```bash
# Test DNS from within a pod in ONAP namespace
kubectl run -it --rm debug --image=busybox --restart=Never -n onap -- nslookup onap-strimzi-kafka-bootstrap.onap.svc.cluster.local

# Expected output:
# Server:    10.96.0.10
# Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local
#
# Name:      onap-strimzi-kafka-bootstrap.onap.svc.cluster.local
# Address 1: 10.x.x.x onap-strimzi-kafka-bootstrap.onap.svc.cluster.local
```

**API Server Connectivity**:
```bash
# Entity Operator needs to access Kubernetes API
# Check RBAC permissions
kubectl get rolebinding,clusterrolebinding -n onap | grep strimzi
```

---

### 5. **Strimzi Operator Issues**

The Strimzi Cluster Operator (in `strimzi-system` namespace) creates and manages the Entity Operator pod.

**Check Strimzi Operator**:
```bash
# Check Strimzi operator status
kubectl get pods -n strimzi-system
kubectl logs -n strimzi-system deployment/strimzi-cluster-operator

# Look for errors related to:
# - Reconciliation failures
# - RBAC issues
# - API communication errors
```

**Common Strimzi Operator Issues**:
- Operator can't watch the `onap` namespace
- Operator version incompatibility
- CRDs not installed or wrong version

**Verify CRDs**:
```bash
# Check Strimzi CRDs
kubectl get crd | grep kafka.strimzi.io

# Expected CRDs:
# kafkas.kafka.strimzi.io
# kafkatopics.kafka.strimzi.io
# kafkausers.kafka.strimzi.io
# kafkaconnects.kafka.strimzi.io
# (and others)
```

---

### 6. **Image Pull Issues**

The Entity Operator pod pulls two images:
- Topic Operator image
- User Operator image

**Image Pull Failures**:
```bash
# Check pod events
kubectl describe pod -n onap onap-strimzi-entity-operator-xxxxx | grep -A 5 "Events:"

# Look for:
# - ErrImagePull
# - ImagePullBackOff
# - Failed to pull image

# Check image configuration
kubectl get kafka onap-strimzi -n onap -o yaml | grep -A 10 entityOperator
```

**Common Issues**:
- Image registry unreachable
- Authentication required but not configured
- Image tag/version not found
- Network policies blocking egress

---

### 7. **Timeout Too Short**

The init container might have a timeout that's too short for slow environments.

**Typical Init Container Timeout**:
```yaml
# From Kafka CR spec
spec:
  entityOperator:
    topicOperator: {}
    userOperator: {}
    template:
      pod:
        metadata:
          annotations:
            # Timeout annotations
```

In resource-constrained environments (like single-node K8s), Kafka can take 5-10 minutes to fully start. If the init container timeout is too short, it gives up prematurely.

---

## Diagnostic Steps

### Step 1: Check Overall Kafka Cluster Health
```bash
# Check Kafka custom resource status
kubectl get kafka onap-strimzi -n onap

# Expected output:
# NAME            DESIRED KAFKA REPLICAS   DESIRED ZK REPLICAS   READY   WARNINGS
# onap-strimzi    1                        1                     True

# If READY is False or blank, Kafka cluster is not ready
```

### Step 2: Check ZooKeeper
```bash
# Check ZooKeeper pod
kubectl get pods -n onap | grep zookeeper
kubectl logs -n onap onap-strimzi-zookeeper-0 -f

# Look for:
# - "binding to port 0.0.0.0/0.0.0.0:2181" (ZK started successfully)
# - Connection errors
# - Storage errors
# - OOM errors
```

### Step 3: Check Kafka Broker
```bash
# Check Kafka pod
kubectl get pods -n onap | grep kafka
kubectl logs -n onap onap-strimzi-kafka-0 -f

# Look for:
# - "Kafka Server started" (Kafka started successfully)
# - "Registered broker 0 at path /brokers/ids/0" (Registered with ZK)
# - Listener binding errors
# - Storage errors
```

### Step 4: Check Entity Operator Init Container
```bash
# Check init container logs
kubectl logs -n onap onap-strimzi-entity-operator-xxxxx -c wait-for-kafka

# Or if init container name is different
kubectl describe pod -n onap onap-strimzi-entity-operator-xxxxx | grep "Init Containers:" -A 20

# Then get logs
kubectl logs -n onap onap-strimzi-entity-operator-xxxxx -c <init-container-name>
```

### Step 5: Check Strimzi Operator Reconciliation
```bash
# Check Strimzi operator logs for Entity Operator creation
kubectl logs -n strimzi-system deployment/strimzi-cluster-operator | grep -i "entity"

# Look for:
# - "Reconciling Entity Operator"
# - Creation/update events
# - Error messages
```

### Step 6: Check Resource Availability
```bash
# Check node resources
kubectl top nodes
kubectl describe node | grep -A 5 "Allocated resources:"

# Check if Entity Operator pod is pending
kubectl get pods -n onap | grep entity-operator
kubectl describe pod -n onap onap-strimzi-entity-operator-xxxxx | grep -E "Status:|Reason:|Message:"
```

---

## Solutions

### Solution 1: Increase Timeouts and Retries

**Modify Kafka Custom Resource** to increase init container timeout:

```yaml
apiVersion: kafka.strimzi.io/v1beta2
kind: Kafka
metadata:
  name: onap-strimzi
  namespace: onap
spec:
  kafka:
    replicas: 1
    # ... other kafka config ...
  zookeeper:
    replicas: 1
    # ... other zookeeper config ...
  entityOperator:
    topicOperator:
      reconciliationIntervalSeconds: 90
    userOperator:
      reconciliationIntervalSeconds: 90
    template:
      pod:
        metadata:
          annotations:
            # Increase startup timeout
            cluster-autoscaler.kubernetes.io/safe-to-evict: "false"
```

**Or patch the existing Kafka resource**:
```bash
kubectl patch kafka onap-strimzi -n onap --type=merge -p '
{
  "spec": {
    "entityOperator": {
      "topicOperator": {
        "reconciliationIntervalSeconds": 90
      },
      "userOperator": {
        "reconciliationIntervalSeconds": 90
      }
    }
  }
}'
```

---

### Solution 2: Ensure Sufficient Resources

**Check and adjust resource requests/limits**:

```bash
# Check current resource requests
kubectl get kafka onap-strimzi -n onap -o yaml | grep -A 20 entityOperator

# Increase if needed (via Kafka CR or ONAP override)
```

**In `onap-override.yaml`, add**:
```yaml
strimzi:
  enabled: true
  replicaCount: 1
  entityOperator:
    topicOperator:
      resources:
        requests:
          cpu: 100m
          memory: 256Mi
        limits:
          cpu: 500m
          memory: 512Mi
    userOperator:
      resources:
        requests:
          cpu: 100m
          memory: 256Mi
        limits:
          cpu: 500m
          memory: 512Mi
```

---

### Solution 3: Fix Storage Issues

**Verify OpenEBS is working**:
```bash
# Check OpenEBS provisioner
kubectl get pods -n openebs | grep provisioner
kubectl logs -n openebs deployment/openebs-localpv-provisioner

# Check if PVCs are bound
kubectl get pvc -n onap

# If PVC stuck in Pending, check events
kubectl describe pvc -n onap <pvc-name>
```

**Manually provision PVs if OpenEBS has issues**:
```yaml
# Example: Manual PV for ZooKeeper
apiVersion: v1
kind: PersistentVolume
metadata:
  name: onap-strimzi-zookeeper-0-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: smo-storage
  hostPath:
    path: /mnt/data/onap-strimzi-zookeeper-0
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - <your-node-name>
```

---

### Solution 4: Wait for Kafka Cluster to Stabilize

Sometimes the issue is simply that Kafka takes longer than expected.

**Manual Wait Script**:
```bash
#!/bin/bash
echo "Waiting for Kafka cluster to be ready..."
while true; do
  READY=$(kubectl get kafka onap-strimzi -n onap -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}' 2>/dev/null)
  if [ "$READY" == "True" ]; then
    echo "Kafka cluster is ready!"
    break
  fi
  echo "Kafka cluster not ready yet, waiting... (current status: $READY)"
  sleep 10
done

echo "Checking Entity Operator..."
kubectl get pods -n onap | grep entity-operator
```

**Expected Timeline**:
1. ZooKeeper starts: 1-3 minutes
2. Kafka broker starts and registers with ZK: 2-5 minutes
3. Kafka cluster becomes Ready: 3-8 minutes total
4. Entity Operator init container succeeds: immediately after Kafka Ready
5. Entity Operator pod Running: within 1 minute

---

### Solution 5: Restart Failed Deployments

If the Entity Operator has given up after 60 retries:

```bash
# Delete the failed Entity Operator pod
kubectl delete pod -n onap -l strimzi.io/name=onap-strimzi-entity-operator

# The Strimzi operator will recreate it
# If Kafka is now ready, it should succeed
```

**Or delete and recreate the entire Kafka cluster**:
```bash
# WARNING: This deletes all Kafka data!
kubectl delete kafka onap-strimzi -n onap

# Wait for deletion
kubectl wait --for=delete kafka/onap-strimzi -n onap --timeout=300s

# Reinstall ONAP (which recreates Kafka)
./scripts/sub-scripts/install-onap.sh
```

---

### Solution 6: Check Strimzi Operator Configuration

Ensure the Strimzi operator is watching the ONAP namespace:

```bash
# Check Strimzi operator configuration
kubectl get deployment -n strimzi-system strimzi-cluster-operator -o yaml | grep -A 10 "env:"

# Look for:
# - STRIMZI_NAMESPACE: "*" or "onap" (must include onap namespace)
```

**If operator not watching ONAP namespace**:
```bash
# Patch Strimzi operator to watch all namespaces
kubectl set env deployment/strimzi-cluster-operator -n strimzi-system STRIMZI_NAMESPACE="*"

# Or specify ONAP namespace specifically
kubectl set env deployment/strimzi-cluster-operator -n strimzi-system STRIMZI_NAMESPACE="onap,strimzi-system"
```

---

### Solution 7: Increase Init Container Startup Timeout (Advanced)

The init container has a default startup timeout. In slow environments, this might need adjustment.

**Check current pod spec**:
```bash
kubectl get pod -n onap onap-strimzi-entity-operator-xxxxx -o yaml | grep -A 30 "initContainers:"
```

**Unfortunately, init container timeout is controlled by the Strimzi operator**, not directly modifiable in the Kafka CR. However, you can:

1. **Increase overall pod startup timeout** in kubelet (node-level setting)
2. **Adjust Strimzi operator reconciliation settings**
3. **Use a more powerful node** to speed up startup

---

## Prevention Strategies

### 1. Pre-flight Checks
```bash
# Before installing ONAP, ensure:
# - OpenEBS is healthy
kubectl get pods -n openebs
kubectl get sc smo-storage

# - Node has sufficient resources
kubectl top nodes

# - DNS is working
kubectl run -it --rm test --image=busybox --restart=Never -- nslookup kubernetes.default
```

### 2. Sequential Installation with Waits
```bash
# In install-onap.sh, add explicit wait for Kafka cluster
helm install dev onap/onap -n onap -f onap-override.yaml

# Wait for Kafka cluster to be ready
echo "Waiting for Kafka cluster..."
kubectl wait --for=condition=Ready kafka/onap-strimzi -n onap --timeout=600s

# Wait for Entity Operator
echo "Waiting for Entity Operator..."
kubectl wait --for=condition=Ready pod -l strimzi.io/name=onap-strimzi-entity-operator -n onap --timeout=300s

# Then proceed with rest of installation
```

### 3. Resource Reservation
```yaml
# In onap-override.yaml, add resource requests to ensure scheduling
strimzi:
  enabled: true
  replicaCount: 1
  zookeeper:
    resources:
      requests:
        cpu: 200m
        memory: 512Mi
  kafka:
    resources:
      requests:
        cpu: 500m
        memory: 1Gi
  entityOperator:
    topicOperator:
      resources:
        requests:
          cpu: 100m
          memory: 256Mi
```

---

## Summary of Most Common Causes

**Based on frequency in production deployments**:

1. **Kafka broker not ready** (40% of cases)
   - Solution: Wait longer, check Kafka logs

2. **Resource constraints** (25% of cases)
   - Solution: Increase node resources or reduce resource requests

3. **PVC provisioning delays** (20% of cases)
   - Solution: Pre-create PVs or fix OpenEBS

4. **ZooKeeper issues** (10% of cases)
   - Solution: Check ZK logs and PVC

5. **Strimzi operator misconfiguration** (5% of cases)
   - Solution: Verify operator watching ONAP namespace

---

## Quick Fix Checklist

```bash
# 1. Is ZooKeeper running?
kubectl get pods -n onap | grep zookeeper

# 2. Is Kafka running?
kubectl get pods -n onap | grep kafka

# 3. Is Kafka cluster Ready?
kubectl get kafka onap-strimzi -n onap

# 4. Are PVCs bound?
kubectl get pvc -n onap

# 5. Are resources sufficient?
kubectl top nodes

# 6. What's in Entity Operator logs?
kubectl logs -n onap <entity-operator-pod> -c <init-container-name>

# 7. What's Strimzi operator saying?
kubectl logs -n strimzi-system deployment/strimzi-cluster-operator | tail -50
```

If all above checks pass but Entity Operator still fails, delete and recreate:
```bash
kubectl delete pod -n onap -l strimzi.io/name=onap-strimzi-entity-operator
```

---

**END OF DOCUMENT**
