# Complete O-RAN SMO Pod Deployment Order
## Default Flavor, Snapshot Mode

This document describes the exact pod deployment order based on:
- **Scripts**: preconfigure-smo.sh, install-onap.sh, install-nonrtric.sh, install-smo.sh, postconfigure-smo.sh
- **Overrides**: helm-override/default/onap-override.yaml, helm-override/default/oran-override.yaml

---

## PHASE 0: Infrastructure Setup - `preconfigure-smo.sh`

**Purpose**: Deploy all Kubernetes operators and infrastructure components BEFORE any application deployments.

### Step 1: OpenEBS Storage System
**Namespace**: `openebs`

**Pods Deployed**:
1. `openebs-localpv-provisioner-*`
2. `openebs-ndm-*` (Node Disk Manager - one per Kubernetes node)
3. `openebs-ndm-operator-*`
4. `openebs-admission-server-*` (if enabled)

**Resources Created**:
- StorageClass: `smo-storage` (used by all persistent volumes)

**Wait**: All OpenEBS pods Running

---

### Step 2: Ingress NGINX Controller
**Namespace**: `ingress-nginx`

**Pods Deployed**:
1. `ingress-nginx-controller-*` (main ingress controller)
2. `ingress-nginx-admission-create-*` (Job - creates admission webhook certificates)
3. `ingress-nginx-admission-patch-*` (Job - patches ValidatingWebhookConfiguration)

**Wait**: Ingress controller Running, admission jobs Completed

---

### Step 3: cert-manager (Certificate Management)
**Namespace**: `cert-manager`

**Pods Deployed**:
1. `cert-manager-*` (main certificate controller)
2. `cert-manager-cainjector-*` (injects CA bundles into webhooks/APIServices)
3. `cert-manager-webhook-*` (webhook server for validating/mutating cert requests)

**Resources Created**:
- ClusterIssuers (for certificate issuance)

**Wait**: All cert-manager pods Running

---

### Step 4: Strimzi Kafka Operator
**Namespace**: `strimzi-system`

**Pods Deployed**:
1. `strimzi-cluster-operator-*` (manages Kafka, ZooKeeper, and related resources)

**Configuration**:
- `watchAnyNamespace: true` (can manage Kafka clusters in any namespace)

**Wait**: Strimzi operator Running

---

### Step 5: MariaDB Operator
**Namespace**: `mariadb-system`

**Pods Deployed**:
1. `mariadb-operator-*` (main operator controller)
2. `mariadb-operator-webhook-*` (validating/mutating webhook)

**Configuration**:
- Manages MariaDB instances across namespaces
- Handles MariaDB custom resources (MariaDB, Backup, Restore, etc.)

**Wait**: MariaDB operator Running

---

**END OF PHASE 0** - All infrastructure operators are ready

---

## PHASE 1: ONAP Deployment - `install-onap.sh`

**Helm Command**:
```bash
helm install dev onap/onap \
  --namespace onap \
  --create-namespace \
  -f helm-override/default/onap-override.yaml
```

**Namespace**: `onap`

---

### Layer 1: Core Infrastructure Services

#### Step 1: Strimzi Kafka Cluster
**Deployed by**: Strimzi Operator (from Phase 0)

**Configuration** (from onap-override.yaml):
```yaml
strimzi:
  enabled: true
  replicaCount: 1
```

**Sub-step 1a: ZooKeeper Ensemble**

**Pods Deployed** (in order):
1. `onap-strimzi-zookeeper-0` (ZooKeeper node 0)

**Note**: With `replicaCount: 1`, only single ZooKeeper instance is deployed.

**Wait**: ZooKeeper pod Running and ready

**Sub-step 1b: Kafka Brokers**

**Pods Deployed** (in order):
1. `onap-strimzi-kafka-0` (Kafka broker 0)

**Note**: With `replicaCount: 1`, only single Kafka broker is deployed.

**Wait**: Kafka broker Running and ready, connected to ZooKeeper

**Sub-step 1c: Strimzi Entity Operator**

**Pods Deployed**:
1. `onap-strimzi-entity-operator-*` (manages KafkaTopics and KafkaUsers)

**Wait**: Entity Operator Running

**Kafka Cluster Ready**: Topics and users can now be managed

---

#### Step 2: MariaDB Database
**Deployed by**: MariaDB Operator (from Phase 0)

**Configuration** (from onap-override.yaml):
```yaml
mariadb-galera:
  enabled: true
  replicaCount: 1
  mariadbOperator:
    appVersion: 11.1.2
    persistence:
      storageClassName: smo-storage
    livenessProbe:
      initialDelaySeconds: 150
    readinessProbe:
      initialDelaySeconds: 150
    startupProbe:
      initialDelaySeconds: 150
    galera:
      enabled: false  # Single instance, NOT Galera cluster
```

**Pods Deployed**:
1. `onap-mariadb-galera-0` (single MariaDB instance)

**Note**: Despite the name "galera", this is a **single MariaDB instance** (not a cluster) because `galera.enabled: false` and `replicaCount: 1`.

**Storage**:
- PVC: Uses `smo-storage` StorageClass (provisioned by OpenEBS)

**Wait**: 150 seconds for startup probe, then liveness/readiness probes must pass

**MariaDB Ready**: Database is accepting connections

---

#### Step 3: PostgreSQL Database
**Configuration** (from onap-override.yaml):
```yaml
postgres:
  enabled: true
```

**Pods Deployed**:
1. `onap-postgres-*` or `onap-postgres-primary-*` (PostgreSQL primary instance)

**Wait**: PostgreSQL pod Running and ready

**PostgreSQL Ready**: Database is accepting connections

---

### Layer 2: ONAP Core Application Services

#### Step 4: CPS (Configuration Persistence Service)
**Configuration** (from onap-override.yaml):
```yaml
cps:
  enabled: true
```

**Dependencies**: PostgreSQL (must be ready)

**Pods Deployed** (in order):

1. **Database Initialization**:
   - `onap-cps-postgres-init-*` (Job - creates database schema, tables, users)

**Wait**: DB init job Completed

2. **CPS Core Services**:
   - `onap-cps-tbdmt-*` (CPS Temporal - Time-Based Data Management)
   - `onap-cps-core-*` (CPS Core API service)
   - `onap-cps-ncmp-dmi-plugin-*` (Network Configuration Management Proxy DMI Plugin)

**Wait**: All CPS pods Running

**CPS Ready**: Configuration persistence service operational

---

#### Step 5: Policy Framework
**Configuration** (from onap-override.yaml):
```yaml
policy:
  enabled: true
  policy-api:
    enabled: true
  policy-pap:
    enabled: true
  policy-xacml-pdp:
    enabled: false
  policy-apex-pdp:
    enabled: true
  policy-drools-pdp:
    enabled: false
  policy-distribution:
    enabled: false
  policy-clamp-runtime-acm:
    enabled: true
  policy-clamp-ac-k8s-ppnt:
    enabled: true
  policy-clamp-ac-pf-ppnt:
    enabled: true
  policy-clamp-ac-http-ppnt:
    enabled: true
  policy-clamp-ac-a1pms-ppnt:
    enabled: true
  policy-clamp-ac-kserve-ppnt:
    enabled: true
```

**Dependencies**: MariaDB, Kafka (must be ready)

**Pods Deployed** (in dependency order):

1. **Database Initialization**:
   - `onap-policy-galera-config-*` (Job - creates policy database schema)

**Wait**: DB init job Completed

2. **Policy API** (must start first):
   - `onap-policy-api-*` (Policy API service - manages policy types and policies)

**Wait**: Policy API Running and healthy

3. **Policy PAP** (depends on Policy API):
   - `onap-policy-pap-*` (Policy Administration Point - deploys policies to PDPs)

**Wait**: Policy PAP Running and registered with Policy API

4. **Policy Decision Points**:
   - `onap-policy-apex-pdp-*` (APEX Policy Decision Point - for complex event processing)

**Wait**: APEX PDP Running and registered with PAP

5. **ACM Runtime** (Automation Composition Management):
   - `onap-policy-clamp-runtime-acm-*` (ACM Runtime controller - manages automation compositions)

**Wait**: ACM Runtime Running

6. **ACM Participants** (deployed after ACM Runtime is ready):
   - `onap-policy-clamp-ac-pf-ppnt-*` (Policy Framework Participant)
   - `onap-policy-clamp-ac-k8s-ppnt-*` (Kubernetes Participant - deploys K8s resources)
   - `onap-policy-clamp-ac-http-ppnt-*` (HTTP Participant - REST API interactions)
   - `onap-policy-clamp-ac-a1pms-ppnt-*` (A1 Policy Management Service Participant - connects to NONRTRIC A1PMS)
   - `onap-policy-clamp-ac-kserve-ppnt-*` (KServe Participant - manages ML model deployments)

**Configuration Note**:
```yaml
policy-clamp-ac-a1pms-ppnt:
  a1pmsconfig:
    a1pms:
      baseUrl: http://policymanagementservice.nonrtric:8081
```
This participant will connect to NONRTRIC A1PMS (deployed in Phase 2).

**Wait**: All ACM participants Running and registered with ACM Runtime

**Policy Framework Ready**: Policies can be managed and enforced

---

#### Step 6: SDNC/SDNR (SDN Controller with SDNR Device Manager)
**Configuration** (from onap-override.yaml):
```yaml
sdnc:
  enabled: true
  image: onap/sdnc-image:2.6.1
  replicaCount: 1
  mysql:
    replicaCount: 1
  sdnc-ansible-server:
    enabled: true
  dgbuilder:
    enabled: false
  cds:
    enabled: false
  config:
    sdnr:
      enabled: true
      mode: dm  # Device Manager mode with ODLUX UI
      sdnronly: true  # Only SDNR features, no other ODL features
      sdnrdbTrustAllCerts: true
      mountpointRegistrarEnabled: true
      mountpointStateProviderEnabled: true
      netconfCallHome:
        enabled: true
      kafka:
        enabled: true
      mariadb:
        enabled: true
```

**Dependencies**: MariaDB, Kafka (must be ready)

**Pods Deployed** (in order):

1. **Database Initialization**:
   - `onap-sdnc-dbinit-*` (Job - creates SDNC database schema, tables)

**Wait**: DB init job Completed

2. **SDNC Ansible Server**:
   - `onap-sdnc-ansible-server-*` (Ansible automation server for SDNC)

**Wait**: Ansible server Running

3. **Main SDNC/SDNR Controller**:
   - `onap-sdnc-*` (main SDNC/SDNR pod)

**What's Inside This Pod**:
- **OpenDaylight (ODL)**: Core SDN controller framework
- **SDNR Device Manager**: O-RAN network element management
  - Manages O-DU, O-RU, O-CU via NETCONF
  - Fault management
  - Performance management
  - Configuration management
- **ODLUX Web UI**: Web interface for SDNR
- **Mountpoint Registrar**: Auto-registers devices
- **Mountpoint State Provider**: Tracks device connection state
- **NETCONF Call-Home Server**: Accepts device-initiated connections
- **Kafka Integration**: Publishes events to Kafka

**Wait**: SDNC pod Running and healthy (can take 5-15 minutes for ODL to fully start)

4. **SDNC Web UI** (if separate):
   - `onap-sdnc-web-*` (SDNC web interface - if deployed separately from main pod)

**SDNC/SDNR Ready**: 
- Can manage O-RAN network elements
- NETCONF Call-Home accepting connections
- Publishing events to Kafka

---

#### Step 7: DCAE VES Collector
**Configuration** (from onap-override.yaml):
```yaml
dcaegen2-services:
  enabled: true
  dcae-ves-collector:
    enabled: true
  # All other DCAE services disabled
```

**Dependencies**: Kafka (must be ready)

**Pods Deployed**:
1. `onap-dcae-ves-collector-*` (Virtual Event Streaming collector)

**Purpose**:
- Receives VES events from:
  - SDNR (via Kafka)
  - Network elements (direct HTTP/HTTPS)
  - Other ONAP components
- Validates events against VES schemas
- Publishes to Kafka topics for consumption by analytics/rApps

**Wait**: VES Collector Running

**VES Collector Ready**: Accepting events on HTTP/HTTPS endpoints

---

**WAIT POINT**: All ONAP pods must be Running or Completed before proceeding to Phase 2

**Verification**:
```bash
kubectl get pods -n onap
# Expected: All pods in Running state (except completed Jobs)
```

---

## PHASE 2: NONRTRIC + Common Components - `install-nonrtric.sh`

**Helm Command**:
```bash
helm install r3-dev-nonrtric oran/nonrtric \
  --namespace nonrtric \
  --create-namespace \
  -f helm-override/default/oran-override.yaml
```

**Namespace**: `nonrtric`

---

### Layer 1: Common Infrastructure Components

These are shared infrastructure services used by NONRTRIC components.

#### Step 1: Keycloak (Identity & Access Management)
**Configuration** (from oran-override.yaml):
```yaml
common:
  keycloak:
    enabled: true
  keycloak-proxy:
    enabled: true
```

**Pods Deployed** (in order):

1. **Keycloak PostgreSQL Database**:
   - `keycloak-postgresql-*` (PostgreSQL database for Keycloak)

**Wait**: Keycloak DB Running

2. **Keycloak Server**:
   - `keycloak-*` (Keycloak IAM server - manages users, roles, OAuth2/OIDC)

**Wait**: Keycloak Running and responding

3. **Keycloak Proxy**:
   - `keycloak-proxy-*` (OAuth2 Proxy for protecting services)

**Keycloak Ready**: Authentication and authorization service available

---

#### Step 2: InfluxDB2 (Time-Series Database)
**Configuration** (from oran-override.yaml):
```yaml
common:
  influxdb2:
    enabled: true
```

**Pods Deployed**:
1. `influxdb2-*` (InfluxDB 2.x time-series database)

**Purpose**: Used by RAN PM for storing performance metrics

**Wait**: InfluxDB2 Running

---

#### Step 3: MinIO (Object Storage)
**Configuration** (from oran-override.yaml):
```yaml
common:
  minio:
    enabled: true
```

**Pods Deployed**:
1. `minio-*` (S3-compatible object storage)

**Purpose**: 
- File storage for rApps
- PM file storage
- Backup storage

**Wait**: MinIO Running

---

#### Step 4: OPA (Open Policy Agent)
**Configuration** (from oran-override.yaml):
```yaml
common:
  opa:
    enabled: true
  opa-rule-db:
    enabled: true
```

**Pods Deployed** (in order):

1. **OPA Rule Database**:
   - `opa-rule-db-*` (database for OPA policies)

**Wait**: OPA Rule DB Running

2. **OPA Engine**:
   - `opa-*` (Open Policy Agent - policy-based access control)

**Purpose**: Fine-grained authorization for NONRTRIC services

**Wait**: OPA Running and loaded with policies

---

#### Step 5: Kafka Client Tools
**Configuration** (from oran-override.yaml):
```yaml
common:
  kafka-client:
    enabled: true
```

**Pods Deployed**:
1. `kafka-client-*` (Kafka CLI tools pod - for debugging/testing)

**Purpose**: Provides kafka-console-producer, kafka-console-consumer, etc.

**Wait**: Kafka Client Running

---

#### Step 6: Redpanda Console (Kafka UI)
**Configuration** (from oran-override.yaml):
```yaml
common:
  redpanda-console:
    enabled: true
```

**Pods Deployed**:
1. `redpanda-console-*` (Web UI for Kafka cluster monitoring)

**Purpose**: 
- Browse Kafka topics
- View messages
- Monitor consumer groups
- Manage ACLs

**Wait**: Redpanda Console Running

---

### Layer 2: NONRTRIC Core Services

#### Step 7: Information Coordination Service (ICS/ECS)
**Configuration** (from oran-override.yaml):
```yaml
nonrtric:
  installInformationservice: true
informationservice:
  persistence:
    size: 2Gi
    storageClassName: smo-storage
  ingress:
    enabled: true
```

**Pods Deployed**:
1. `informationservice-*` or `enrichmentservice-*` (Information/Enrichment Coordination Service)

**Purpose**:
- Coordinates information types and producers
- Manages information jobs for consumers (rApps)
- Provides information discovery

**Storage**: 2Gi PVC using smo-storage

**Wait**: Information Service Running

**ICS Ready**: Information types and jobs can be registered

---

#### Step 8: Policy Management Service (A1PMS)
**Configuration** (from oran-override.yaml):
```yaml
nonrtric:
  installPms: true
policymanagementservice:
  persistence:
    size: 2Gi
    storageClassName: smo-storage
  ingress:
    enabled: true
```

**Pods Deployed**:
1. `policymanagementservice-*` (A1 Policy Management Service)

**Purpose**:
- Manages A1 policies across multiple Near-RT RICs
- Provides unified A1 interface to rApps
- Policy lifecycle management (create, update, delete)
- Connects to ONAP SDNC A1 Adapter (not using separate A1 controller)

**Note**: `installA1controller: false` - SDNC handles A1 interface

**Storage**: 2Gi PVC using smo-storage

**Wait**: A1PMS Running

**A1PMS Ready**: Can manage policies across RICs

---

#### Step 9: rApp Catalogue Service
**Configuration** (from oran-override.yaml):
```yaml
# Typically included with NONRTRIC, even if not explicitly listed
```

**Pods Deployed**:
1. `rappcatalogueservice-*` (rApp Catalogue Service)

**Purpose**:
- Registry for rApps
- rApp lifecycle management
- rApp metadata storage

**Wait**: rApp Catalogue Running

---

#### Step 10: DMaaP Adapter Service
**Configuration** (from oran-override.yaml):
```yaml
nonrtric:
  installDmaapadapterservice: true
```

**Pods Deployed**:
1. `dmaapadapterservice-*` (DMaaP/Kafka Adapter Service)

**Purpose**:
- Bridges ONAP Kafka topics to NONRTRIC consumers
- Protocol adaptation (DMaaP ↔ Kafka)
- Topic mapping and filtering

**Wait**: DMaaP Adapter Running

---

#### Step 11: DME Participant
**Configuration** (from oran-override.yaml):
```yaml
nonrtric:
  installDmeparticipant: true
```

**Pods Deployed**:
1. `dmeparticipant-*` (Data Management & Exposure Participant)

**Purpose**:
- Participates in ACM compositions
- Manages data exposure policies

**Wait**: DME Participant Running and registered with ONAP ACM Runtime

---

#### Step 12: rApp Manager
**Configuration** (from oran-override.yaml):
```yaml
nonrtric:
  installrAppmanager: true
```

**Pods Deployed**:
1. `rappmanager-*` (rApp Manager)

**Purpose**:
- Manages rApp lifecycle (deploy, undeploy, update)
- Interacts with:
  - ACM (ONAP) for automation compositions
  - Service Manager for service registration
  - DME for data management

**Wait**: rApp Manager Running

---

#### Step 13: CAPIF Core
**Configuration** (from oran-override.yaml):
```yaml
nonrtric:
  installCapifcore: true
```

**Pods Deployed**:
1. `capifcore-*` (Common API Framework Core)

**Purpose**:
- 3GPP Common API Framework implementation
- API discovery and exposure
- API access control
- API analytics

**Wait**: CAPIF Core Running

---

#### Step 14: Service Manager
**Configuration** (from oran-override.yaml):
```yaml
nonrtric:
  installServicemanager: true
```

**Pods Deployed**:
1. `servicemanager-*` (Service Manager)

**Purpose**:
- Service registration and discovery
- Service lifecycle management
- Integrates with CAPIF Core

**Wait**: Service Manager Running

---

#### Step 15: RAN PM (Performance Management)
**Configuration** (from oran-override.yaml):
```yaml
nonrtric:
  installRanpm: true
```

**Pods Deployed**:
1. `ranpm-*` (RAN PM collector and processor)
2. `ranpm-influxdb-*` (InfluxDB instance for PM data - if separate from common InfluxDB2)
3. `ranpm-kafka-producer-*` (Kafka producer for PM events)

**Purpose**:
- Collects PM files from O-RAN network elements
- Parses and processes PM data
- Stores in InfluxDB2
- Publishes PM events to Kafka

**Wait**: All RAN PM pods Running

---

#### Step 16: Kong API Gateway
**Configuration** (from oran-override.yaml):
```yaml
nonrtric:
  installKong: true
kong:
  ingressController:
    installCRDs: false
  admin:
    enabled: true
  kongpv:
    enabled: true
    persistence:
      storageClassName: smo-storage
```

**Pods Deployed** (in order):

1. **Kong PostgreSQL Database**:
   - `kong-postgresql-*` (Kong configuration database)

**Wait**: Kong DB Running

2. **Kong Gateway**:
   - `kong-*` (Kong API Gateway)

**Purpose**:
- API Gateway for NONRTRIC services
- Rate limiting, authentication, authorization
- API routing and transformation

**Wait**: Kong Running

3. **Kong Ingress Controller**:
   - `kong-controller-*` (Kubernetes Ingress controller)

**Note**: `installCRDs: false` - CRDs installed separately

**Wait**: Kong Ingress Controller Running

---

#### Step 17: NONRTRIC Gateway
**Configuration** (from oran-override.yaml):
```yaml
nonrtric:
  installNonrtricgateway: true
common:
  ingressClassName: kong
```

**Pods Deployed**:
1. `nonrtricgateway-*` (NONRTRIC API Gateway - possibly Spring Cloud Gateway or additional Kong instance)

**Purpose**:
- Unified entry point for NONRTRIC APIs
- Request routing to backend services
- Uses Kong as ingress class

**Wait**: NONRTRIC Gateway Running

---

#### Step 18: Control Panel (Web UI)
**Configuration** (from oran-override.yaml):
```yaml
nonrtric:
  installControlpanel: true
controlpanel:
  ingress:
    enabled: false
```

**Pods Deployed**:
1. `controlpanel-*` (NONRTRIC Control Panel - Angular-based web UI)

**Purpose**:
- Web UI for NONRTRIC management
- Policy management interface
- Information type/job management
- rApp management

**Wait**: Control Panel Running

---

### Layer 3: Simulators and Test Tools

#### Step 19: A1 Simulators
**Configuration** (from oran-override.yaml):
```yaml
nonrtric:
  installA1simulator: true
a1simulator:
  a1Sims:
    - name: a1-sim-osc-0
      a1Version: OSC_2.1.0
      allowHttp: true
    - name: a1-sim-osc-1
      a1Version: OSC_2.1.0
      allowHttp: true
    - name: a1-sim-std-0
      a1Version: STD_1.1.3
      allowHttp: true
    - name: a1-sim-std-1
      a1Version: STD_1.1.3
      allowHttp: true
    - name: a1-sim-std2-0
      a1Version: STD_2.0.0
      allowHttp: true
    - name: a1-sim-std2-1
      a1Version: STD_2.0.0
      allowHttp: true
```

**Pods Deployed** (6 simulators):
1. `a1-sim-osc-0-*` (A1 Simulator - O-RAN SC version 2.1.0)
2. `a1-sim-osc-1-*` (A1 Simulator - O-RAN SC version 2.1.0)
3. `a1-sim-std-0-*` (A1 Simulator - O-RAN Alliance STD version 1.1.3)
4. `a1-sim-std-1-*` (A1 Simulator - O-RAN Alliance STD version 1.1.3)
5. `a1-sim-std2-0-*` (A1 Simulator - O-RAN Alliance STD version 2.0.0)
6. `a1-sim-std2-1-*` (A1 Simulator - O-RAN Alliance STD version 2.0.0)

**Purpose**:
- Simulate Near-RT RICs for testing
- Test different A1 interface versions
- Used by A1PMS for testing policy distribution

**Wait**: All A1 simulators Running

---

#### Step 20: Topology Server
**Configuration** (from oran-override.yaml):
```yaml
nonrtric:
  installTopology: true
```

**Pods Deployed**:
1. `topology-server-*` (Network topology simulator)

**Purpose**:
- Simulates O-RAN network topology
- Provides topology information to services
- Used for testing and visualization

**Wait**: Topology Server Running

---

### Layer 4: Patches to ONAP Components

These are Kubernetes Jobs that run as Helm post-install hooks. They modify already-deployed ONAP components.

**Configuration** (from oran-override.yaml):
```yaml
common:
  patch:
    strimzi: true
    vescollector: true
    policy: true
    cps: true
```

#### Patch Job 1: Strimzi OAuth Listener
**Hook Weight**: 10 (runs first)

**Pod Deployed**:
1. `r3-dev-nonrtric-patch-strimzi-*` (Job)

**Actions**:
- Waits for `onap-strimzi` Kafka cluster to be Ready
- Patches Kafka resource in ONAP namespace to add OAuth listener
- Configures Keycloak as OAuth provider
- Enables secure Kafka access from NONRTRIC with OAuth tokens

**Target**: `kafka/onap-strimzi` in namespace `onap`

**Wait**: Patch job Completed

---

#### Patch Job 2: VES Collector Schema Update
**Hook Weight**: 20

**Pod Deployed**:
1. `r3-dev-nonrtric-patch-vescollector-*` (Job)

**Actions**:
- Waits for VES Collector to be Running
- Downloads 3GPP Release 18 VES event schemas
- Creates ConfigMap with Rel-18 schemas
- Patches VES Collector deployment to mount schemas
- Restarts VES Collector to load new schemas

**Target**: `deployment/onap-dcae-ves-collector` in namespace `onap`

**Purpose**: Enables VES to validate O-RAN-specific events (3GPP Rel-18)

**Wait**: Patch job Completed, VES Collector restarted

---

#### Patch Job 3: Policy Kafka User Wildcard Access
**Hook Weight**: 30

**Pod Deployed**:
1. `r3-dev-nonrtric-patch-policy-*` (Job)

**Actions**:
- Patches `KafkaUser/onap-policy-kafka-user` in ONAP namespace
- Grants wildcard (`*`) access to all Kafka topics
- Enables Policy Framework to create dynamic topics for rApp integration

**Target**: `kafkauser/onap-policy-kafka-user` in namespace `onap`

**Wait**: Patch job Completed

---

#### Patch Job 4: CPS Kafka User Creation
**Hook Weight**: 40

**Pod Deployed**:
1. `r3-dev-nonrtric-patch-cps-*` (Job)

**Actions**:
- Creates `KafkaUser/cps-kafka-user` in ONAP namespace
- Configures SCRAM-SHA-512 authentication
- Grants access to `cps-*` topics (prefix-based)
- Enables CPS to publish configuration change events to Kafka

**Target**: Creates new `kafkauser/cps-kafka-user` in namespace `onap`

**Wait**: Patch job Completed, KafkaUser Ready

---

**WAIT POINT**: All NONRTRIC pods must be Running or Completed before proceeding to Phase 3

**Verification**:
```bash
kubectl get pods -n nonrtric
# Expected: All pods in Running state (except completed Jobs)

# Verify patches were applied
kubectl get kafka onap-strimzi -n onap -o yaml | grep -A 10 oauth
kubectl get kafkauser -n onap
kubectl get configmap ves-rel18-schema -n onap
```

---

## PHASE 3: Additional SMO Components - `install-smo.sh`

**Helm Command** (conceptual):
```bash
helm install smo oran/smo \
  --namespace smo \
  --create-namespace \
  -f helm-override/default/oran-override.yaml
```

**Note**: The `smo:` section is in `oran-override.yaml`

**Namespace**: `smo` (or possibly `nonrtric` depending on configuration)

---

### TEIV (Topology & Inventory)

**Configuration** (from oran-override.yaml):
```yaml
smo:
  installTeiv: true
  pgsqlvolume:
    storageClassName: smo-storage
topology-exposure-inventory:
  postgresql:
    primary:
      persistence:
        storageClass: smo-storage
```

#### Step 1: TEIV PostgreSQL Database
**Pods Deployed**:
1. `topology-exposure-inventory-postgresql-*` (PostgreSQL for TEIV)

**Storage**: Uses `smo-storage` StorageClass

**Wait**: TEIV PostgreSQL Running

---

#### Step 2: TEIV Core Services
**Pods Deployed**:
1. `topology-exposure-*` (Topology Exposure service - provides topology API)
2. `topology-ingestion-*` (Topology Ingestion service - ingests topology data)

**Purpose**:
- Maintains O-RAN topology and inventory
- Exposes topology via REST APIs
- Integrates with O-RAN O1 interface

**Wait**: TEIV services Running

---

#### Step 3: TEIV Adapters
**Pods Deployed**:
1. `ncmp-to-teiv-adapter-*` (NCMP to TEIV adapter - bridges CPS NCMP to TEIV)
2. `focom-to-teiv-adapter-*` (Fault/Object/Configuration Management to TEIV adapter)

**Purpose**:
- **NCMP Adapter**: Syncs network configuration from CPS to TEIV
- **FOCOM Adapter**: Ingests fault, object, and configuration data into TEIV

**Wait**: All adapters Running

---

**Secrets Handling**:

**Configuration** (from oran-override.yaml):
```yaml
smo:
  secrets:
    - name: topology-exposure-ku
      dependsOn: smo.installTeiv
    - name: topology-ingestion-ku
      dependsOn: smo.installTeiv
    - name: ncmp-to-teiv-adapter-ku
      dependsOn: smo.installTeiv
    - name: focom-to-teiv-adapter-ku
      dependsOn: smo.installTeiv
    - name: redpanda-console-ku
      dependsOn: nonrtric.installRanpm

nonrtric:
  secrets:
    - name: dmeparticipant-ku
      dependsOn: nonrtric.installDmeparticipant
```

These secrets are Kafka credentials (KafkaUser secrets) that are:
1. Created in the ONAP namespace by Strimzi
2. Copied to SMO/NONRTRIC namespaces
3. Used by services to authenticate to Kafka

The secrets contain:
- SCRAM-SHA-512 username/password
- CA certificate for TLS

---

**WAIT POINT**: All SMO pods must be Running

**Verification**:
```bash
kubectl get pods -n smo
# or
kubectl get pods -n nonrtric | grep -E "topology|teiv|ncmp|focom"
```

---

## PHASE 4: Post-Configuration - `postconfigure-smo.sh`

**Purpose**: Post-deployment validation, configuration, and setup tasks.

**Activities** (typical - actual script may vary):

### Step 1: Verify All Deployments
```bash
# Check all namespaces for pod status
kubectl get pods -n openebs
kubectl get pods -n ingress-nginx
kubectl get pods -n cert-manager
kubectl get pods -n strimzi-system
kubectl get pods -n mariadb-system
kubectl get pods -n onap
kubectl get pods -n nonrtric
kubectl get pods -n smo
```

---

### Step 2: Configure Keycloak Realms and Users
- Create NONRTRIC realm
- Configure OAuth2 clients
- Create service accounts for inter-service communication
- Set up user roles and permissions

---

### Step 3: Initialize Service Registrations
- Register services with Service Manager
- Register APIs with CAPIF Core
- Configure Kong routes and plugins

---

### Step 4: Load Initial Data
- Load default policies into Policy Framework
- Register default information types in ICS
- Configure default RIC connections in A1PMS

---

### Step 5: Network Configuration
- Configure SDNR with initial network elements (if any)
- Set up NETCONF Call-Home server certificates
- Configure VES event routing rules

---

### Step 6: Validate Integrations
- Test ONAP ↔ NONRTRIC connectivity
- Verify Kafka connectivity from all services
- Test A1 interface (SDNC ↔ A1PMS ↔ Simulators)
- Validate TEIV topology synchronization

---

### Step 7: Generate and Display Access Information
```bash
echo "=========================================="
echo "O-RAN SMO Installation Complete"
echo "=========================================="
echo ""
echo "NONRTRIC Control Panel: http://<ingress-ip>/nonrtric"
echo "SDNR ODLUX UI: http://<ingress-ip>/odlux"
echo "Kong Admin API: http://<kong-admin-ip>:8001"
echo "Keycloak: https://<keycloak-ip>:8443"
echo ""
echo "Default Credentials:"
echo "  ODLUX: admin / Kp8bJ4SXszM0WXlhak3eHlcse2gAw84vaoGGmJvUy2U"
echo "  Keycloak: admin / <check secret>"
echo "=========================================="
```

---

**END OF PHASE 4** - SMO is fully deployed and configured

---

## Complete Deployment Summary

### Total Namespaces Created:
1. `openebs` - Storage infrastructure
2. `ingress-nginx` - Ingress controller
3. `cert-manager` - Certificate management
4. `strimzi-system` - Kafka operator
5. `mariadb-system` - MariaDB operator
6. `onap` - ONAP components
7. `nonrtric` - NONRTRIC components
8. `smo` - SMO-specific components (or merged with nonrtric)

### Total Pod Count (Approximate):
- **Phase 0 (Infrastructure)**: ~10 pods
- **Phase 1 (ONAP)**: ~20-30 pods
- **Phase 2 (NONRTRIC)**: ~30-40 pods
- **Phase 3 (SMO)**: ~5-10 pods
- **Total**: ~65-90 pods

### Deployment Timeline (Typical):
- **Phase 0**: 5-10 minutes
- **Phase 1**: 30-60 minutes (SDNC/SDNR can be slow to start)
- **Phase 2**: 20-40 minutes
- **Phase 3**: 10-15 minutes
- **Phase 4**: 5-10 minutes
- **Total**: ~70-135 minutes (1.2 - 2.25 hours)

### Critical Path Dependencies:
```
OpenEBS → MariaDB Operator → MariaDB Instance → SDNC
                            → PostgreSQL → CPS
Strimzi Operator → Kafka Cluster → SDNR (Kafka integration)
                                  → Policy Framework
                                  → VES Collector
                                  → NONRTRIC services
Keycloak → Strimzi OAuth patch
ONAP (all) → NONRTRIC deployment
NONRTRIC (all) → SMO deployment
```

---

## Key Integration Points

### ONAP ↔ NONRTRIC:
1. **A1 Interface**: SDNC A1 Adapter ↔ A1PMS
2. **Kafka**: DMaaP Adapter connects to ONAP Kafka
3. **ACM**: Policy ACM A1PMS Participant ↔ A1PMS
4. **OAuth**: Keycloak (NONRTRIC) secures Kafka (ONAP)

### SDNR ↔ Network Elements:
1. **NETCONF Call-Home**: Devices connect to SDNR
2. **VES Events**: SDNR → Kafka → VES Collector
3. **Configuration**: SDNR → CPS → TEIV

### rApps Integration:
1. **Policies**: rApp → A1PMS → SDNC → Near-RT RIC
2. **Information**: rApp → ICS → Information Producers
3. **Services**: rApp → Service Manager → CAPIF Core
4. **Deployment**: rApp Manager → ACM → K8s Participant

---

## Verification Commands

### Check All Pods:
```bash
kubectl get pods -A | grep -E "openebs|ingress|cert-manager|strimzi|mariadb|onap|nonrtric|smo"
```

### Check ONAP Services:
```bash
kubectl get pods -n onap -o wide
kubectl get svc -n onap
kubectl get ingress -n onap
```

### Check NONRTRIC Services:
```bash
kubectl get pods -n nonrtric -o wide
kubectl get svc -n nonrtric
kubectl get ingress -n nonrtric
```

### Check Kafka:
```bash
kubectl get kafka -n onap
kubectl get kafkauser -n onap
kubectl get kafkatopic -n onap
```

### Check Storage:
```bash
kubectl get pvc -A
kubectl get pv
kubectl get sc
```

### Check Patches Applied:
```bash
# Strimzi OAuth listener
kubectl get kafka onap-strimzi -n onap -o jsonpath='{.spec.kafka.listeners}' | jq

# VES Rel-18 schema
kubectl get configmap ves-rel18-schema -n onap

# Policy Kafka user
kubectl get kafkauser onap-policy-kafka-user -n onap -o yaml

# CPS Kafka user
kubectl get kafkauser cps-kafka-user -n onap -o yaml
```

---

## Troubleshooting Common Issues

### 1. MariaDB Not Starting
```bash
# Check operator logs
kubectl logs -n mariadb-system deployment/mariadb-operator

# Check MariaDB pod events
kubectl describe pod onap-mariadb-galera-0 -n onap

# Common issue: PVC not bound
kubectl get pvc -n onap | grep mariadb
```

### 2. SDNC Taking Too Long
```bash
# Check SDNC logs
kubectl logs -n onap deployment/onap-sdnc -f

# SDNC waits for MariaDB and Kafka
kubectl get pods -n onap | grep -E "mariadb|kafka"
```

### 3. Kafka Not Ready
```bash
# Check Strimzi operator logs
kubectl logs -n strimzi-system deployment/strimzi-cluster-operator

# Check Kafka resource status
kubectl get kafka onap-strimzi -n onap -o yaml | grep -A 10 status
```

### 4. Patch Jobs Failing
```bash
# List patch jobs
kubectl get jobs -n nonrtric | grep patch

# Check specific job logs
kubectl logs -n nonrtric job/<job-name>

# Common issue: Insufficient RBAC
kubectl get clusterrole,clusterrolebinding -n nonrtric | grep patch
```

### 5. Services Not Accessible
```bash
# Check ingress
kubectl get ingress -A

# Check Kong gateway
kubectl get pods -n nonrtric | grep kong
kubectl logs -n nonrtric deployment/kong

# Check service endpoints
kubectl get endpoints -n nonrtric
```

---

## Complete Installation Script Reference

```bash
#!/bin/bash

# Complete O-RAN SMO Installation
# Executes all 5 phases in order

set -e

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

echo "Starting O-RAN SMO Installation..."
echo "Estimated time: 70-135 minutes"
echo ""

# Phase 0: Infrastructure
echo "=========================================="
echo "PHASE 0: Infrastructure Setup"
echo "=========================================="
"$SCRIPT_DIR/scripts/sub-scripts/preconfigure-smo.sh"

# Phase 1: ONAP
echo ""
echo "=========================================="
echo "PHASE 1: ONAP Deployment"
echo "=========================================="
"$SCRIPT_DIR/scripts/sub-scripts/install-onap.sh"

# Wait for ONAP
echo "Waiting for ONAP to be fully operational..."
kubectl wait --for=condition=Ready pods --all -n onap --timeout=1800s

# Phase 2: NONRTRIC
echo ""
echo "=========================================="
echo "PHASE 2: NONRTRIC Deployment"
echo "=========================================="
"$SCRIPT_DIR/scripts/sub-scripts/install-nonrtric.sh"

# Wait for NONRTRIC
echo "Waiting for NONRTRIC to be fully operational..."
kubectl wait --for=condition=Ready pods --all -n nonrtric --timeout=1800s

# Phase 3: SMO
echo ""
echo "=========================================="
echo "PHASE 3: SMO Components Deployment"
echo "=========================================="
"$SCRIPT_DIR/scripts/sub-scripts/install-smo.sh"

# Wait for SMO
echo "Waiting for SMO to be fully operational..."
kubectl wait --for=condition=Ready pods --all -n smo --timeout=600s

# Phase 4: Post-configuration
echo ""
echo "=========================================="
echo "PHASE 4: Post-Configuration"
echo "=========================================="
"$SCRIPT_DIR/scripts/sub-scripts/postconfigure-smo.sh"

echo ""
echo "=========================================="
echo "O-RAN SMO Installation Complete!"
echo "=========================================="
```

---

**END OF DOCUMENT**
