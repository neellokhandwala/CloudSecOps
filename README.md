# Cloud Native Security Inspector

Cloud Native Security Inspector (CNSI) is a cloud-native security tool that helps assess the security posture of Kubernetes clusters at runtime.  
This project provides automated vulnerability scanning, configuration checks, and policy-based enforcement to help identify and mitigate risks in containerized environments.

---

## Features
- View overall security posture of Kubernetes workloads
- Scan container images for vulnerabilities (Trivy)
- Check cluster configuration against CIS Kubernetes Benchmarks (kube-bench)
- Apply and manage security inspection policies
- Quarantine or block risky workloads
- Review and filter vulnerability reports
- Monitor security-related Kubernetes events in real time
- Extensible framework for adding custom scanners and report exporters

---

## Architecture Overview
<img src="./docs/pictures/architecture.png" width="650">

CNSI consists of several key components:

### **Controller Manager**
- Manages CRDs such as `Setting` and `InspectionPolicy`
- Deploys scanners based on user-defined security policies

### **Portal (Web UI)**
- Central dashboard to manage settings, policies, and reports
- View real-time cluster posture and vulnerability summaries

### **Exporter**
- Receives scan reports from scanners
- Sends reports to supported backends (OpenSearch, Elasticsearch)

### **Scanners**
CNSI currently supports three scanner types:

1. **Image Vulnerability Scanner (Trivy)**  
   Scans images for CVEs and performs dynamic security testing.

2. **Kube-bench Scanner**  
   Runs the CIS Kubernetes security benchmark checks.

3. **Risk Scanner**  
   Analyzes CVSS vectors from vulnerability reports and generates risk scores.

---

## Demo
**Video:** https://youtu.be/IMxU0UWo-DU

---

## Prerequisites
Before installing CNSI, ensure the following are available:

- Ubuntu Linux machine  
- Kubernetes cluster (v1.24 recommended)  
- Harbor registry with vulnerability scanning enabled  
- `kubectl` and Docker installed and configured

---

## Deployment and Usage

There are two ways to deploy CNSI using pre-built images from `projects.registry.vmware.com`.

### **Option 1: Deploy via Helm**
Refer to the Helm documentation here:  
`deployments/charts/cnsi/README.md`

---

### **Option 2: Deploy using deploy.sh**

Clone the repository and run the script:

```bash
git clone https://github.com/vmware-tanzu/cloud-native-security-inspector.git
cd cloud-native-security-inspector
./deploy.sh install
```

If you want to build images from source:

```bash
git clone https://github.com/vmware/cloud-native-security-inspector.git
cd cloud-native-security-inspector
./deploy.sh install --build-source
```

Before building, install and configure **Golang**:  
https://go.dev/doc/install

---

## Verifying Deployment

Use the following command to check if the system deployed successfully:

```bash
kubectl get all -n cnsi-system
```

Expected output includes pods, services, deployments, and replicasets for:

- `cloud-native-security-inspector-portal`
- `cnsi-controller-manager`
- `cnsi-exporter`

---

## Running CNSI
- Quick Tutorial: `docs/TUTORIAL.md`
- Full User Guide: `docs/USER-GUIDE.md`

---

## Uninstalling

To remove CNSI from your cluster:

```bash
./deploy.sh uninstall
```

More details available in `docs/USER-GUIDE.md`.

---

## 📬 Contact
Email: **nvlokhand@gmail.com**

---

## 📄 License
This project is available under the **Apache 2.0 License**.  
See the `LICENSE` file for details.
