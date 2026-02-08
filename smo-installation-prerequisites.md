# O-RAN SMO Installation Prerequisites
## System and Kubernetes Cluster Requirements

This document outlines all prerequisites that must be satisfied BEFORE beginning the O-RAN SMO installation.

---

## Table of Contents
1. [Hardware Requirements](#hardware-requirements)
2. [Operating System Requirements](#operating-system-requirements)
3. [System Configuration](#system-configuration)
4. [Kubernetes Cluster Requirements](#kubernetes-cluster-requirements)
5. [Network Requirements](#network-requirements)
6. [Storage Requirements](#storage-requirements)
7. [Container Runtime Requirements](#container-runtime-requirements)
8. [External Dependencies](#external-dependencies)
9. [Pre-Installation Validation](#pre-installation-validation)

---

## 1. Hardware Requirements

### Minimum Configuration (Testing/Development)
- **CPU**: 8 cores (16 threads recommended)
- **RAM**: 32 GB
- **Disk**: 200 GB SSD/NVMe
- **Network**: 1 Gbps NIC

### Recommended Configuration (Production)
- **CPU**: 16 cores (32 threads)
- **RAM**: 64 GB
- **Disk**: 500 GB SSD/NVMe (NVMe preferred for IOPS)
- **Network**: 10 Gbps NIC
- **Multiple Disks**: Separate disks for:
  - OS and Kubernetes (50 GB)
  - Container images (100 GB)
  - Persistent volumes (350 GB+)

### Resource Distribution (Approximate)

| Component | CPU (cores) | Memory (GB) | Storage (GB) |
|-----------|-------------|-------------|--------------|
| Kubernetes Control Plane | 2 | 4 | 20 |
| ONAP Components | 3-4 | 12-16 | 50 |
| NONRTRIC Components | 2-3 | 8-12 | 30 |
| Infrastructure (OpenEBS, Ingress, etc.) | 1-2 | 4-6 | 20 |
| Kafka + ZooKeeper | 1-2 | 4-6 | 30 |
| Databases (MariaDB, PostgreSQL) | 1-2 | 4-6 | 50 |
| **Total Minimum** | **8** | **32** | **200** |
| **Total Recommended** | **16** | **64** | **500** |

---

## 2. Operating System Requirements

### Supported Operating Systems
- **Ubuntu**: 20.04 LTS, 22.04 LTS (Recommended)
- **CentOS**: 7.x, 8.x (Stream)
- **RHEL**: 7.x, 8.x
- **Debian**: 10, 11

### Ubuntu 22.04 LTS (Recommended)
```bash
# Check OS version
lsb_release -a

# Expected output:
# Distributor ID: Ubuntu
# Description:    Ubuntu 22.04.x LTS
# Release:        22.04
# Codename:       jammy
```

### System Updates
```bash
# Update system packages
sudo apt update
sudo apt upgrade -y

# Install essential packages
sudo apt install -y \
  curl \
  wget \
  git \
  vim \
  net-tools \
  iputils-ping \
  dnsutils \
  software-properties-common \
  apt-transport-https \
  ca-certificates \
  gnupg \
  lsb-release \
  jq \
  make
```

---

## 3. System Configuration

### 3.1 Kernel Parameters

#### IP Forwarding (REQUIRED)
```bash
# Enable IP forwarding (required for Kubernetes networking)
sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl -w net.ipv6.conf.all.forwarding=1

# Make permanent
cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes.conf
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF

# Apply immediately
sudo sysctl --system
```

#### Bridge Netfilter (REQUIRED)
```bash
# Load br_netfilter module
sudo modprobe br_netfilter

# Make permanent
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
br_netfilter
overlay
EOF

# Verify
lsmod | grep br_netfilter
# Should show: br_netfilter
```

#### Disable Swap (REQUIRED for Kubernetes)
```bash
# Disable swap immediately
sudo swapoff -a

# Disable swap permanently
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# Verify
free -h | grep -i swap
# Swap should show 0B total
```

#### File Descriptor Limits
```bash
# Increase file descriptor limits (required for many pods)
cat <<EOF | sudo tee /etc/security/limits.d/99-kubernetes.conf
* soft nofile 65536
* hard nofile 65536
* soft nproc 32768
* hard nproc 32768
root soft nofile 65536
root hard nofile 65536
root soft nproc 32768
root hard nproc 32768
EOF

# Verify (requires logout/login)
ulimit -n
# Should show: 65536
```

#### Kernel Modules for Storage
```bash
# Load required kernel modules for OpenEBS
sudo modprobe iscsi_tcp
sudo modprobe dm_snapshot
sudo modprobe dm_mirror
sudo modprobe dm_thin_pool

# Make permanent
cat <<EOF | sudo tee -a /etc/modules-load.d/openebs.conf
iscsi_tcp
dm_snapshot
dm_mirror
dm_thin_pool
EOF
```

---

### 3.2 Firewall Configuration

#### Option 1: Disable Firewall (Simplest for Testing)
```bash
# Ubuntu/Debian
sudo ufw disable
sudo ufw status
# Status: inactive

# CentOS/RHEL
sudo systemctl stop firewalld
sudo systemctl disable firewalld
sudo systemctl status firewalld
# Should show: inactive (dead)
```

#### Option 2: Configure Firewall Rules (Production)

**Required Ports**:

| Port Range | Protocol | Purpose | Source |
|------------|----------|---------|--------|
| 6443 | TCP | Kubernetes API Server | All nodes |
| 2379-2380 | TCP | etcd Server Client API | Control plane |
| 10250 | TCP | Kubelet API | All nodes |
| 10251 | TCP | kube-scheduler | Control plane |
| 10252 | TCP | kube-controller-manager | Control plane |
| 10255 | TCP | Read-only Kubelet API | All nodes |
| 30000-32767 | TCP | NodePort Services | External |
| 80, 443 | TCP | Ingress HTTP/HTTPS | External |
| 9092 | TCP | Kafka | Internal |
| 2181 | TCP | ZooKeeper | Internal |
| 3306 | TCP | MariaDB | Internal |
| 5432 | TCP | PostgreSQL | Internal |

**Ubuntu/Debian (ufw)**:
```bash
# Allow Kubernetes API
sudo ufw allow 6443/tcp

# Allow etcd
sudo ufw allow 2379:2380/tcp

# Allow Kubelet
sudo ufw allow 10250/tcp

# Allow NodePort range
sudo ufw allow 30000:32767/tcp

# Allow Ingress
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Enable firewall
sudo ufw enable
```

**CentOS/RHEL (firewalld)**:
```bash
sudo firewall-cmd --permanent --add-port=6443/tcp
sudo firewall-cmd --permanent --add-port=2379-2380/tcp
sudo firewall-cmd --permanent --add-port=10250/tcp
sudo firewall-cmd --permanent --add-port=10251/tcp
sudo firewall-cmd --permanent --add-port=10252/tcp
sudo firewall-cmd --permanent --add-port=30000-32767/tcp
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload
```

---

### 3.3 SELinux Configuration

#### Option 1: Disable SELinux (Simplest)
```bash
# CentOS/RHEL only
sudo setenforce 0
sudo sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

# Verify
getenforce
# Should show: Permissive or Disabled
```

#### Option 2: Configure SELinux Policies (Production)
```bash
# Install container-selinux
sudo yum install -y container-selinux

# Set booleans for containers
sudo setsebool -P container_manage_cgroup on
```

---

### 3.4 AppArmor Configuration

```bash
# Ubuntu/Debian - Ensure AppArmor is loaded
sudo systemctl status apparmor

# Should be active (running)
```

---

### 3.5 Time Synchronization (CRITICAL)

```bash
# Install chrony or ntp
sudo apt install -y chrony

# Enable and start
sudo systemctl enable chronyd
sudo systemctl start chronyd

# Verify time sync
chronyc tracking
chronyc sources

# Time should be synchronized
timedatectl
# Should show: "System clock synchronized: yes"
```

**Why Critical**: 
- Kafka/ZooKeeper require accurate time
- Certificate validation
- Log correlation
- Distributed system coordination

---

### 3.6 DNS Configuration

```bash
# Verify DNS resolution
nslookup google.com
dig google.com

# Check /etc/resolv.conf
cat /etc/resolv.conf
# Should have valid nameservers

# If using systemd-resolved (Ubuntu 22.04)
sudo systemctl status systemd-resolved
resolvectl status
```

**Required DNS**:
- Must resolve external domains (for pulling images)
- Must be able to resolve `.cluster.local` after Kubernetes installation

---

### 3.7 Hostname Configuration

```bash
# Set unique hostname
sudo hostnamectl set-hostname smo-node-1

# Update /etc/hosts
cat <<EOF | sudo tee -a /etc/hosts
127.0.0.1   localhost
127.0.1.1   smo-node-1

# Add your node's IP and hostname
<NODE_IP>   smo-node-1
EOF

# Verify
hostname
hostname -f
```

---

## 4. Kubernetes Cluster Requirements

### 4.1 Kubernetes Version

**Supported Versions**:
- **Kubernetes**: 1.24, 1.25, 1.26, 1.27 (check ONAP OOM compatibility)
- **Recommended**: 1.26.x

```bash
# After Kubernetes installation, verify version
kubectl version --short

# Expected:
# Client Version: v1.26.x
# Server Version: v1.26.x
```

### 4.2 Container Runtime

**Supported Runtimes**:
- **containerd** (Recommended - 1.6.x or 1.7.x)
- **CRI-O** (1.24+)
- **Docker Engine with cri-dockerd** (Not recommended - deprecated)

**Containerd Configuration**:
```bash
# Install containerd
sudo apt install -y containerd

# Configure containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml

# Enable SystemdCgroup
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# Restart containerd
sudo systemctl restart containerd
sudo systemctl enable containerd

# Verify
sudo systemctl status containerd
sudo ctr version
```

### 4.3 Kubelet Configuration

**Required Kubelet Flags** (typically set during cluster init):
```yaml
# /var/lib/kubelet/config.yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cgroupDriver: systemd
maxPods: 250  # Increase if running many pods
evictionHard:
  memory.available: "200Mi"
  nodefs.available: "10%"
featureGates:
  LocalStorageCapacityIsolation: true
```

### 4.4 CNI Plugin

**Supported CNI Plugins**:
- **Calico** (Recommended)
- **Flannel**
- **Weave Net**
- **Multus** (for multi-interface support)

**Calico Installation** (example):
```bash
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml

# Verify
kubectl get pods -n kube-system | grep calico
```

**CNI Requirements**:
- Must support NetworkPolicies
- Must assign Pod IPs from cluster CIDR
- Must enable inter-pod communication

### 4.5 Cluster Sizing

#### Single-Node Cluster (Testing)
```bash
# MicroK8s example
sudo snap install microk8s --classic --channel=1.26

# Allow running workloads on control plane
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

#### Multi-Node Cluster (Production)
- **Control Plane Nodes**: 1 (or 3 for HA)
- **Worker Nodes**: 3+ (for pod distribution and HA)

**Node Roles**:
```bash
# Control plane node should have taint
kubectl describe node <control-plane-node> | grep Taints
# Taints: node-role.kubernetes.io/control-plane:NoSchedule

# Worker nodes should be untainted
kubectl describe node <worker-node> | grep Taints
# Taints: <none>
```

### 4.6 Cluster Networking

**Pod Network CIDR**:
```bash
# Typically: 10.244.0.0/16 or 10.1.0.0/16
# Should not overlap with:
# - Node network
# - Service CIDR
# - External networks

# Verify
kubectl cluster-info dump | grep -m 1 cluster-cidr
```

**Service CIDR**:
```bash
# Typically: 10.96.0.0/12
# Should not overlap with Pod CIDR or Node network

# Verify
kubectl cluster-info dump | grep -m 1 service-cluster-ip-range
```

**DNS**:
```bash
# CoreDNS should be running
kubectl get pods -n kube-system | grep coredns

# Test DNS
kubectl run -it --rm debug --image=busybox --restart=Never -- nslookup kubernetes.default
# Should resolve to service IP
```

---

## 5. Network Requirements

### 5.1 External Connectivity

**Required Outbound Access**:
- **Docker Hub**: docker.io (for base images)
- **ONAP Nexus**: nexus3.onap.org (for ONAP images)
- **O-RAN SC Nexus**: nexus3.o-ran-sc.org (for O-RAN images)
- **GitHub**: github.com, raw.githubusercontent.com (for charts and scripts)
- **Ubuntu/Debian Repos**: archive.ubuntu.com, security.ubuntu.com
- **Helm Charts**: charts.helm.sh, kubernetes.github.io

**Test Connectivity**:
```bash
# Test Docker Hub
curl -I https://registry-1.docker.io

# Test ONAP Nexus
curl -I https://nexus3.onap.org

# Test O-RAN SC Nexus
curl -I https://nexus3.o-ran-sc.org

# Test GitHub
curl -I https://github.com

# All should return HTTP 200 or 301
```

### 5.2 Proxy Configuration (If Behind Corporate Proxy)

```bash
# Set proxy environment variables
export HTTP_PROXY=http://proxy.example.com:8080
export HTTPS_PROXY=http://proxy.example.com:8080
export NO_PROXY=localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.cluster.local,.svc

# Make permanent in /etc/environment
sudo tee -a /etc/environment <<EOF
HTTP_PROXY=http://proxy.example.com:8080
HTTPS_PROXY=http://proxy.example.com:8080
NO_PROXY=localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.cluster.local,.svc
EOF

# Configure Docker/containerd proxy
sudo mkdir -p /etc/systemd/system/containerd.service.d
cat <<EOF | sudo tee /etc/systemd/system/containerd.service.d/http-proxy.conf
[Service]
Environment="HTTP_PROXY=http://proxy.example.com:8080"
Environment="HTTPS_PROXY=http://proxy.example.com:8080"
Environment="NO_PROXY=localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16"
EOF

sudo systemctl daemon-reload
sudo systemctl restart containerd
```

### 5.3 Network Policies

**Kubernetes NetworkPolicy Support**: Ensure CNI supports NetworkPolicies

```bash
# Test NetworkPolicy support (after CNI installation)
kubectl create namespace test-netpol
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: test-policy
  namespace: test-netpol
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
EOF

kubectl get networkpolicy -n test-netpol
# Should show the policy

kubectl delete namespace test-netpol
```

---

## 6. Storage Requirements

### 6.1 Local Storage

**Minimum Disk Space**:
- **/ (root)**: 50 GB
- **/var/lib/containerd**: 100 GB (container images)
- **/var/lib/kubelet**: 50 GB (pod ephemeral storage)
- **Persistent Volume Path** (e.g., /mnt/data or /dockerdata-nfs): 200 GB

**Verify Disk Space**:
```bash
df -h
# Check available space on all mount points

# Recommended layout:
# /           50G
# /var/lib    200G (or separate /var/lib/containerd and /var/lib/kubelet)
# /mnt/data   200G (for PVs)
```

### 6.2 OpenEBS Prerequisites

**Required Packages**:
```bash
# Install iSCSI initiator (required for OpenEBS cStor)
sudo apt install -y open-iscsi
sudo systemctl enable iscsid
sudo systemctl start iscsid

# Verify
sudo systemctl status iscsid
# Should be active (running)
```

**Disk Requirements for OpenEBS**:
- **LocalPV hostpath**: Uses node's local filesystem (minimum)
- **LocalPV device**: Requires unmounted block devices
- **cStor**: Requires block devices or loop devices (for testing)

**Prepare Block Devices** (if using cStor or device mode):
```bash
# List available block devices
lsblk

# Example output:
# sda      8:0    0   100G  0 disk
# ├─sda1   8:1    0    50G  0 part /
# └─sda2   8:2    0    50G  0 part
# sdb      8:16   0   200G  0 disk    <- Available for OpenEBS

# Ensure block device is unmounted and unformatted
sudo wipefs -a /dev/sdb  # WARNING: Destroys data!
```

**Prepare Directory for hostpath** (simplest approach):
```bash
# Create directory for LocalPV hostpath
sudo mkdir -p /mnt/data/smo-storage

# Set permissions
sudo chmod 755 /mnt/data/smo-storage

# If using NFS mount
# sudo apt install -y nfs-common
# sudo mount -t nfs <nfs-server>:/export/smo-storage /mnt/data/smo-storage
```

### 6.3 StorageClass Requirements

**After OpenEBS installation, verify StorageClass exists**:
```bash
kubectl get sc

# Expected output:
# NAME          PROVISIONER                    RECLAIMPOLICY   VOLUMEBINDINGMODE
# smo-storage   openebs.io/local               Delete          WaitForFirstConsumer
```

**StorageClass must support**:
- Dynamic provisioning
- `ReadWriteOnce` access mode (minimum)
- `Delete` or `Retain` reclaim policy
- `WaitForFirstConsumer` volume binding mode (recommended)

### 6.4 Persistent Volume Requirements

**Total PV Capacity Needed** (approximate):
- **MariaDB**: 10 GB
- **PostgreSQL**: 10 GB
- **Kafka**: 30 GB (3 x 10 GB with replicaCount=1, only 1 used)
- **ZooKeeper**: 10 GB (3 x 10 GB with replicaCount=1, only 1 used)
- **CPS**: 5 GB
- **Policy**: 5 GB
- **Information Service**: 2 GB
- **A1PMS**: 2 GB
- **Kong**: 1 GB
- **TEIV PostgreSQL**: 10 GB
- **Other services**: 20 GB
- **Total**: ~100-150 GB

**Verify Available Space**:
```bash
# Check available space on PV path
df -h /mnt/data
# Should have at least 150 GB available
```

---

## 7. Container Runtime Requirements

### 7.1 Image Registry Access

**Image Registries Used**:
- `docker.io` (Docker Hub)
- `nexus3.onap.org:10001` (ONAP)
- `nexus3.o-ran-sc.org:10002` (O-RAN)
- `quay.io` (various operators)
- `gcr.io` (Google Container Registry - for some base images)
- `k8s.gcr.io` or `registry.k8s.io` (Kubernetes components)

**Test Image Pull**:
```bash
# Test pulling an image
sudo ctr image pull docker.io/library/busybox:latest

# Or with crictl
sudo crictl pull docker.io/library/busybox:latest

# Verify
sudo crictl images | grep busybox
```

**Registry Authentication** (if required):
```bash
# Create registry credentials secret (example)
kubectl create secret docker-registry regcred \
  --docker-server=nexus3.onap.org:10001 \
  --docker-username=<username> \
  --docker-password=<password> \
  --docker-email=<email>

# Add to default service account
kubectl patch serviceaccount default -p '{"imagePullSecrets": [{"name": "regcred"}]}'
```

### 7.2 Image Pull Rate Limits

**Docker Hub Rate Limits**:
- Anonymous: 100 pulls / 6 hours per IP
- Authenticated: 200 pulls / 6 hours per user

**Mitigation Strategies**:
1. **Authenticate with Docker Hub**:
```bash
# Create Docker Hub secret
kubectl create secret docker-registry dockerhub \
  --docker-server=docker.io \
  --docker-username=<your-username> \
  --docker-password=<your-password>
```

2. **Use Local Registry** (recommended for production):
```bash
# Deploy local registry
kubectl create namespace registry
kubectl create deployment registry --image=registry:2 -n registry
kubectl expose deployment registry --port=5000 --type=NodePort -n registry
```

3. **Pre-pull Critical Images**:
```bash
# Pull images before installation
sudo ctr image pull docker.io/library/busybox:latest
sudo ctr image pull docker.io/library/alpine:latest
# ... etc
```

---

## 8. External Dependencies

### 8.1 Helm

**Version**: Helm 3.8+ (Helm 3.12+ recommended)

```bash
# Install Helm 3
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify
helm version
# Should show: version.BuildInfo{Version:"v3.12.x", ...}

# Add required Helm repositories
helm repo add stable https://charts.helm.sh/stable
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

### 8.2 kubectl

**Version**: Should match Kubernetes version (±1 minor version)

```bash
# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Verify
kubectl version --client
```

### 8.3 Git

```bash
# Install Git
sudo apt install -y git

# Verify
git --version
# Should show: git version 2.x.x

# Clone SMO installation repository
git clone https://gerrit.o-ran-sc.org/r/it/dep
cd dep/smo-install
```

### 8.4 Make

```bash
# Install Make (for building charts)
sudo apt install -y make

# Verify
make --version
```

### 8.5 jq (JSON processor)

```bash
# Install jq
sudo apt install -y jq

# Verify
jq --version
```

---

## 9. Pre-Installation Validation

### 9.1 System Validation Script

```bash
#!/bin/bash
# pre-install-validation.sh

set -e

echo "=========================================="
echo "O-RAN SMO Pre-Installation Validation"
echo "=========================================="
echo ""

# Color codes
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

PASS=0
FAIL=0

check() {
    if [ $? -eq 0 ]; then
        echo -e "${GREEN}✓ PASS${NC}: $1"
        ((PASS++))
    else
        echo -e "${RED}✗ FAIL${NC}: $1"
        ((FAIL++))
    fi
}

warn() {
    echo -e "${YELLOW}⚠ WARN${NC}: $1"
}

# 1. Check OS
echo "1. Checking Operating System..."
if [ -f /etc/os-release ]; then
    . /etc/os-release
    echo "   OS: $NAME $VERSION"
    check "OS detected"
else
    check "OS detection failed"
fi
echo ""

# 2. Check CPU cores
echo "2. Checking CPU..."
CPU_CORES=$(nproc)
echo "   CPU Cores: $CPU_CORES"
if [ $CPU_CORES -ge 8 ]; then
    check "CPU cores sufficient (minimum 8)"
else
    check "CPU cores insufficient (found: $CPU_CORES, need: 8)"
fi
echo ""

# 3. Check RAM
echo "3. Checking Memory..."
TOTAL_RAM_GB=$(free -g | awk '/^Mem:/{print $2}')
echo "   Total RAM: ${TOTAL_RAM_GB} GB"
if [ $TOTAL_RAM_GB -ge 30 ]; then
    check "RAM sufficient (minimum 32 GB)"
elif [ $TOTAL_RAM_GB -ge 25 ]; then
    warn "RAM marginal (found: ${TOTAL_RAM_GB} GB, recommended: 32 GB)"
    ((PASS++))
else
    check "RAM insufficient (found: ${TOTAL_RAM_GB} GB, need: 32 GB)"
fi
echo ""

# 4. Check Disk Space
echo "4. Checking Disk Space..."
ROOT_AVAIL=$(df -BG / | awk 'NR==2 {print $4}' | sed 's/G//')
echo "   Available on /: ${ROOT_AVAIL} GB"
if [ $ROOT_AVAIL -ge 150 ]; then
    check "Disk space sufficient (minimum 200 GB)"
elif [ $ROOT_AVAIL -ge 100 ]; then
    warn "Disk space marginal (found: ${ROOT_AVAIL} GB, recommended: 200 GB)"
    ((PASS++))
else
    check "Disk space insufficient (found: ${ROOT_AVAIL} GB, need: 200 GB)"
fi
echo ""

# 5. Check IP Forwarding
echo "5. Checking IP Forwarding..."
IPV4_FORWARD=$(sysctl net.ipv4.ip_forward | awk '{print $3}')
if [ "$IPV4_FORWARD" = "1" ]; then
    check "IPv4 forwarding enabled"
else
    check "IPv4 forwarding disabled"
fi
echo ""

# 6. Check Swap
echo "6. Checking Swap..."
SWAP_TOTAL=$(free -m | awk '/^Swap:/{print $2}')
if [ $SWAP_TOTAL -eq 0 ]; then
    check "Swap disabled (required for Kubernetes)"
else
    check "Swap enabled (found: ${SWAP_TOTAL} MB, must be 0)"
fi
echo ""

# 7. Check br_netfilter
echo "7. Checking br_netfilter module..."
if lsmod | grep -q br_netfilter; then
    check "br_netfilter module loaded"
else
    check "br_netfilter module not loaded"
fi
echo ""

# 8. Check Firewall
echo "8. Checking Firewall..."
if command -v ufw &> /dev/null; then
    UFW_STATUS=$(sudo ufw status | head -1 | awk '{print $2}')
    if [ "$UFW_STATUS" = "inactive" ]; then
        check "UFW firewall disabled (OK for testing)"
    else
        warn "UFW firewall active (ensure required ports are open)"
        ((PASS++))
    fi
elif command -v firewall-cmd &> /dev/null; then
    if sudo systemctl is-active --quiet firewalld; then
        warn "firewalld active (ensure required ports are open)"
        ((PASS++))
    else
        check "firewalld disabled (OK for testing)"
    fi
else
    check "No firewall detected"
fi
echo ""

# 9. Check Kubernetes
echo "9. Checking Kubernetes..."
if command -v kubectl &> /dev/null; then
    kubectl version --client &> /dev/null
    check "kubectl installed"
    
    if kubectl cluster-info &> /dev/null; then
        check "Kubernetes cluster accessible"
        
        # Check nodes
        READY_NODES=$(kubectl get nodes --no-headers 2>/dev/null | grep -c " Ready")
        echo "   Ready Nodes: $READY_NODES"
        if [ $READY_NODES -ge 1 ]; then
            check "Kubernetes nodes ready"
        else
            check "No Kubernetes nodes ready"
        fi
    else
        check "Kubernetes cluster not accessible"
    fi
else
    check "kubectl not installed"
fi
echo ""

# 10. Check Helm
echo "10. Checking Helm..."
if command -v helm &> /dev/null; then
    HELM_VERSION=$(helm version --short 2>/dev/null | cut -d':' -f2 | cut -d'+' -f1 | tr -d ' v')
    echo "   Helm Version: $HELM_VERSION"
    check "Helm installed"
else
    check "Helm not installed"
fi
echo ""

# 11. Check Container Runtime
echo "11. Checking Container Runtime..."
if command -v crictl &> /dev/null; then
    RUNTIME=$(sudo crictl version 2>/dev/null | grep RuntimeName | awk '{print $2}')
    echo "   Runtime: $RUNTIME"
    check "Container runtime detected ($RUNTIME)"
elif command -v ctr &> /dev/null; then
    echo "   Runtime: containerd"
    check "Container runtime detected (containerd)"
else
    check "No container runtime detected"
fi
echo ""

# 12. Check DNS
echo "12. Checking DNS Resolution..."
if nslookup google.com &> /dev/null; then
    check "External DNS resolution working"
else
    check "External DNS resolution failed"
fi
echo ""

# 13. Check Internet Connectivity
echo "13. Checking Internet Connectivity..."
if curl -s -m 5 https://github.com &> /dev/null; then
    check "Internet connectivity (GitHub)"
else
    check "Internet connectivity failed (GitHub)"
fi

if curl -s -m 5 https://nexus3.onap.org &> /dev/null; then
    check "ONAP Nexus reachable"
else
    check "ONAP Nexus unreachable"
fi
echo ""

# 14. Check Time Sync
echo "14. Checking Time Synchronization..."
if command -v timedatectl &> /dev/null; then
    if timedatectl status | grep -q "synchronized: yes"; then
        check "Time synchronized"
    else
        check "Time not synchronized"
    fi
else
    warn "timedatectl not available (cannot verify time sync)"
    ((PASS++))
fi
echo ""

# Summary
echo "=========================================="
echo "Validation Summary"
echo "=========================================="
echo -e "Passed: ${GREEN}$PASS${NC}"
echo -e "Failed: ${RED}$FAIL${NC}"
echo ""

if [ $FAIL -eq 0 ]; then
    echo -e "${GREEN}✓ System is ready for O-RAN SMO installation${NC}"
    exit 0
else
    echo -e "${RED}✗ System is NOT ready. Please fix the failures above.${NC}"
    exit 1
fi
```

**Save and run**:
```bash
chmod +x pre-install-validation.sh
./pre-install-validation.sh
```

---

### 9.2 Kubernetes Cluster Validation

```bash
# Check cluster components
kubectl get componentstatuses

# Check nodes
kubectl get nodes -o wide

# Check system pods
kubectl get pods -n kube-system

# Check storage classes
kubectl get sc

# Check CNI
kubectl get pods -n kube-system | grep -E "calico|flannel|weave|cilium"

# Test pod creation
kubectl run test-pod --image=busybox --restart=Never --rm -it -- echo "SUCCESS"
# Should print: SUCCESS

# Test DNS
kubectl run -it --rm debug --image=busybox --restart=Never -- nslookup kubernetes.default
# Should resolve successfully

# Check available resources
kubectl top nodes
kubectl describe nodes | grep -A 5 "Allocated resources:"
```

---

## 10. Quick Start Checklist

**Before running `preconfigure-smo.sh`**:

```
□ Hardware: 8+ cores, 32+ GB RAM, 200+ GB disk
□ OS: Ubuntu 22.04 LTS or equivalent
□ System updated: apt update && apt upgrade
□ IP forwarding: enabled (net.ipv4.ip_forward=1)
□ Swap: disabled (swapoff -a)
□ br_netfilter: loaded (modprobe br_netfilter)
□ Firewall: disabled or configured with required ports
□ SELinux: permissive/disabled (RHEL/CentOS only)
□ Time sync: enabled and synchronized
□ DNS: resolving external domains
□ Kubernetes: installed and nodes Ready
□ CNI: installed (Calico/Flannel/etc.)
□ Container runtime: containerd or CRI-O running
□ kubectl: installed and configured
□ Helm 3: installed (3.8+)
□ Git: installed
□ Internet access: GitHub, ONAP Nexus, Docker Hub
□ Disk space: 150+ GB available for PVs
□ iSCSI initiator: installed for OpenEBS (optional)
□ Pre-validation script: passed
```

---

## 11. Common Pre-Installation Issues

### Issue 1: Swap Not Disabled
```bash
# Symptom: kubelet fails to start
# Solution:
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

### Issue 2: IP Forwarding Not Enabled
```bash
# Symptom: Pods can't communicate across nodes
# Solution:
sudo sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.conf
```

### Issue 3: Insufficient Disk Space
```bash
# Symptom: PVCs stuck in Pending
# Solution: Add more disk or clean up
sudo apt clean
sudo journalctl --vacuum-time=3d
docker system prune -a
```

### Issue 4: Firewall Blocking Ports
```bash
# Symptom: Services can't communicate
# Solution: Open required ports or disable firewall
sudo ufw disable
```

### Issue 5: DNS Not Working
```bash
# Symptom: Can't pull images or resolve domains
# Solution: Configure DNS
echo "nameserver 8.8.8.8" | sudo tee -a /etc/resolv.conf
```

---

## 12. Recommended Pre-Installation Setup

```bash
#!/bin/bash
# setup-system-for-smo.sh
# Comprehensive system preparation script

set -e

echo "Preparing system for O-RAN SMO installation..."

# 1. Update system
echo "1. Updating system packages..."
sudo apt update
sudo apt upgrade -y

# 2. Install essential packages
echo "2. Installing essential packages..."
sudo apt install -y \
    curl wget git vim net-tools iputils-ping dnsutils \
    software-properties-common apt-transport-https ca-certificates \
    gnupg lsb-release jq make open-iscsi

# 3. Configure kernel parameters
echo "3. Configuring kernel parameters..."
cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes.conf
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF
sudo sysctl --system

# 4. Load kernel modules
echo "4. Loading kernel modules..."
sudo modprobe br_netfilter
sudo modprobe overlay
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
br_netfilter
overlay
EOF

# 5. Disable swap
echo "5. Disabling swap..."
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# 6. Increase file limits
echo "6. Increasing file descriptor limits..."
cat <<EOF | sudo tee /etc/security/limits.d/99-kubernetes.conf
* soft nofile 65536
* hard nofile 65536
* soft nproc 32768
* hard nproc 32768
EOF

# 7. Configure time sync
echo "7. Configuring time synchronization..."
sudo apt install -y chrony
sudo systemctl enable chronyd
sudo systemctl start chronyd

# 8. Disable firewall (or configure it)
echo "8. Disabling firewall..."
sudo ufw disable || true

# 9. Create PV directory
echo "9. Creating persistent volume directory..."
sudo mkdir -p /mnt/data/smo-storage
sudo chmod 755 /mnt/data/smo-storage

echo ""
echo "System preparation complete!"
echo "Please reboot the system, then proceed with Kubernetes installation."
```

---

**END OF DOCUMENT**
