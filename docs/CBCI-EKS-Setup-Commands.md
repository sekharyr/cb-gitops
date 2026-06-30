# CloudBees CI on EKS — Setup Steps & Commands

**Cluster:** cbci-demo | **Region:** us-east-1 | **Account:** 619071313382  
**K8s Version:** 1.32 | **CBCI Version:** 2.555.2.36756  
**Domain:** cbci-terralogic.click

---

## Phase 1 — EKS Cluster Creation

### 1.1 Create the cluster

```bash
eksctl create cluster -f ~/Downloads/CloudBees_KT/cbci-cluster.yaml
```

**What this does:**
- Creates a VPC with public/private subnets across `us-east-1a` and `us-east-1b`
- Creates a NAT gateway so private nodes can reach the internet
- Provisions the EKS control plane (K8s 1.32)
- Creates two managed node groups:
  - `application` — 3× m5.xlarge ON_DEMAND, `role=application` label, no taint
  - `agents` — 0–10× m5.xlarge SPOT, `role=agent` label, `role=agent:NoSchedule` taint
- Automatically associates an OIDC provider (needed for IRSA)
- Installs addons: vpc-cni, coredns, kube-proxy, metrics-server

Takes ~15–20 minutes.

### 1.2 Connect kubectl to the cluster

```bash
aws eks update-kubeconfig --name cbci-demo --region us-east-1
```

**What this does:** Writes the cluster endpoint and credentials into `~/.kube/config` so `kubectl` commands work against this cluster.

### 1.3 Verify nodes

```bash
kubectl get nodes -L role,eks.amazonaws.com/nodegroup,eks.amazonaws.com/capacityType
```

Expected: 3 application nodes in `Ready` state.

---

## Phase 2 — EBS CSI Driver (Block Storage for OC & Controllers)

EBS provides block storage (like a hard disk). Used for OC and standard controller PVCs (RWO — one pod at a time).

### 2.1 Create IAM role for EBS CSI driver

The EBS CSI controller pod needs AWS permissions to create/attach/detach EBS volumes. IRSA grants these permissions via an IAM role tied to the pod's Kubernetes service account.

```bash
cat > /tmp/ebs-trust-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::619071313382:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/B17DA7A156550F2D0F715F519E7597DC"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "oidc.eks.us-east-1.amazonaws.com/id/B17DA7A156550F2D0F715F519E7597DC:aud": "sts.amazonaws.com",
        "oidc.eks.us-east-1.amazonaws.com/id/B17DA7A156550F2D0F715F519E7597DC:sub": "system:serviceaccount:kube-system:ebs-csi-controller-sa"
      }
    }
  }]
}
EOF

aws iam create-role \
  --role-name AmazonEKS_EBS_CSI_DriverRole \
  --assume-role-policy-document file:///tmp/ebs-trust-policy.json

aws iam attach-role-policy \
  --role-name AmazonEKS_EBS_CSI_DriverRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy
```

### 2.2 Install EBS CSI driver as EKS addon

```bash
eksctl create addon \
  --name aws-ebs-csi-driver \
  --cluster cbci-demo \
  --region us-east-1 \
  --service-account-role-arn arn:aws:iam::619071313382:role/AmazonEKS_EBS_CSI_DriverRole \
  --force
```

---

## Phase 3 — EFS CSI Driver (Shared Storage for HA Controllers)

EFS provides network file storage. Used for HA controller PVCs (RWX — multiple pods across AZs can mount simultaneously).

### 3.1 Create IAM role for EFS CSI driver

```bash
cat > /tmp/efs-trust-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::619071313382:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/B17DA7A156550F2D0F715F519E7597DC"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "oidc.eks.us-east-1.amazonaws.com/id/B17DA7A156550F2D0F715F519E7597DC:aud": "sts.amazonaws.com",
        "oidc.eks.us-east-1.amazonaws.com/id/B17DA7A156550F2D0F715F519E7597DC:sub": "system:serviceaccount:kube-system:efs-csi-controller-sa"
      }
    }
  }]
}
EOF

aws iam create-role \
  --role-name AmazonEKS_EFS_CSI_DriverRole \
  --assume-role-policy-document file:///tmp/efs-trust-policy.json

aws iam attach-role-policy \
  --role-name AmazonEKS_EFS_CSI_DriverRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonEFSCSIDriverPolicy
```

### 3.2 Install EFS CSI driver as EKS addon

```bash
eksctl create addon \
  --name aws-efs-csi-driver \
  --cluster cbci-demo \
  --region us-east-1 \
  --service-account-role-arn arn:aws:iam::619071313382:role/AmazonEKS_EFS_CSI_DriverRole \
  --force
```

### 3.3 Verify both CSI addons are ACTIVE

```bash
aws eks describe-addon --cluster-name cbci-demo --addon-name aws-ebs-csi-driver --region us-east-1 --query 'addon.status' --output text
aws eks describe-addon --cluster-name cbci-demo --addon-name aws-efs-csi-driver --region us-east-1 --query 'addon.status' --output text
```

Expected: `ACTIVE` for both.

---

## Phase 4 — Storage Classes

StorageClasses tell Kubernetes which CSI driver to use and how to provision volumes when a PVC is created.

### 4.1 Apply gp3 StorageClass (EBS — default)

```bash
kubectl apply -f ~/Downloads/CloudBees_KT/storageclass-gp3.yaml
```

- Provisioner: `ebs.csi.aws.com`
- Default class for the cluster
- `WaitForFirstConsumer` — creates volume in same AZ as pod
- `Retain` — keeps data when PVC is deleted
- Encrypted at rest

### 4.2 Create EFS filesystem

```bash
aws efs create-file-system \
  --region us-east-1 \
  --performance-mode generalPurpose \
  --throughput-mode bursting \
  --encrypted \
  --tags Key=Name,Value=cbci-demo-efs
```

**EFS Filesystem ID:** `fs-04a24b9439c63781d`

### 4.3 Create EFS mount targets in both AZs

Mount targets are network interfaces inside each private subnet that give nodes a local IP to connect to EFS. One per AZ is required — without them, nodes cannot reach EFS.

```bash
# us-east-1a private subnet
aws efs create-mount-target \
  --file-system-id fs-04a24b9439c63781d \
  --subnet-id subnet-02907dc5a18348caf \
  --security-groups sg-077a700917ad444d6 \
  --region us-east-1

# us-east-1b private subnet
aws efs create-mount-target \
  --file-system-id fs-04a24b9439c63781d \
  --subnet-id subnet-0d6928d628c93d0e6 \
  --security-groups sg-077a700917ad444d6 \
  --region us-east-1
```

The cluster security group (`sg-077a700917ad444d6`) is used so all EKS nodes can connect to EFS without additional firewall rules.

### 4.4 Apply EFS StorageClass

```bash
kubectl apply -f ~/Downloads/CloudBees_KT/storageclass-efs.yaml
```

- Provisioner: `efs.csi.aws.com`
- Mode: `efs-ap` (Access Points — one isolated directory per PVC)
- `Immediate` — EFS is regional, no need to wait for pod scheduling
- `Retain` — keeps data when PVC is deleted

### 4.5 Verify StorageClasses

```bash
kubectl get storageclass
```

Expected:
```
gp3-cloudbees (default)   ebs.csi.aws.com   Retain   WaitForFirstConsumer
efs-cloudbees             efs.csi.aws.com   Retain   Immediate
```

---

## Phase 5 — Namespaces

```bash
kubectl create namespace cloudbees-core    # OC and controllers run here
kubectl create namespace cloudbees-agents  # Build agent pods run here (security isolation)
```

Agent pods run in a separate namespace so they are isolated from the CloudBees core components. Required in CBCI 2.555.x — install fails without `Agents.SeparateNamespace.Enabled: true`.

---

## Phase 6 — Domain Registration (Route 53)

**Domain:** `cbci-terralogic.click` — $3/year, auto-renew OFF

```bash
aws route53domains register-domain \
  --region us-east-1 \
  --domain-name cbci-terralogic.click \
  --duration-in-years 1 \
  --no-auto-renew \
  --admin-contact "FirstName=Sekhar,LastName=Yadavali,ContactType=PERSON,OrganizationName=Terralogic,AddressLine1=300 Legacy Dr,City=Plano,State=TX,CountryCode=US,ZipCode=75023,PhoneNumber=+1.4699107321,Email=sekhar.yadavali@terralogic.com" \
  --registrant-contact "FirstName=Sekhar,LastName=Yadavali,ContactType=PERSON,OrganizationName=Terralogic,AddressLine1=300 Legacy Dr,City=Plano,State=TX,CountryCode=US,ZipCode=75023,PhoneNumber=+1.4699107321,Email=sekhar.yadavali@terralogic.com" \
  --tech-contact "FirstName=Sekhar,LastName=Yadavali,ContactType=PERSON,OrganizationName=Terralogic,AddressLine1=300 Legacy Dr,City=Plano,State=TX,CountryCode=US,ZipCode=75023,PhoneNumber=+1.4699107321,Email=sekhar.yadavali@terralogic.com" \
  --privacy-protect-admin-contact \
  --privacy-protect-registrant-contact \
  --privacy-protect-tech-contact
```

Check registration status:
```bash
aws route53domains get-operation-detail \
  --operation-id a1153974-f923-4c95-96bb-2f57d53c3db4 \
  --region us-east-1
```

**Important:** After submitting, AWS sends a verification email to `sekhar.yadavali@terralogic.com`. Click the link — domain won't activate without it.

Route 53 automatically creates a hosted zone for the domain. The hosted zone ID is `Z037909729OVYQ4AOC29X`.

---

## Phase 7 — Kubernetes Gateway API + Envoy Gateway

### Concept: Old Way vs New Way

**Old Way — Ingress (deprecated in CBCI 2.555.x)**

Everything in one YAML. One object controls who listens, on what host, and what routes where. Simple but rigid — the app team and infra team both edit the same file. Adding a new controller means manually editing the Ingress.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: cbci-ingress
spec:
  rules:
    - host: cbci.example.com
      http:
        paths:
          - path: /cjoc
            backend:
              service: { name: cjoc, port: { number: 80 } }
          - path: /controller-a
            backend:
              service: { name: controller-a, port: { number: 80 } }
```

**New Way — Gateway API (3 separate objects, 3 separate owners)**

| Object | Owner | Purpose |
|---|---|---|
| GatewayClass | Platform team (created manually, step 7.3) | Registers envoy-gateway as the implementation |
| Gateway | Platform team (applied manually, step 7.4) | Defines the load balancer — ports, TLS cert |
| HTTPRoute | CBCI Helm (auto-created per controller) | URL routing rules — which hostname goes to which service |

**GatewayClass** — must be created manually after installing Envoy Gateway. It registers `gateway.envoyproxy.io/gatewayclass-controller` as the implementation. The Helm chart does NOT create this automatically.

**Gateway** — created manually (step 7.4). Triggers AWS to create an NLB.
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: cbci-gateway
  namespace: envoy-gateway-system
spec:
  gatewayClassName: envoy-gateway
  listeners:
  - name: https
    protocol: HTTPS
    port: 443
    hostname: "*.cbci-terralogic.click"
    tls:
      mode: Terminate
      certificateRefs:
      - name: cloudbees-tls-cert   # our cert-manager secret
```

**HTTPRoute** — CBCI creates one automatically for OC and one per controller when provisioned:
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: cjoc-route
spec:
  parentRefs:
  - name: cbci-gateway
    namespace: envoy-gateway-system
  hostnames:
  - cjoc.cbci-terralogic.click
  rules:
  - backendRefs:
    - name: cjoc
      port: 80
```

When you provision Controller A in OC, CBCI automatically creates an HTTPRoute for `controller-a.cbci-terralogic.click` — you never configure routing manually.

---

### Concept: How the NLB Gets Created

The pod doesn't call AWS directly. There is a chain:

```
Envoy Gateway sees Gateway resource
    ↓
Creates a Kubernetes Service of type: LoadBalancer
    ↓
Cloud Controller Manager (runs in EKS control plane) sees the Service
    ↓
Calls AWS API → creates NLB
    ↓
NLB gets DNS hostname: abc123.elb.us-east-1.amazonaws.com
    ↓
CCM writes hostname back to Service.status.loadBalancer.ingress
```

**NLB is Layer 4 (TCP)** — it forwards raw TCP bytes to a node. It does not understand HTTP URLs or paths. It just picks a healthy node and forwards the connection.

**Envoy pod is Layer 7 (HTTP)** — it receives the TCP connection, decrypts TLS, reads the HTTP Host header, matches it against HTTPRoutes, and forwards to the correct pod.

```
Browser → TCP:443 → NLB → Node (any) → kube-proxy → Envoy pod
                                                         ↓
                                           reads: Host: cjoc.cbci-terralogic.click
                                           matches: HTTPRoute for cjoc
                                                         ↓
                                                      OC pod
```

---

### Concept: Why Envoy Gateway over Istio or nginx Gateway Fabric

CloudBees CI officially tests two Gateway implementations:

| | Envoy Gateway | Istio | nginx Gateway Fabric |
|---|---|---|---|
| CloudBees tested | Yes ✓ | Yes ✓ | No — conformant but untested |
| HA session persistence | **Supported** | Not natively (workaround needed) | Supported (v2.4.0+) |
| Complexity | Low — Gateway only | Very high — full service mesh | Low |
| Session persistence requires | Experimental CRDs + v1.2.0+ | DestinationRule workaround | Experimental CRDs + v2.4.0+ |

**Envoy Gateway is the correct choice**: fully tested, no limitations, simple to operate.

**Why not Istio**: Istio is a full service mesh that injects Envoy sidecars into every pod cluster-wide. For just a Gateway, it is massive overkill and its HA session persistence workaround adds operational complexity.

---

### Gateway API CRD Channels

Gateway API has two release channels:
- **Standard** — stable features: `Gateway`, `HTTPRoute`, `GatewayClass`
- **Experimental** — standard + features under development: `sessionPersistence` (sticky sessions for HA controllers), `BackendLBPolicy`

We install experimental channel because HA controllers require session persistence (sticky sessions) — without it, browser sessions break when load is distributed across active/standby pods.

**Envoy Gateway v1.8.0 requires Gateway API v1.5.1** (verified via `go.mod`). Use the matching version — mismatches cause compatibility errors.

### 7.1 Install Gateway API experimental channel CRDs (v1.5.1)

Experimental channel adds session persistence support required for HA controllers — not available in standard channel.

Envoy Gateway v1.8.0 is built against Gateway API v1.5.1 (verified via go.mod).

```bash
# Apply most CRDs
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.5.1/experimental-install.yaml

# httproutes CRD is too large for client-side apply — use server-side apply
curl -sL https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.5.1/experimental-install.yaml | \
  kubectl apply --server-side --force-conflicts -f -
```

Verify 12 CRDs installed:
```bash
kubectl get crd | grep "gateway.networking" | wc -l
```

### 7.2 Install Envoy Gateway (v1.8.0 — latest stable)

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --version v1.8.0 \
  -n envoy-gateway-system \
  --create-namespace
```

### 7.3 Create the GatewayClass

> **Important:** The Envoy Gateway Helm chart does NOT create the GatewayClass automatically. This step is required — without it, any Gateway resource will remain stuck in `Unknown/Pending` state and the NLB will never be created.

```bash
kubectl apply -f - <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: envoy-gateway
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
EOF
```

The `controllerName` must match exactly what Envoy Gateway expects (configured in its ConfigMap as `gateway.envoyproxy.io/gatewayclass-controller`).

Verify it is accepted:
```bash
kubectl get gatewayclass
```
Expected: `envoy-gateway   gateway.envoyproxy.io/gatewayclass-controller   True`

### 7.4 Apply the Gateway resource

> **Note:** The Gateway references the TLS secret `cloudbees-tls-cert` which is created in Phase 8 (cert-manager). Apply the Gateway after Phase 8 is complete, or the HTTPS listener will report `ResolvedRefs: False`.

```bash
kubectl apply -f ~/Downloads/CloudBees_KT/cbci-gateway.yaml
```

This creates:
- An AWS NLB on ports 443 (HTTPS) and 80 (HTTP)
- Wildcard hostname `*.cbci-terralogic.click`
- TLS terminated using secret `cloudbees-tls-cert` (created by cert-manager in Phase 8)
- Routes only allowed from namespaces with label `cloudbees.com/gateway-routes=enabled`

Wait for the Gateway to become programmed and get an NLB address (takes ~60 seconds):
```bash
kubectl get gateway cbci-gateway -n envoy-gateway-system -w
```
Expected: `cbci-gateway   envoy-gateway   <nlb-hostname>.elb.amazonaws.com   True`

### 7.5 Verify Envoy pods

```bash
kubectl get pods -n envoy-gateway-system
```

Expected:
```
envoy-envoy-gateway-system-cbci-gateway-xxxxx   1/1   Running   # Envoy data plane
envoy-gateway-xxxx                              1/1   Running   # Envoy Gateway controller
```

---

## Phase 8 — TLS with cert-manager + Let's Encrypt

CloudBees CI prescribes Gateway-level TLS termination — the certificate is stored as a Kubernetes secret and the Gateway decrypts HTTPS traffic. cert-manager automates certificate issuance and renewal via Let's Encrypt using Route 53 DNS-01 validation.

### 8.1 Install cert-manager (v1.20.2)

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --version v1.20.2 \
  --set crds.enabled=true
```

Verify 3 pods running:
```bash
kubectl get pods -n cert-manager
```

### 8.2 Create IAM policy for Route 53 DNS-01 validation

**What is an IAM Policy?**
A policy is a JSON document that defines *what AWS actions are allowed*. By itself it does nothing — it must be attached to a role or user to take effect. Think of it as a permission list.

Let's Encrypt validates domain ownership using **DNS-01 challenge** — it asks you to create a specific TXT record in Route 53. cert-manager does this automatically, but it needs AWS permissions to do so. The policy grants exactly the minimum needed:

```bash
cat > /tmp/cert-manager-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "route53:GetChange",           
      "Resource": "arn:aws:route53:::change/*"  
    },
    {
      "Effect": "Allow",
      "Action": [
        "route53:ChangeResourceRecordSets",     
        "route53:ListResourceRecordSets"        
      ],
      "Resource": "arn:aws:route53:::hostedzone/*"
    },
    {
      "Effect": "Allow",
      "Action": "route53:ListHostedZonesByName", 
      "Resource": "*"
    }
  ]
}
EOF

aws iam create-policy \
  --policy-name CertManagerRoute53Policy \
  --policy-document file:///tmp/cert-manager-policy.json
```

What each permission does:
- `route53:ChangeResourceRecordSets` — create the TXT record Let's Encrypt needs
- `route53:ListResourceRecordSets` — read existing records before modifying
- `route53:GetChange` — poll until the TXT record propagates across DNS
- `route53:ListHostedZonesByName` — look up the hosted zone ID for `cbci-terralogic.click`

### 8.3 Create IAM role for cert-manager (IRSA)

**What is an IAM Role?**
A role is an AWS identity that can be *assumed* by something — a pod, EC2 instance, or Lambda. Unlike a user, it has no permanent credentials. It issues short-lived temporary credentials when assumed.

A role has two separate policies:
- **Trust policy** (who can assume this role) — set at role creation time
- **Permissions policy** (what the role can do) — attached separately

**Trust policy** — locks the role so only the cert-manager pod can assume it:

```bash
cat > /tmp/cert-manager-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::619071313382:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/B17DA7A156550F2D0F715F519E7597DC"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "oidc.eks.us-east-1.amazonaws.com/id/B17DA7A156550F2D0F715F519E7597DC:aud": "sts.amazonaws.com",
        "oidc.eks.us-east-1.amazonaws.com/id/B17DA7A156550F2D0F715F519E7597DC:sub": "system:serviceaccount:cert-manager:cert-manager"
      }
    }
  }]
}
EOF
```

The `sub` condition `system:serviceaccount:cert-manager:cert-manager` means: *namespace=cert-manager, serviceaccount=cert-manager*. No other pod in the cluster can assume this role.

**Create the role and attach the permissions policy:**

```bash
aws iam create-role \
  --role-name CertManagerRole \
  --assume-role-policy-document file:///tmp/cert-manager-trust.json

aws iam attach-role-policy \
  --role-name CertManagerRole \
  --policy-arn arn:aws:iam::619071313382:policy/CertManagerRoute53Policy
```

Now the role exists and has Route 53 permissions. But the cert-manager pod doesn't know about it yet.

**Wire the role to the pod via IRSA:**

The cert-manager ServiceAccount was created automatically by the Helm chart during installation. We just need to annotate it:

```bash
kubectl annotate serviceaccount cert-manager \
  -n cert-manager \
  eks.amazonaws.com/role-arn=arn:aws:iam::619071313382:role/CertManagerRole

# Restart so the pod picks up the new annotation
kubectl rollout restart deployment cert-manager -n cert-manager
```

**How IRSA works — the full flow:**

```
cert-manager pod starts
    ↓
Uses Kubernetes service account "cert-manager"
    ↓
Service account has annotation: eks.amazonaws.com/role-arn=arn:...:role/CertManagerRole
    ↓
EKS injects a projected OIDC token (JWT) into the pod automatically
    ↓
cert-manager calls AWS STS: "I have this OIDC token, give me credentials for CertManagerRole"
    ↓
STS checks trust policy: does system:serviceaccount:cert-manager:cert-manager match? YES
    ↓
STS returns temporary credentials (valid 1 hour, auto-refreshed)
    ↓
cert-manager uses credentials to call Route 53 API
```

No hardcoded access keys. No secrets in the pod. The same IRSA pattern is used for EBS CSI driver, EFS CSI driver, and cert-manager — only the permissions policy and service account name differ each time.

### 8.4 Create ClusterIssuer (Let's Encrypt production)

```bash
kubectl apply -f ~/Downloads/CloudBees_KT/cluster-issuer.yaml
```

The ClusterIssuer configures cert-manager to request certificates from Let's Encrypt using Route 53 DNS-01 challenge with hosted zone `Z037909729OVYQ4AOC29X`.

### 8.5 Request the TLS certificate

```bash
kubectl apply -f ~/Downloads/CloudBees_KT/cbci-certificate.yaml
```

This requests a wildcard certificate covering:
- `cbci-terralogic.click` — base domain (OC)
- `*.cbci-terralogic.click` — all subdomains (controllers)

The certificate is stored as secret `cloudbees-tls-cert` in the `envoy-gateway-system` namespace — where the Gateway resource will reference it.

Monitor until `READY: True` (takes 2–5 minutes):
```bash
kubectl get certificate -n envoy-gateway-system -w
```

---

## Phase 9 — CloudBees CI Helm Install

### 9.1 Add Helm repo

```bash
helm repo add cloudbees https://public-charts.artifacts.cloudbees.com/repository/public/
helm repo update
```

### 9.2 Label namespaces for Gateway routing

CloudBees CI uses this label to create HTTPRoute objects that are allowed through the Gateway:

```bash
kubectl label namespace cloudbees-core cloudbees.com/gateway-routes=enabled
kubectl label namespace cloudbees-agents cloudbees.com/gateway-routes=enabled
```

### 9.3 Install CloudBees CI

> **CPU limit gotcha:** The chart has a default `Limits.Cpu: "1"`. If your `Requests.Cpu` exceeds this (e.g. `"2"`), Kubernetes will reject the pod with: `cpu request "2" must be ≤ cpu limit "1"`. Always set `Limits.Cpu` explicitly to match `Requests.Cpu` in `cbci-values.yaml`.

```bash
helm install cloudbees-ci cloudbees/cloudbees-core \
  --namespace cloudbees-core \
  -f ~/Downloads/CloudBees_KT/cbci-values.yaml
```

Monitor rollout (OC is a StatefulSet, not a Deployment):
```bash
kubectl rollout status sts/cjoc -n cloudbees-core
kubectl get pods -n cloudbees-core
```

Verify CBCI auto-created the HTTPRoute for OC:
```bash
kubectl get httproute -n cloudbees-core
```
Expected: `cjoc   ["cjoc.cbci-terralogic.click"]`

If the install gets stuck in `pending-install` (e.g. from a previous failed attempt), delete and retry:
```bash
helm delete cloudbees-ci -n cloudbees-core
helm install cloudbees-ci cloudbees/cloudbees-core \
  --namespace cloudbees-core \
  -f ~/Downloads/CloudBees_KT/cbci-values.yaml
```

### 9.4 Get Load Balancer hostname

```bash
kubectl get gateway cbci-gateway -n envoy-gateway-system \
  -o jsonpath='{.status.addresses[0].value}'
```

### 9.5 Create DNS wildcard record in Route 53

Create a single CNAME record `*.cbci-terralogic.click` → NLB hostname. The wildcard covers OC and every controller subdomain — no additional DNS entries needed when new controllers are provisioned.

```bash
ZONE_ID=Z037909729OVYQ4AOC29X
LB_HOSTNAME=$(kubectl get gateway cbci-gateway -n envoy-gateway-system -o jsonpath='{.status.addresses[0].value}')

aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch "{
    \"Changes\": [{
      \"Action\": \"CREATE\",
      \"ResourceRecordSet\": {
        \"Name\": \"*.cbci-terralogic.click\",
        \"Type\": \"CNAME\",
        \"TTL\": 300,
        \"ResourceRecords\": [{\"Value\": \"$LB_HOSTNAME\"}]
      }
    }]
  }"
```

Wait for propagation and verify:
```bash
aws route53 wait resource-record-sets-changed --id <ChangeId from output above>
dig +short cjoc.cbci-terralogic.click
```

Expected: resolves to the NLB hostname and then to an IP.

### 9.6 Post-wizard: set executor count to 0 on CJOC

The CBCI setup wizard resets the executor count to 2 (Jenkins default), overriding `NumExecutors: 0` from `cbci-values.yaml`. CJOC is a management plane only — it must not run builds.

Fix via Script Console (Manage Jenkins → Script Console):
```groovy
import jenkins.model.Jenkins
def j = Jenkins.get()
j.setNumExecutors(0)
j.save()
println "Executors now: " + j.numExecutors
```

Or via API:
```bash
ADMIN_PASS=$(kubectl exec -n cloudbees-core cjoc-0 -- cat /var/jenkins_home/secrets/initialAdminPassword)
kubectl exec -n cloudbees-core cjoc-0 -- sh -c "
  curl -sk -u 'admin:$ADMIN_PASS' -c /tmp/ck.txt \
    'https://cjoc.cbci-terralogic.click/crumbIssuer/api/json' > /tmp/crumb.json
  CRUMB=\$(python3 -c \"import json; d=json.load(open('/tmp/crumb.json')); print(d['crumb'])\")
  curl -sk -u 'admin:$ADMIN_PASS' \
    -b /tmp/ck.txt \
    -H \"Jenkins-Crumb: \$CRUMB\" \
    -X POST \
    --data-urlencode 'script=Jenkins.get().setNumExecutors(0); Jenkins.get().save()' \
    'https://cjoc.cbci-terralogic.click/scriptText'
"
```

This dismisses the *"Building on the built-in node can be a security issue"* warning.

### 9.6 Access CloudBees CI

Operations Center: `https://cjoc.cbci-terralogic.click`

Get initial admin password:
```bash
kubectl exec -n cloudbees-core cjoc-0 -- cat /var/jenkins_home/secrets/initialAdminPassword
```

Complete the setup wizard:
1. Paste the initial admin password to unlock
2. Apply the CloudBees CI license
3. Create the admin user
4. Operations Center is ready — you can now provision managed controllers

When you provision a controller (e.g. `team-a`), CBCI automatically creates an HTTPRoute for `team-a.cbci-terralogic.click`. Verify after provisioning:
```bash
kubectl get httproute -n cloudbees-core
```

---

## Phase 10 — Pod Security Standards (PSS)

EKS 1.25+ uses Pod Security Admission (PSA) to enforce Pod Security Standards on namespaces. CBCI checks at startup whether PSS is configured — if CJOC lacks permission to read namespace labels, it shows:

> "CloudBees CI has been unable to check if Pod Security Standards are enabled. Check the logs for more details."

### 10.1 Enforce baseline PSS on CBCI namespaces

`baseline` blocks known privilege escalations (privileged containers, hostPath volumes, host network/PID/IPC) while allowing normal CBCI and agent workloads to run.

```bash
kubectl label namespace cloudbees-core pod-security.kubernetes.io/enforce=baseline --overwrite
kubectl label namespace cloudbees-agents pod-security.kubernetes.io/enforce=baseline --overwrite
```

### 10.2 Grant CJOC permission to read namespace labels

CJOC checks PSS status by reading labels on namespaces. The Helm chart's ClusterRole does not include this permission and it gets **reset on every `helm upgrade`**.

> **Do NOT patch the helm-managed ClusterRole** (`cjoc-master-management-cloudbees-core`) — helm upgrade overwrites it. Instead, create a separate ClusterRole + ClusterRoleBinding that Helm never touches:

```bash
kubectl apply -f - <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cjoc-namespace-reader
  labels:
    app.kubernetes.io/managed-by: kubectl
    app.kubernetes.io/component: cloudbees-ci
rules:
- apiGroups: [""]
  resources: ["namespaces"]
  verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cjoc-namespace-reader
  labels:
    app.kubernetes.io/managed-by: kubectl
    app.kubernetes.io/component: cloudbees-ci
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cjoc-namespace-reader
subjects:
- kind: ServiceAccount
  name: cjoc
  namespace: cloudbees-core
EOF
```

The CJOC service account now inherits permissions from both the helm-managed ClusterRole and this supplemental one. Future `helm upgrade` runs only overwrite the chart-owned role — this one persists.

Verify CJOC can list namespaces:
```bash
kubectl auth can-i list namespaces \
  --as=system:serviceaccount:cloudbees-core:cjoc
```
Expected: `yes`

### 10.3 Restart CJOC to pick up the new permissions

```bash
kubectl rollout restart statefulset/cjoc -n cloudbees-core
kubectl rollout status statefulset/cjoc -n cloudbees-core
```

Wait until rollout shows `rolling update complete`.

### 10.4 Verify

The PSS warning should be gone from the CBCI UI. Confirm no errors in logs:

```bash
kubectl logs statefulset/cjoc -n cloudbees-core --tail=50 | grep -i "pod security"
```

Expected: no output (no PSS errors).

---

## Phase 11 — Reverse Proxy Fix (Envoy Gateway + Monitor Dismissal)

**Symptom:** CBCI UI shows: *"It appears that your reverse proxy set up is broken."*

**Log evidence:**
```
WARNING h.d.ReverseProxySetupMonitor#getTestForReverseProxySetup:
  https://cjoc.cbci-terralogic.click/manage vs. https:
```

**How the test works:**
1. Browser POSTs to `/administrativeMonitor/.../test` (Referer = current page URL)
2. `doTest` URL-encodes the Referer with `Util.rawEncode()` and redirects to `/testForReverseProxySetup/{encoded-referer}/`
3. `getTestForReverseProxySetup` compares the Referer URL (from path) against `jenkins.getRootUrlFromRequest() + "manage"`

**Root cause — Jenkins bug in `rawEncode`:** `Util.rawEncode` does not encode `:` or `/`, so the Referer `https://cjoc.cbci-terralogic.click/manage` is placed unencoded into the redirect path:
```
/testForReverseProxySetup/https://cjoc.cbci-terralogic.click/manage/
```
Stapler (URL router) parses only the **first path segment** after the method name — which is just `https:`. The comparison `"https:".startsWith("https://cjoc.cbci-terralogic.click/manage")` = FALSE → warning fires.

The proxy IS working correctly (`getRootUrlFromRequest()` returns the proper URL, SSL is valid, `X-Forwarded-Proto: https` is set). This is a false positive caused by a known Jenkins encoding bug.

### 11.1 Dismiss the false-positive warning permanently

The monitor warning persists because of the Jenkins `rawEncode` bug. Dismiss it via the API — this persists in `config.xml` under `<disabledAdministrativeMonitors>` and survives restarts.

```bash
ADMIN_PASS=$(kubectl exec -n cloudbees-core cjoc-0 -- cat /var/jenkins_home/secrets/initialAdminPassword)

# Get crumb (session-aware)
kubectl exec -n cloudbees-core cjoc-0 -- sh -c "
  curl -sk -u 'admin:$ADMIN_PASS' -c /tmp/ck.txt \
    'https://cjoc.cbci-terralogic.click/crumbIssuer/api/json' > /tmp/crumb.json
  CRUMB=\$(python3 -c \"import json; d=json.load(open('/tmp/crumb.json')); print(d['crumb'])\")
  curl -sk -u 'admin:$ADMIN_PASS' \
    -b /tmp/ck.txt \
    -H \"Jenkins-Crumb: \$CRUMB\" \
    -X POST --data 'no=yes' \
    'https://cjoc.cbci-terralogic.click/administrativeMonitor/hudson.diagnosis.ReverseProxySetupMonitor/act'
"
```

Verify it is persisted:
```bash
kubectl exec -n cloudbees-core cjoc-0 -- grep -A2 "ReverseProxy" /var/jenkins_home/config.xml
```
Expected:
```xml
<disabledAdministrativeMonitors>
  <string>hudson.diagnosis.ReverseProxySetupMonitor</string>
</disabledAdministrativeMonitors>
```

### 11.2 Verify no more warnings

```bash
kubectl logs statefulset/cjoc -n cloudbees-core --since=5m | grep -i "ReverseProxy"
```

Expected: no output. The warning banner should be gone from the CBCI UI.

---

## Phase 12 — Content Security Policy (CSP)

**Symptom:** CBCI UI shows: *"Jenkins can enforce Content Security Policy (CSP). CSP is disabled by default for backward compatibility, but it is recommended to enable it."*

**What CSP does:** Sets the `Content-Security-Policy` HTTP response header, which tells browsers what resources are allowed to load on a page. Blocks XSS attacks at the browser level — even if malicious script is injected, the browser refuses to execute it.

**CBCI CSP architecture:** CBCI 2.555.x includes a built-in CSP system (`jenkins.security.csp.impl.CspConfiguration`) that ships in **report-only** mode by default. In report-only mode, the browser logs violations but does not block anything. The warning asks you to switch to **enforcement** mode.

This is separate from the standard Jenkins `hudson.model.DirectoryBrowserSupport.CSP` system property (which only controls CSP for workspace/artifact file downloads). Do not set `DirectoryBrowserSupport.CSP` — CBCI manages CSP through its own descriptor.

### 12.1 Enable CSP enforcement via Script Console

```groovy
def cspConfig = Jenkins.instance.getDescriptorByName("jenkins.security.csp.impl.CspConfiguration")
cspConfig.setEnforce(true)
cspConfig.save()
println "enforce: " + cspConfig.isEnforce()
```

Or via API:
```bash
ADMIN_PASS=$(kubectl exec -n cloudbees-core cjoc-0 -- cat /var/jenkins_home/secrets/initialAdminPassword)

CRUMB=$(curl -sk -u "admin:$ADMIN_PASS" -c /tmp/ck.txt \
  'https://cjoc.cbci-terralogic.click/crumbIssuer/api/json' | \
  python3 -c "import sys,json; print(json.load(sys.stdin)['crumb'])")

curl -sk -u "admin:$ADMIN_PASS" \
  -b /tmp/ck.txt \
  -H "Jenkins-Crumb: $CRUMB" \
  -X POST \
  --data-urlencode 'script=
def cspConfig = Jenkins.instance.getDescriptorByName("jenkins.security.csp.impl.CspConfiguration")
cspConfig.setEnforce(true)
cspConfig.save()
println "enforce: " + cspConfig.isEnforce()
' \
  'https://cjoc.cbci-terralogic.click/scriptText'
```

### 12.2 Verify

```bash
curl -sk -I https://cjoc.cbci-terralogic.click/ | grep -i content-security-policy
```

Expected — `content-security-policy` (enforce, not report-only):
```
content-security-policy: base-uri 'none'; default-src 'self'; form-action 'self'; frame-ancestors 'self'; img-src 'self' data:; script-src 'report-sample' 'self'; style-src 'report-sample' 'self' 'unsafe-inline'; ...
```

Confirm monitor cleared via Script Console:
```groovy
def m = Jenkins.instance.administrativeMonitors.find { it.class.name == "jenkins.security.csp.impl.CspRecommendation" }
println "isActivated: " + m.isActivated()   // Expected: false
```

---

## Phase 13 — Plugin Management (CloudBees Assurance Program)

### Concept: CAP Tiers

The **CloudBees Assurance Program (CAP)** is CloudBees's plugin certification program. Every plugin installed in CBCI is classified into one of three tiers:

| Tier | What it means | How to install |
|---|---|---|
| **Tier 1 — CAP Certified** | CloudBees tests, QAs, and ships these plugins as part of CBCI. You get them with the CBCI install. | List in `plugins.yaml` — no version needed, CBCI pins the version |
| **Tier 2 — CAP Compatible** | Jenkins community plugins tested to be compatible with CBCI. CloudBees does not ship them. | Requires `plugin-catalog.yaml` to declare the version |
| **Tier 3 — Community/Uncertified** | Any other plugin. No CloudBees QA. | Requires `plugin-catalog.yaml` with version |

**Rule of thumb:**
- Tier 1 → `plugins.yaml` only
- Tier 2/3 → `plugin-catalog.yaml` first, then reference in `plugins.yaml`

Check CAP tier at: **Manage Jenkins → CloudBees Assurance** or at `https://www.cloudbees.com/jenkins/plugins`

### Concept: CasC Bundle Structure

A CasC Bundle is a folder of YAML files packaged as a Kubernetes ConfigMap and mounted into CJOC or a controller. It fully replaces manual UI configuration — CJOC reads the bundle on startup and applies it.

```
casc-bundle/oc/
├── bundle.yaml      ← descriptor: lists what other files to load
├── plugins.yaml     ← which plugins to install
├── plugin-catalog.yaml  ← (only if Tier 2/3 plugins) declares non-CAP plugins
└── jenkins.yaml     ← JCasC: security realm, authorization, system config
```

**`bundle.yaml`** — the index file. `apiVersion: "2"` is required for OC bundles (`"1"` is for managed controllers). Key is `jcasc` (not `jcasac`):

```yaml
apiVersion: "2"
id: "cjoc"
description: "Operations Center CasC Bundle"
version: "1"
plugins:
- "plugins.yaml"
jcasc:
- "jenkins.yaml"
```

**`plugins.yaml`** — declare plugins by `id`. Tier 1 plugins need no version:

```yaml
plugins:
- id: "oic-auth"
```

**`jenkins.yaml`** — standard JCasC format. All UI configuration expressed as YAML.

### Concept: How CBCI Loads the Bundle

```
casc-bundle/oc/ folder
    ↓
kubectl create configmap oc-casc-bundle --from-file=casc-bundle/oc/
    ↓
Kubernetes ConfigMap (all files as keys)
    ↓
cbci-values.yaml: OperationsCenter.CasC.Enabled: true
                  OperationsCenter.CasC.ConfigMapName: oc-casc-bundle
    ↓
CBCI Helm chart mounts the ConfigMap into the CJOC pod at startup
    ↓
CJOC reads bundle.yaml, loads plugins.yaml + jenkins.yaml
    ↓
Plugins installed, JCasC applied — no manual UI configuration needed
```

After any change to the bundle files, recreate the ConfigMap and restart CJOC:

```bash
kubectl delete configmap oc-casc-bundle -n cloudbees-core
kubectl create configmap oc-casc-bundle -n cloudbees-core \
  --from-file=casc-bundle/oc/
kubectl rollout restart statefulset/cjoc -n cloudbees-core
kubectl rollout status statefulset/cjoc -n cloudbees-core
```

### 13.1 Verify plugin location in UI

Plugins installed via CasC bundle appear in **Manage Jenkins → Plugins → Installed**. You can also see the CAP tier badge next to each plugin in **Manage Jenkins → CloudBees Assurance**.

---

## Phase 14 — Google OIDC Authentication + SSO Relay

### Concept: Authentication Architecture

```
Browser → CJOC (https://cjoc.cbci-terralogic.click)
              ↓ if not authenticated
          SSO Relay (https://sso-relay.cbci-terralogic.click/sso-relay/oidc)
              ↓ redirects to
          Google (accounts.google.com)
              ↓ callback with authorization code
          SSO Relay → CJOC → token exchange with Google
              ↓
          User logged in to CJOC
              ↓
          Managed controllers → delegate auth to CJOC (no separate IdP registration)
```

**SSO Relay** is a separate pod that handles the OIDC redirect URI. Benefits:
- Only one redirect URI registered with Google (the relay URL), not one per controller
- Controllers continue to authenticate even if CJOC is temporarily offline (HA)
- Scale the relay pod independently of CJOC

**Escape hatch** — a local admin account that bypasses OIDC. Used if OIDC is misconfigured or Google is unreachable. With OIDC active, basic auth uses the escape hatch credentials (`admin`/`admin`), not the original `initialAdminPassword`.

### 14.1 Create Google OAuth 2.0 credentials

In Google Cloud Console (APIs & Services → Credentials):
1. Create OAuth 2.0 Client ID (Web application)
2. Add authorized redirect URIs:
   - `https://cjoc.cbci-terralogic.click/securityRealm/finishLogin` (OC direct — keep during validation)
   - `https://sso-relay.cbci-terralogic.click/sso-relay/oidc` (SSO Relay — primary after enabling relay)
3. Note the `client_id` and `client_secret`

### 14.2 Store credentials as a Kubernetes secret

```bash
kubectl create secret generic oidc-credentials \
  -n cloudbees-core \
  --from-literal=client-id="<YOUR_CLIENT_ID>" \
  --from-literal=client-secret="<YOUR_CLIENT_SECRET>"
```

The CBCI Helm chart injects these into the CJOC pod as environment variables (`OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`). The `jenkins.yaml` JCasC references them via `${OIDC_CLIENT_ID}` and `${OIDC_CLIENT_SECRET}` — credentials never appear in the ConfigMap.

### 14.3 CasC Bundle files

**`casc-bundle/oc/plugins.yaml`** — both plugins are CAP Tier 1, no `plugin-catalog.yaml` needed:

```yaml
plugins:
- id: "oic-auth"
- id: "cloudbees-sso-relay-oidc"
```

**`casc-bundle/oc/jenkins.yaml`** — full OIDC configuration with escape hatch and SSO Relay:

```yaml
jenkins:
  securityRealm:
    oic:
      clientId: "${OIDC_CLIENT_ID}"
      clientSecret: "${OIDC_CLIENT_SECRET}"
      serverConfiguration:
        wellKnown:
          wellKnownOpenIDConfigurationUrl: "https://accounts.google.com/.well-known/openid-configuration"
          scopesOverride: "openid email profile"
      userNameField: "email"
      fullNameFieldName: "name"
      emailFieldName: "email"
      disableSslVerification: false
      logoutFromOpenidProvider: true
      sendScopesInTokenRequest: true
      # Google email addresses are case-insensitive — match that behavior
      userIdStrategy: "caseInsensitive"
      groupIdStrategy: "caseInsensitive"
      properties:
      - escapeHatch:
          username: "admin"
          secret: "admin"

  authorizationStrategy:
    loggedInUsersCanDoAnything:
      allowAnonymousRead: false
```

Key fields for oic-auth v4.x (field names changed from v3.x):
- `serverConfiguration.wellKnown.wellKnownOpenIDConfigurationUrl` — auto-discovers all endpoints from Google's discovery document
- `scopesOverride` — overrides the default scope list (not `scopes`)
- `properties` — list of extension properties; escape hatch is declared here
- `userIdStrategy`/`groupIdStrategy` — set at the `oic` level (not inside `serverConfiguration`)

> **Note on SSO Relay + OIDC:** The `- "relay"` property requires the `cloudbees-sso-relay-oidc` plugin to be installed — without it CJOC crashes at startup with `No OidcProperty implementation found for relay`. The Helm chart injects `SSORELAY_URL` and `SSORELAY_FRONTEND_URL` JVM flags automatically, but the plugin is still required for oic-auth to use the relay as the redirect URI.

**`casc-bundle/oc/bundle.yaml`**:

```yaml
apiVersion: "2"
id: "cjoc"
description: "Operations Center CasC Bundle"
version: "1"
plugins:
- "plugins.yaml"
jcasc:
- "jenkins.yaml"
```

### 14.4 Enable SSO Relay in cbci-values.yaml

```yaml
SsoRelay:
  enabled: true
```

Also ensure the OIDC secret is injected into the OC pod (already in `cbci-values.yaml`):

```yaml
OperationsCenter:
  CasC:
    Enabled: true
    ConfigMapName: oc-casc-bundle
  ContainerEnv:
    - name: OIDC_CLIENT_ID
      valueFrom:
        secretKeyRef:
          name: oidc-credentials
          key: client-id
    - name: OIDC_CLIENT_SECRET
      valueFrom:
        secretKeyRef:
          name: oidc-credentials
          key: client-secret
```

### 14.5 Deploy — create ConfigMap and upgrade Helm

```bash
# Create (or recreate) the CasC bundle ConfigMap
kubectl delete configmap oc-casc-bundle -n cloudbees-core --ignore-not-found
kubectl create configmap oc-casc-bundle -n cloudbees-core \
  --from-file=~/Downloads/CloudBees_KT/casc-bundle/oc/

# Upgrade Helm to enable SSO Relay and CasC
helm upgrade cloudbees-ci cloudbees/cloudbees-core \
  --namespace cloudbees-core \
  -f ~/Downloads/CloudBees_KT/cbci-values.yaml

# Restart CJOC to pick up the new bundle
kubectl rollout restart statefulset/cjoc -n cloudbees-core
kubectl rollout status statefulset/cjoc -n cloudbees-core
```

Verify the SSO Relay pod is running:

```bash
kubectl get po -l app.kubernetes.io/component=ssorelay -n cloudbees-core
```

### 14.6 Verify OIDC is active

After restart, anonymous requests should return 403 (not the login page):

```bash
curl -sk -o /dev/null -w "%{http_code}" https://cjoc.cbci-terralogic.click/api/json
```

Expected: `403`

To log in to the UI — click "Login with Google". The redirect goes through the SSO Relay.

To log in via escape hatch (CLI/API bypass):

```bash
curl -sk -u 'admin:admin' https://cjoc.cbci-terralogic.click/api/json
```

### 14.7 Reprovision managed controllers

After enabling SSO Relay, existing managed controllers do not automatically receive the relay environment variables. Reprovision each controller from the OC UI:

1. OC → **Controllers** → click the controller
2. **Reprovision** (not restart — reprovision injects updated environment)

Without reprovisioning, controllers cannot authenticate via relay if OC is offline.

### 14.8 Troubleshooting

**OicIdStrategyMonitor warning:** *"The Openid Connect Security Realm was configured before the introduction of the 'Username case sensitivity'..."*
- This warning appears even when `userIdStrategy`/`groupIdStrategy` are correctly set via JCasC
- The monitor checks an internal flag that is set only when the security realm is saved via the UI
- Dismiss via Script Console:

```groovy
import org.jenkinsci.plugins.oic.monitor.OicIdStrategyMonitor
def monitor = Jenkins.instance.administrativeMonitors.find { it instanceof OicIdStrategyMonitor }
monitor.disable(true)
println "disabled: " + monitor.isDisabled()
```

**Bundle schema error on startup (CrashLoopBackOff):**
- `jcasac` (typo) → must be `jcasc`
- `apiVersion: "1"` for OC bundle → must be `"2"` (`"1"` is for managed controllers)
- Wrong field names are reported explicitly in the log with a list of valid attributes — check `kubectl logs`

**oic-auth v4.x field name changes from v3.x:**
- `wellKnownOpenIDConfigurationEndpoint` → `wellKnownOpenIDConfigurationUrl`
- `scopes` → `scopesOverride`
- `wellKnownConfiguration` → `wellKnown`
- Escape hatch moved from top-level fields to `properties[].escapeHatch`

---

## Phase 15 — GitOps CasC Bundle Architecture

### Concept: Why GitOps for Bundles

Instead of managing bundles as Kubernetes ConfigMaps (manual, no audit trail), CBCI supports pulling bundles directly from Git. Changes to bundle files in Git automatically propagate to CJOC and controllers — true GitOps.

```
GitHub (blazeupai/gitops, branch: cbci)
├── casc-bundles/oc/              ← OC bundle
│   ├── bundle.yaml
│   ├── plugins.yaml
│   ├── jenkins.yaml
│   └── items.yaml                ← defines managed controllers (Phase 16)
└── casc-bundles/controller/
    └── dev1/                     ← dev1 controller bundle
        ├── bundle.yaml
        ├── plugins.yaml
        └── jenkins.yaml
```

**Two separate retrieval mechanisms:**

| | OC Bundle Retriever | CasC Bundle Service |
|---|---|---|
| What it serves | OC's own bundle | Controller bundles |
| How it runs | Init container + sidecar in CJOC pod | Separate deployment (2 replicas) |
| Helm key | `OperationsCenter.CasC.Retriever` | `CascBundleService` (note: lowercase 'asc') |
| Config secret | `casc-retriever-ssh` | `casc-bundle-service-config` |
| Auto-reload | Sidecar polls every 20 min | Polls every 5 min |

### 15.1 Generate SSH deploy key

Generate an RSA key — **not Ed25519**. The CasC Bundle Service uses jsch internally which does not support Ed25519 OpenSSH format keys. RSA is universally supported.

```bash
ssh-keygen -t rsa -b 4096 -C "cbci-casc-bundle-retriever" \
  -f ~/.ssh/id_rsa_cbci_bundle_service -N ""
```

Two files created:
- `~/.ssh/id_rsa_cbci_bundle_service.pub` → add to GitHub as deploy key (read-only)
- `~/.ssh/id_rsa_cbci_bundle_service` → goes into Kubernetes secret

### 15.2 Add deploy key to GitHub

In the GitHub repo (Settings → Deploy keys → Add deploy key):
- **Title:** any descriptive name
- **Key:** contents of `id_rsa_cbci_bundle_service.pub`
- **Allow write access:** NO (read-only)

One deploy key covers both the OC Bundle Retriever and the CasC Bundle Service — both use the same key.

### 15.3 Create Kubernetes secrets

**OC Bundle Retriever secret** — contains the SSH private key and GitHub's known_hosts:

```bash
KNOWN_HOSTS=$(ssh-keyscan github.com 2>/dev/null | grep -v "^#")

kubectl create secret generic casc-retriever-ssh \
  -n cloudbees-core \
  --from-file=id_rsa=~/.ssh/id_rsa_cbci_bundle_service \
  --from-literal=known_hosts="$KNOWN_HOSTS"
```

**CasC Bundle Service secret** — contains full connector config with SSH key embedded:

```bash
PRIVATE_KEY=$(cat ~/.ssh/id_rsa_cbci_bundle_service)

cat > /tmp/bundle-service-config.yaml << EOF
connectors:
  - id: gitops-connector
    url: git@github.com:blazeupai/gitops.git
    branch: cbci
    path: casc-bundles/controller/
    type: scm
    credential:
      credentialId: cbci-casc-ssh

credentials:
  - credentialId: cbci-casc-ssh
    type: sshKey
    sshKey: |
$(echo "$PRIVATE_KEY" | sed 's/^/      /')
EOF

kubectl create secret generic casc-bundle-service-config \
  -n cloudbees-core \
  --from-file=service-configuration.yaml=/tmp/bundle-service-config.yaml
rm /tmp/bundle-service-config.yaml
```

### 15.4 Update cbci-values.yaml

Replace the ConfigMap-based CasC config with the Retriever + Bundle Service:

```yaml
OperationsCenter:
  CasC:
    Enabled: true
    Retriever:
      Enabled: true
      scmRepo: "git@github.com:blazeupai/gitops.git"
      scmBranch: "cbci"
      scmBundlePath: "casc-bundles/oc"
      secrets:
        sshConfig: casc-retriever-ssh

CascBundleService:
  enabled: true
  createConfig: false   # we manage casc-bundle-service-config manually
  ssh:
    strictHostKeyCheckingEnabled: false   # re-enable with proper known_hosts in prod
```

> **Helm key gotcha:** The chart key is `CascBundleService` (lowercase 'asc'). Using `CasCBundleService` (capital C) silently does nothing — the service will not be deployed.

### 15.5 Deploy

```bash
helm upgrade cloudbees-ci cloudbees/cloudbees-core \
  --namespace cloudbees-core \
  -f ~/Downloads/CloudBees_KT/cbci-values.yaml

kubectl rollout restart statefulset/cjoc -n cloudbees-core
kubectl rollout status statefulset/cjoc -n cloudbees-core
```

The Helm upgrade notes should show:
```
Cloudbees Casc Retriever is Enabled
Cloudbees Casc Bundle Service is Enabled
```

### 15.6 Verify

**OC Bundle Retriever** (init container clones bundle before CJOC starts):
```bash
kubectl logs -n cloudbees-core cjoc-0 -c casc-retriever-init-container 2>&1 | grep -E "successful|failed"
```
Expected: `Checkout successful` and `Update successful`

**CasC Bundle Service** (serving controller bundles):
```bash
kubectl logs -n cloudbees-core deployment/casc-bundle-service --tail=15
```
Expected: `Application is ready` with no ERROR or WARN lines about SSH.

**Delete the old ConfigMap** (no longer needed — retriever uses emptyDir):
```bash
kubectl delete configmap oc-casc-bundle -n cloudbees-core --ignore-not-found
```

### 15.7 Troubleshooting

**`CasCBundleService` vs `CascBundleService` key name:**
The Helm chart uses `CascBundleService` (lowercase 'asc'). Using `CasCBundleService` is silently ignored — no error, no deployment. Verify with `helm show values`.

**`UnknownHostKey: github.com` in Bundle Service:**
The `knownHosts` field is not valid on the connector (`known properties: branch, path, webhookSecret, id, url, credential`). Use `CascBundleService.ssh.strictHostKeyCheckingEnabled: false` in Helm values to bypass, or mount a proper known_hosts file in production.

**`Auth fail for methods 'publickey'` in Bundle Service:**
The Bundle Service uses jsch internally, which does not support Ed25519 keys in OpenSSH format. Use RSA 4096 keys instead.

**`Unrecognized field "privateKey"` in Bundle Service:**
The SSH credential field is `sshKey`, not `privateKey`. Valid SshCredential fields: `credentialId`, `source`, `sshKey`, `passPhrase`.

**OC Bundle Retriever broken after changing deploy key:**
Both the OC Retriever (`casc-retriever-ssh`) and the CasC Bundle Service (`casc-bundle-service-config`) use the same GitHub deploy key. If you rotate the key on GitHub, update both Kubernetes secrets and restart both CJOC and the Bundle Service deployment.

---

## Phase 16 — Managed Controller Provisioning via CasC (items.yaml)

### Concept

Instead of creating managed controllers via the OC UI, define them in `items.yaml` in the OC CasC bundle. The OC Bundle Retriever picks up the file from Git and CBCI auto-provisions the controller pod — no manual UI steps.

**How it works:**
1. `items.yaml` in `casc-bundles/oc/` declares the controller as a Jenkins item (kind: `managedController`)
2. `cascAutoControllerProvisioning` in `jenkins.yaml` tells CJOC to automatically provision (start the pod) as soon as the item is created
3. `configurationAsCode.cascBundleServiceBundle` points the controller to its bundle in the CasC Bundle Service

### 16.1 Required OC plugins

The `cloudbees-casc-items-*` plugins must be in `casc-bundles/oc/plugins.yaml` — without them, the `items` section of `bundle.yaml` is silently ignored (no error, controller never created):

```yaml
plugins:
- id: "oic-auth"
- id: "cloudbees-sso-relay-oidc"
- id: "cloudbees-casc-items-api"        # required for items.yaml support
- id: "cloudbees-casc-items-commons"    # required for items.yaml support
- id: "cloudbees-casc-items-server"     # required — also provides cascAutoControllerProvisioning
```

### 16.2 OC bundle file changes

Three files in `casc-bundles/oc/` need updating:

**`bundle.yaml`** — bump version and add `items` section:
```yaml
apiVersion: "2"
id: "cjoc"
description: "Operations Center CasC Bundle"
version: "7"                        # increment on every bundle change
plugins:
- "plugins.yaml"
jcasc:
- "jenkins.yaml"
items:                              # NEW
- "items.yaml"
```

**`jenkins.yaml`** — add auto-provisioning config under `unclassified`:
```yaml
unclassified:
  cascAutoControllerProvisioning:
    provisionControllerOnCreation: true   # spin up the pod automatically
    fireAndForget: true                   # don't block CasC reload waiting for connection
    initialDelay: 15                      # seconds before first provisioning attempt
    timeout: 600                          # seconds to wait for controller to come online
    duration: 60                          # polling interval in seconds
```

> `cascAutoControllerProvisioning` is provided by `cloudbees-casc-items-server`. If that plugin is missing, CJOC throws `SEVERE: Invalid configuration elements: cascAutoControllerProvisioning` on boot.

**`items.yaml`** — declare the managed controller:
```yaml
removeStrategy:
  items: "none"    # never delete items that exist on disk but aren't in this file
  rbac: "sync"

items:
  - kind: managedController
    name: "dev1"
    displayName: "Dev 1 Controller"
    description: "Development team controller"
    properties:
      - configurationAsCode:
          # cascBundleServiceBundle format: base64("connectorId:bundleId")
          # echo -n "gitops-connector:dev1" | base64  →  Z2l0b3BzLWNvbm5lY3RvcjpkZXYx
          cascBundleServiceBundle: "Z2l0b3BzLWNvbm5lY3RvcjpkZXYx"
      - healthReporting:
          enabled: true
      - envelopeExtension:
          allowExceptions: false
    configuration:
      kubernetes:
        cpus: 2.9       # m5.xlarge allocatable = 3920m, system pods use ~940m → max 2980m free
        memory: 6144
        disk: 50
        domain: dev1                      # results in dev1.cbci-terralogic.click (Subdomain: true)
        clusterEndpointId: default
```

> **`removeStrategy: items: "none"`** is critical — without it, CasC will delete any controller not listed in items.yaml (including ones created via the UI). Use `"none"` during onboarding; switch to `"sync"` only when all controllers are fully managed via CasC.

### 16.3 cascBundleServiceBundle field — critical details

This is the most subtle part of the entire setup. Two fields look similar but do very different things:

| Field | Bundle source | When to use |
|---|---|---|
| `bundle: dev1` | OC-managed CasC (OC_CASC) | OC stores and serves the bundle directly |
| `cascBundleServiceBundle: <ref>` | CasC Bundle Service (BUNDLE_SERVICE) | Bundle Service pulls from Git and serves it |

**For the Bundle Service path, the value format is:**
```
base64("connectorId:bundleId")   ← colon separator, ENTIRE string base64-encoded
```

To compute it:
```bash
echo -n "gitops-connector:dev1" | base64
# → Z2l0b3BzLWNvbm5lY3RvcjpkZXYx
```

What happens inside the Bundle Service:
1. CJOC writes `{"bundleRef": "Z2l0b3BzLWNvbm5lY3RvcjpkZXYx", ...}` to the `service-account-casc-bundle` ConfigMap, keyed by `base64(serviceAccountJwtSub)` without padding
2. Controller pod sends its service account JWT to the Bundle Service on startup
3. Bundle Service decodes the JWT, looks up the ConfigMap, gets the `bundleRef`
4. Bundle Service base64-decodes the `bundleRef` → `gitops-connector:dev1`
5. Splits on `:` → `connectorId=gitops-connector`, `bundleId=dev1`
6. Serves the bundle from `bundle-storage/gitops-connector/dev1/`

**Common errors and what they mean:**

| Error | Cause |
|---|---|
| `Illegal base64 character 2d` | Using plain `connectorId/bundleId` — the `-` in connector name is invalid base64 |
| `incorrect ending byte at 24` | Base64 with `=` padding — Bundle Service uses padding-free decode |
| `ArrayIndexOutOfBoundsException: Index 1 out of bounds for length 1` | Wrong separator — must be `:` not `/` in the plaintext before encoding |
| `Initialising controller with CasC bundle null` | Used `bundle:` field instead of `cascBundleServiceBundle:` |

### 16.4 Push to GitHub

```bash
cd /tmp/gitops-cbci
git add casc-bundles/oc/
git commit -m "feat(oc-casc): provision dev1 controller via CasC items.yaml + Bundle Service"
git push origin cbci
```

### 16.5 Apply and verify

```bash
# Restart CJOC to pick up new bundle from GitHub
kubectl delete pod cjoc-0 -n cloudbees-core
kubectl rollout status statefulset/cjoc -n cloudbees-core

# After ~30s, CJOC applies items.yaml → auto-provisions dev1
kubectl get pods -n cloudbees-core | grep dev1

# Verify ConfigMap was populated with correct bundleRef
kubectl get configmap service-account-casc-bundle -n cloudbees-core -o jsonpath='{.data}' \
  | python3 -c "import sys,json; [print(v) for v in json.load(sys.stdin).values()]"
# Should show: {"bundleRef": "Z2l0b3BzLWNvbm5lY3RvcjpkZXYx", "url": "..."}

# Verify bundle downloaded on controller
kubectl logs -n cloudbees-core dev1-0 -c jenkins | grep -E "download|bundle|JCasC"
# Expected: "Performed the action download with accepted result at the attempt #1"
# Expected: "Using JCasC config: /var/jenkins_home/core-casc-bundle/jcasc/jenkins.yaml"
```

Controller URL: `https://dev1.cbci-terralogic.click/`

### 16.6 Adding more controllers

To add another controller (e.g., `dev2`):

1. Create `casc-bundles/controller/dev2/` in Git with `bundle.yaml`, `plugins.yaml`, `jenkins.yaml`
2. Compute its bundle ref: `echo -n "gitops-connector:dev2" | base64`
3. Add an entry under `items` in `casc-bundles/oc/items.yaml` with that base64 value
4. Bump `version` in `casc-bundles/oc/bundle.yaml`
5. Push to Git — CJOC retriever picks it up, auto-provisions the controller

No UI interaction required.

---

## Phase 17 — Engineering Console Demo: Build Agent Prerequisites

These are one-time setup steps required before the `blazeupai/engineering-console` pipeline can run on the dev1 controller. All resources live in `cloudbees-agents` (where ephemeral build pods run).

### 17.1 Nx build cache PVC (EFS static provisioning)

The Jenkinsfile mounts a PVC at `/root/.nx/cache` to persist the Nx build cache across builds, avoiding full rebuilds when only one app changed.

**Why EFS (not EBS):** The dedicated agent node pool (`role=agent:NoSchedule` taint) spans both AZs via Cluster Autoscaler. EBS volumes are AZ-locked — if the agent node that autoscales up is in a different AZ from the EBS volume, the pod gets stuck in `Pending` with `volume node affinity conflict`. EFS is regional (no AZ constraint), so the build pod can land on any node regardless of AZ.

**Why static provisioning:** The EFS CSI controller cannot reach the EFS API from inside the cluster (security group blocks egress). Dynamic provisioning fails with `DeadlineExceeded`. Create the access point manually via AWS CLI.

#### Step 1 — Create EFS access point for nx-cache

```bash
aws efs create-access-point \
  --file-system-id fs-04a24b9439c63781d \
  --posix-user Uid=1000,Gid=1000 \
  --root-directory "Path=/nx-cache,CreationInfo={OwnerUid=1000,OwnerGid=1000,Permissions=700}" \
  --query "AccessPointId" --output text
```

**Access Point ID:** `fsap-01d05255e60b315f1`

#### Step 2 — Create static PV and PVC

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nx-cache-efs-static
spec:
  capacity:
    storage: 10Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: efs-cloudbees
  claimRef:
    namespace: cloudbees-agents
    name: nx-cache-pvc
  csi:
    driver: efs.csi.aws.com
    volumeHandle: "fs-04a24b9439c63781d::fsap-01d05255e60b315f1"
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nx-cache-pvc
  namespace: cloudbees-agents
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 10Gi
  storageClassName: efs-cloudbees
  volumeName: nx-cache-efs-static
EOF
```

Verify bound immediately:
```bash
kubectl get pvc nx-cache-pvc -n cloudbees-agents
```
Expected: `STATUS: Bound`

**Notes:**
- `claimRef` on the PV pre-binds it to this exact PVC — the PVC does not need to wait for a pod
- If an old EBS PVC exists with the same name, delete it first. It may be stuck in `Terminating` if build pods are using it — force-delete those pods first, then the PVC will clear

### 17.2 GCP Artifact Registry credentials secret

The Jenkinsfile uses [Kaniko](https://github.com/GoogleContainerTools/kaniko) to build Docker images without a Docker daemon. Kaniko reads `/kaniko/.docker/config.json` to authenticate with the registry when pushing.

**Registry:** `us-west1-docker.pkg.dev/blazeup-staging/blazeupai`

#### Step 1 — Create a dedicated GCP service account

```bash
gcloud iam service-accounts create cbci-artifact-pusher \
  --project=blazeup-staging \
  --display-name="CloudBees CI Artifact Registry Pusher"
```

#### Step 2 — Grant Artifact Registry Writer role

```bash
gcloud projects add-iam-policy-binding blazeup-staging \
  --member="serviceAccount:cbci-artifact-pusher@blazeup-staging.iam.gserviceaccount.com" \
  --role="roles/artifactregistry.writer"
```

#### Step 3 — Download key, build dockerconfig, create secret, clean up

```bash
# Download the SA key
gcloud iam service-accounts keys create /tmp/cbci-sa-key.json \
  --iam-account=cbci-artifact-pusher@blazeup-staging.iam.gserviceaccount.com \
  --project=blazeup-staging

# Build the Docker config Kaniko expects (_json_key auth)
AUTH=$(echo -n "_json_key:$(cat /tmp/cbci-sa-key.json)" | base64 | tr -d '\n')
cat > /tmp/dockerconfig.json <<EOF
{
  "auths": {
    "us-west1-docker.pkg.dev": {
      "auth": "${AUTH}"
    }
  }
}
EOF

# Create the Kubernetes secret
kubectl create secret generic gcp-registry-dockerconfig \
  -n cloudbees-agents \
  --from-file=.dockerconfigjson=/tmp/dockerconfig.json \
  --type=kubernetes.io/dockerconfigjson

# Remove key files immediately — never leave SA keys on disk
rm /tmp/cbci-sa-key.json /tmp/dockerconfig.json
```

**Why `_json_key` auth format:** GCP Artifact Registry accepts two credential formats for non-GKE clients:
- `_json_key` + service account JSON key (used here — works from any cloud)
- `oauth2accesstoken` + short-lived token (not suitable for Kubernetes secrets — tokens expire in 1 hour)

#### Rotate the key (if needed in future)

```bash
# List existing keys
gcloud iam service-accounts keys list \
  --iam-account=cbci-artifact-pusher@blazeup-staging.iam.gserviceaccount.com \
  --project=blazeup-staging

# Delete old key, create new one, recreate the secret
gcloud iam service-accounts keys delete <KEY_ID> \
  --iam-account=cbci-artifact-pusher@blazeup-staging.iam.gserviceaccount.com \
  --project=blazeup-staging

# Then repeat Step 3 above, but patch instead of create:
kubectl create secret generic gcp-registry-dockerconfig \
  -n cloudbees-agents \
  --from-file=.dockerconfigjson=/tmp/dockerconfig.json \
  --type=kubernetes.io/dockerconfigjson \
  --dry-run=client -o yaml | kubectl apply -f -
```

### 17.3 GitHub PAT scope for webhook auto-registration

The GitHub Branch Source plugin auto-registers a webhook on the `blazeupai/engineering-console` repo so pushes trigger builds immediately (instead of waiting for the scheduled folder scan).

**Required PAT scope:** `admin:repo_hook`

Add it to the existing PAT in GitHub without regenerating the token:

> **GitHub → Settings → Developer settings → Personal access tokens → (your token) → Edit → check `admin:repo_hook` → Update token**

The token value stays the same — no need to update `casc-oc-secrets`. The next org folder scan on dev1 will auto-register the webhook.

### 17.4 Add agent node pool toleration to Jenkinsfile

The dedicated agent node pool has a `role=agent:NoSchedule` taint. Build agent pods must declare a matching toleration or the scheduler will never place them on those nodes — they'll land on the already-CPU-saturated application nodes instead.

Add the `tolerations` block to the pod spec inside the `agent { kubernetes { yaml """ ... """ } }` block in the Jenkinsfile:

```yaml
  tolerations:
  - key: role
    value: agent
    effect: NoSchedule
```

Place it just before the `volumes:` section (after the last container definition). The full relevant section looks like:

```yaml
  - name: kubectl
    image: bitnami/kubectl:latest
    command: ['cat']
    tty: true

  tolerations:
  - key: role
    value: agent
    effect: NoSchedule
  volumes:
  - name: nx-cache
    ...
```

Commit and push:
```bash
cd /Users/SekharYadavalli/engineering-console
git add Jenkinsfile
git commit -m "fix: add role=agent toleration so builds land on dedicated agent node pool"
git push
```

### 17.5 Verify all prerequisites

```bash
# Confirm PVC exists and is Bound
kubectl get pvc nx-cache-pvc -n cloudbees-agents

# Confirm registry secret exists
kubectl get secret gcp-registry-dockerconfig -n cloudbees-agents

# Confirm GCP SA exists with correct role
gcloud projects get-iam-policy blazeup-staging \
  --flatten="bindings[].members" \
  --filter="bindings.members:cbci-artifact-pusher" \
  --format="table(bindings.role)"

# Confirm Jenkinsfile has toleration
grep -A 3 "tolerations" /Users/SekharYadavalli/engineering-console/Jenkinsfile
```

Expected:
```
ROLE
roles/artifactregistry.writer
```

---

## Phase 18 — HA Active-Active for Managed Controller (dev1)

CloudBees CI on Kubernetes supports running a managed controller with multiple active replicas sharing one JENKINS_HOME over EFS (RWX). Both pods serve HTTP traffic; the ingress load-balances across them. If one pod dies, the other continues serving without interruption.

### Concept: Why RWX storage is required

A standard controller uses an EBS-backed PVC (`ReadWriteOnce`) — only one pod can mount it at a time. For HA, all replicas must share the **same** JENKINS_HOME simultaneously, which requires `ReadWriteMany`. EFS (NFS) supports RWX across pods in multiple AZs.

### 18.1 Fix EFS CSI IAM — switch from Pod Identity to IRSA

The EFS CSI driver service account (`kube-system/efs-csi-controller-sa`) is annotated for IRSA, but the IAM role trust policy was created for EKS Pod Identity (`pods.eks.amazonaws.com`). These two mechanisms are incompatible — update the role trust policy to IRSA:

```bash
aws iam update-assume-role-policy \
  --role-name AmazonEKS_EFS_CSI_DriverRole \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Principal": {
          "Federated": "arn:aws:iam::619071313382:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/B17DA7A156550F2D0F715F519E7597DC"
        },
        "Action": "sts:AssumeRoleWithWebIdentity",
        "Condition": {
          "StringLike": {
            "oidc.eks.us-east-1.amazonaws.com/id/B17DA7A156550F2D0F715F519E7597DC:sub": "system:serviceaccount:kube-system:efs-csi-controller-sa"
          }
        }
      }
    ]
  }'

kubectl rollout restart deployment/efs-csi-controller -n kube-system
kubectl rollout status deployment/efs-csi-controller -n kube-system --timeout=90s
```

> **Why not dynamic provisioning?** The EFS CSI controller uses gRPC to call the EFS API (`DescribeAccessPoints`, `CreateAccessPoint`) from inside the cluster. If there is no VPC endpoint for EFS or the security group blocks egress to the EFS API endpoint, these calls time out (`DeadlineExceeded`). The workaround is static provisioning — create the access point manually via AWS CLI and skip the dynamic provisioner entirely.

### 18.2 Create EFS access point (static provisioning)

```bash
aws efs create-access-point \
  --file-system-id fs-04a24b9439c63781d \
  --posix-user Uid=1000,Gid=1000 \
  --root-directory "Path=/jenkins-home-dev1,CreationInfo={OwnerUid=1000,OwnerGid=1000,Permissions=755}" \
  --tags Key=Name,Value=jenkins-home-dev1 \
  --query "AccessPointId" --output text
```

**Access Point ID:** `fsap-0021943b87892f67a`

### 18.3 Create the RWX PV and PVC

Static provisioning — the PV references the access point directly. The dynamic provisioner is bypassed entirely.

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolume
metadata:
  name: jenkins-home-dev1-rwx
spec:
  capacity:
    storage: 50Gi
  volumeMode: Filesystem
  accessModes:
  - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: efs-cloudbees
  csi:
    driver: efs.csi.aws.com
    volumeHandle: fs-04a24b9439c63781d::fsap-0021943b87892f67a
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: jenkins-home-dev1-rwx
  namespace: cloudbees-core
  labels:
    com.cloudbees.cje.tenant: dev1
    com.cloudbees.cje.type: master
spec:
  accessModes:
  - ReadWriteMany
  storageClassName: efs-cloudbees
  volumeName: jenkins-home-dev1-rwx
  resources:
    requests:
      storage: 50Gi
EOF

kubectl get pvc jenkins-home-dev1-rwx -n cloudbees-core
```

Expected: `STATUS: Bound` immediately (static PV binds without waiting for a pod).

### 18.4 Migrate JENKINS_HOME from RWO to RWX

Scale dev1 to 0 first so the source PVC is quiesced, then rsync all data to the EFS PVC:

```bash
# Scale down — no writes to source during migration
kubectl scale statefulset dev1 -n cloudbees-core --replicas=0

# Launch migration pod mounting both PVCs
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: dev1-migrate
  namespace: cloudbees-core
spec:
  restartPolicy: Never
  containers:
  - name: migrate
    image: alpine
    command: ["/bin/sh", "-c", "apk add --no-cache rsync && rsync -av --exclude='workspace' /src/ /dst/ && echo DONE"]
    volumeMounts:
    - name: src
      mountPath: /src
    - name: dst
      mountPath: /dst
  volumes:
  - name: src
    persistentVolumeClaim:
      claimName: jenkins-home-dev1-0
  - name: dst
    persistentVolumeClaim:
      claimName: jenkins-home-dev1-rwx
EOF

# Wait and stream logs
kubectl wait pod/dev1-migrate -n cloudbees-core --for=condition=Ready --timeout=120s
kubectl logs -n cloudbees-core dev1-migrate -f
```

Expected output ends with transfer stats and `DONE`. Rsync exit code 23 (some files not transferred) is acceptable — it's typically just `chown /dst/.` and `lost+found` permission errors on the EFS root, not actual JENKINS_HOME data.

Clean up:
```bash
kubectl delete pod dev1-migrate -n cloudbees-core
```

### 18.5 Recreate StatefulSet with shared RWX volume and 2 replicas

StatefulSet `volumeClaimTemplates` cannot be edited in-place — delete the StatefulSet while keeping pods and PVCs intact (`--cascade=orphan`), then recreate with the shared RWX volume.

> The key change: replace `volumeClaimTemplates` (which creates a separate PVC per pod) with a `volumes` entry pointing to the single shared `jenkins-home-dev1-rwx` PVC.

```bash
# Backup existing StatefulSet
kubectl get statefulset dev1 -n cloudbees-core -o yaml > /tmp/dev1-sts-backup.yaml

# Delete StatefulSet — orphan cascade keeps PVCs intact
kubectl delete statefulset dev1 -n cloudbees-core --cascade=orphan

# Recreate with RWX shared volume and 2 replicas
python3 - <<'PYEOF' | kubectl apply -f -
import yaml

with open('/tmp/dev1-sts-backup.yaml') as f:
    sts = yaml.safe_load(f)

# Strip server-managed fields
for k in ['managedFields', 'resourceVersion', 'uid', 'generation',
          'creationTimestamp', 'selfLink']:
    sts['metadata'].pop(k, None)
sts.pop('status', None)

# Set 2 replicas
sts['spec']['replicas'] = 2

# Remove volumeClaimTemplates — switch to shared volume
sts['spec'].pop('volumeClaimTemplates', None)

# Replace jenkins-home volume with the shared RWX PVC
volumes = sts['spec']['template']['spec'].get('volumes', [])
volumes = [v for v in volumes if v.get('name') != 'jenkins-home']
volumes.append({
    'name': 'jenkins-home',
    'persistentVolumeClaim': {'claimName': 'jenkins-home-dev1-rwx'}
})
sts['spec']['template']['spec']['volumes'] = volumes

print(yaml.dump(sts, default_flow_style=False))
PYEOF
```

### 18.6 Verify both pods are Ready

```bash
kubectl get pods -n cloudbees-core | grep dev1
```

Expected:
```
dev1-0   1/1   Running   0   90s
dev1-1   1/1   Running   0   60s
```

Both pods appear behind the service endpoints:
```bash
kubectl get endpoints dev1 -n cloudbees-core -o jsonpath='{.subsets[*].addresses[*].targetRef.name}'
```

Expected: `dev1-0 dev1-1`

### 18.7 Demo — kill one pod, show zero downtime

```bash
# Trigger a build on dev1 first, then:
kubectl delete pod dev1-0 -n cloudbees-core

# Ingress immediately routes to dev1-1 — UI stays up
# StatefulSet restarts dev1-0 automatically
kubectl get pods -n cloudbees-core | grep dev1
```

**Best demo flow:** kill the pod that is NOT running the build (kill `dev1-1` while build runs on `dev1-0`). Build completes normally, audience sees zero disruption. Then show `dev1-1` coming back on its own.

### 18.8 Key resources created

| Resource | Value |
|---|---|
| EFS Access Point | `fsap-0021943b87892f67a` |
| RWX PV | `jenkins-home-dev1-rwx` (static, EFS-backed) |
| RWX PVC | `jenkins-home-dev1-rwx` (50Gi, cloudbees-core ns) |
| dev1 replicas | 2 |
| Shared JENKINS_HOME | `/jenkins-home-dev1` on `fs-04a24b9439c63781d` |

### 18.9 Limitation — no session persistence with StatefulSet

This approach (StatefulSet with 2 replicas sharing a RWX PVC) does **not** have session persistence on the HTTPRoute. Requests round-robin between replicas — a user whose browser session was established on `dev1-0` may get routed to `dev1-1` on the next click, causing UI inconsistency (blank dashboards, incorrect build state).

**Root cause:** OC only wires `sessionPersistence` (GEP-1619 Cookie-based sticky sessions) on the HTTPRoute when a controller is provisioned by OC with HA enabled via the UI. A manually-patched StatefulSet bypasses OC's provisioning logic — OC never adds the cookie.

**Correct approach:** Use OC-managed HA (Phase 19). OC provisions the controller as a **Deployment** (not StatefulSet), automatically adds `sessionPersistence` to the HTTPRoute, and manages the full lifecycle.

### 18.10 Troubleshooting

**EFS PVC stuck in `Pending` with `AccessDenied: Not authorized to perform sts:AssumeRoleWithWebIdentity`:**
The IAM role trust policy uses EKS Pod Identity (`pods.eks.amazonaws.com`) but the service account has the IRSA annotation. Update the trust policy to IRSA (step 18.1).

**EFS PVC stuck in `Pending` with `DeadlineExceeded`:**
The EFS CSI controller cannot reach the EFS API from inside the cluster (no VPC endpoint or security group blocking egress). Use static provisioning (steps 18.2–18.3) instead of dynamic.

**EKS Pod Identity agent not installed:**
Pod Identity requires the `eks-pod-identity-agent` DaemonSet on nodes. Check with `kubectl get daemonset -n kube-system | grep pod-identity`. If absent, either install the addon or switch to IRSA as done here.

---

## Phase 19 — OC-Managed HA Active-Active (mc2 — Correct Approach)

This is the production-correct way to run an HA controller. OC provisions it as a **Deployment** (not StatefulSet), automatically adds `sessionPersistence` to the HTTPRoute via `KubernetesGatewayAPIAdapter`, and manages the full lifecycle. No manual StatefulSet patching required.

### Concept: StatefulSet vs Deployment for HA

| | StatefulSet (Phase 18 — manual) | Deployment (Phase 19 — OC-managed) |
|---|---|---|
| Pod naming | `mc2-0`, `mc2-1` | `mc2-6d9bf5554b-cwm5k` (random hash) |
| Session persistence | None — requests round-robin | Cookie-based sticky sessions (GEP-1619) |
| HTTPRoute sessionPersistence | Not wired | Auto-wired by OC on provisioning |
| Lifecycle management | Manual | OC manages — reprovision/upgrade via UI |
| Init sequence | Simultaneous (no lock) | Hazelcast lock — one pod initializes first |

OC's `KubernetesGatewayAPIAdapter` logs: `"Replicated controller %s includes sessionPersistence (GEP-1619)"` when it wires the cookie. This only happens for OC-provisioned HA controllers.

### 19.1 Enable HA via OC UI

1. In OC → **Controllers** → click the controller (e.g. `mc2`)
2. Open the controller's **Configure** page
3. In the **Kubernetes** section, enable **High Availability**
4. Set **Replicas: 2**
5. Set **Storage class** to `efs-cloudbees` (must be RWX)
6. Save → OC provisions a Deployment with 2 replicas

> **CasC items.yaml:** HA **can** be declared in `items.yaml` using the `replication.config` block (see step 19.7 for the complete schema). Enable via OC UI first to validate, then capture the config and codify in items.yaml.

### 19.2 Unblock the EFS PVC (static provisioning)

OC creates a PVC named `jenkins-home-<controller>-0` using the `efs-cloudbees` StorageClass. Because dynamic provisioning is blocked (EFS CSI controller cannot reach EFS API), the PVC will be stuck in `Pending`. Fix with static provisioning.

#### Step 1 — Create EFS access point

```bash
AP=$(aws efs create-access-point \
  --file-system-id fs-04a24b9439c63781d \
  --posix-user Uid=1000,Gid=1000 \
  --root-directory "Path=/jenkins-home-mc2,CreationInfo={OwnerUid=1000,OwnerGid=1000,Permissions=700}" \
  --query "AccessPointId" --output text)
echo "Access Point: $AP"
```

**mc2 Access Point ID:** `fsap-05a91e5315b572526`

#### Step 2 — Create static PV with claimRef

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolume
metadata:
  name: jenkins-home-mc2-efs-static
spec:
  capacity:
    storage: 50Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: efs-cloudbees
  claimRef:
    namespace: cloudbees-core
    name: jenkins-home-mc2-0
  csi:
    driver: efs.csi.aws.com
    volumeHandle: "fs-04a24b9439c63781d::fsap-05a91e5315b572526"
EOF
```

#### Step 3 — Remove dynamic provisioner annotations from stuck PVC

The PVC has `volume.kubernetes.io/storage-provisioner` annotations that tell Kubernetes to use the dynamic provisioner. Remove them so the static PV can bind:

```bash
kubectl patch pvc jenkins-home-mc2-0 -n cloudbees-core --type=json -p='[
  {"op":"remove","path":"/metadata/annotations/volume.beta.kubernetes.io~1storage-provisioner"},
  {"op":"remove","path":"/metadata/annotations/volume.kubernetes.io~1storage-provisioner"}
]'
```

Verify bound:
```bash
kubectl get pv jenkins-home-mc2-efs-static
kubectl get pvc jenkins-home-mc2-0 -n cloudbees-core
```
Expected: both show `STATUS: Bound`.

### 19.3 Verify Deployment and Hazelcast startup

```bash
kubectl get pods -n cloudbees-core | grep mc2
```

Expected: two pods with random hash suffixes (Deployment format):
```
mc2-6d9bf5554b-cwm5k   1/1   Running   0   5m
mc2-6d9bf5554b-wjqpz   1/1   Running   0   5m
```

Check Hazelcast cluster formation in logs:
```bash
kubectl logs <mc2-pod> -n cloudbees-core | grep -E "ReplicationServletListener|Hazelcast|Acquired lock"
```

Key log lines confirming correct HA startup:
```
INFO  c.c.j.r.w.ReplicationServletListener#computeCBCIVersion: This replica is running 2.555.2.36756
INFO  c.c.j.r.w.ReplicationServletListener#trackVersions: Proceeding since another replica was running 2.555.2.36756
INFO  c.c.j.r.w.ReplicationServletListener#computeHazelcastVersion: This replica is running Hazelcast compatibility version 5.6-ce
INFO  c.c.j.r.w.ReplicationServletListener#contextInitialized: Acquired lock on /var/jenkins_home/.launching
INFO  c.c.j.r.w.ReplicationServletListener$1#lambda$attributeReplaced$3: Startup complete; releasing lock on /var/jenkins_home/.launching
```

One pod acquires the `.launching` lock and initializes. The second pod detects the first, waits for the lock, then completes its own init. Both form a Hazelcast cluster.

### 19.4 Verify sessionPersistence on HTTPRoute

```bash
kubectl get httproute mc2 -n cloudbees-core -o yaml | grep -A 5 sessionPersistence
```

Expected:
```yaml
sessionPersistence:
  cookieConfig:
    lifetimeType: Session
  type: Cookie
```

This confirms OC has wired sticky sessions — all requests from a given browser session go to the same replica. The UI is consistent regardless of which pod serves the request.

### 19.5 Demo — kill one replica, show zero downtime

```bash
# Delete one pod — Deployment controller immediately reschedules it
kubectl delete pod <mc2-pod-name> -n cloudbees-core

# Envoy routes all traffic to the surviving pod via session cookie
# Replacement pod starts, forms Hazelcast cluster — no data loss
kubectl get pods -n cloudbees-core | grep mc2
```

**Best demo flow:** trigger a build, then delete the pod NOT running the build. Build continues on the surviving pod. Show the deleted pod restarting, then rejoining the Hazelcast cluster.

### 19.6 Key resources — mc2 HA

| Resource | Value |
|---|---|
| EFS Access Point — mc2 | `fsap-05a91e5315b572526` |
| EFS path | `/jenkins-home-mc2` on `fs-04a24b9439c63781d` |
| Static PV | `jenkins-home-mc2-efs-static` (50Gi, RWX) |
| PVC (OC-created) | `jenkins-home-mc2-0` (cloudbees-core ns) |
| Deployment replicas | 2 |
| HTTPRoute sessionPersistence | Cookie / Session lifetime |
| Controller URL | `https://mc2.cbci-terralogic.click/` |

### 19.7 CasC items.yaml — complete HA schema

This is the exact field structure exported from OC after enabling HA via the UI. Use this in `casc-bundles/oc/items.yaml` to codify the HA controller in GitOps.

**Critical fields for HA:**
- `configuration.kubernetes.storageClassName: efs-cloudbees` — must be RWX (EFS). EBS (gp3) is RWO and will prevent the second replica from mounting.
- `configuration.kubernetes.replication.config.replicas: 2` — number of active replicas
- `configuration.kubernetes.replication.config.maxReplicas: 0` — disables HPA autoscaling (0 = off)

```yaml
- kind: managedController
  name: "mc2"
  displayName: "HA"
  description: "HA"
  properties:
    - configurationAsCode:
        # echo -n "gitops-connector:mc2" | base64  →  Z2l0b3BzLWNvbm5lY3RvcjptYzI=
        cascBundleServiceBundle: "Z2l0b3BzLWNvbm5lY3RvcjptYzI="
    - sharedHeaderLabelOptIn:
        optIn: true
    - healthReporting:
        enabled: true
    - owner:
        delay: 5
        owners: ""
    - envelopeExtension:
        allowExceptions: false
    - sharedConfigurationOptOut:
        optOut: false
  configuration:
    kubernetes:
      cpus: 1.0
      memory: 3072
      disk: 50
      domain: mc2
      clusterEndpointId: default
      storageClassName: "efs-cloudbees"      # RWX required for HA
      replication:
        config:
          replicas: 2                        # active replica count
          maxReplicas: 0                     # 0 = HPA disabled
          targetCPUUtilizationPercentage: 80
      terminationGracePeriodSeconds: 30
      fsGroup: "1000"
      startupPeriodSeconds: 10
      startupFailureThreshold: 100
      startupInitialDelaySeconds: 30
      startupTimeoutSeconds: 5
      livenessInitialDelaySeconds: 0
      livenessPeriodSeconds: 10
      livenessTimeoutSeconds: 10
      readinessInitialDelaySeconds: 0
      readinessPeriodSeconds: 10
      readinessFailureThreshold: 3
      readinessTimeoutSeconds: 5
      javaOptions: >-
        -XshowSettings:vm -XX:+AlwaysPreTouch -XX:+DisableExplicitGC
        -XX:+ParallelRefProcEnabled -XX:+UseStringDeduplication
        -XX:+AlwaysActAsServerClassMachine
        -Dhudson.slaves.NodeProvisioner.initialDelay=0
        -XX:-OmitStackTraceInFastThrow
```

> **Why earlier attempts to add HA fields to items.yaml caused OC CrashLoopBackOff:** The wrong field names were used (`replication: true`, bare `replicas: 2` at the `kubernetes` level, `storageClassName` at wrong nesting). The correct structure is nested under `replication.config`. Always export the controller config from OC UI to get the exact field names.

---

## Key Resource IDs

| Resource | ID |
|---|---|
| EKS Cluster | cbci-demo |
| AWS Account | 619071313382 |
| OIDC Provider ID | B17DA7A156550F2D0F715F519E7597DC |
| VPC | vpc-0559e72a0423f9745 |
| Private Subnet us-east-1a | subnet-02907dc5a18348caf |
| Private Subnet us-east-1b | subnet-0d6928d628c93d0e6 |
| Cluster Security Group | sg-077a700917ad444d6 |
| EFS Filesystem | fs-04a24b9439c63781d |
| Route 53 Hosted Zone | Z037909729OVYQ4AOC29X |
| Domain | cbci-terralogic.click |
| Domain Registration Op ID | a1153974-f923-4c95-96bb-2f57d53c3db4 |
| cert-manager IAM Role | arn:aws:iam::619071313382:role/CertManagerRole |
| EBS CSI IAM Role | arn:aws:iam::619071313382:role/AmazonEKS_EBS_CSI_DriverRole |
| EFS CSI IAM Role | arn:aws:iam::619071313382:role/AmazonEKS_EFS_CSI_DriverRole |
| NLB Hostname (cbci-gateway) | ab6a882b4cd3b47ae8f0a25f78ae7f6a-927347873.us-east-1.elb.amazonaws.com |
| DNS Change ID (wildcard CNAME) | /change/C0915680RJ4NQF221KDS |
| Operations Center URL | https://cjoc.cbci-terralogic.click |
| GitOps Repo | github.com/blazeupai/gitops (branch: cbci) |
| OC Bundle Path | casc-bundles/oc |
| Controller Bundle Path | casc-bundles/controller/ |
| SSH Deploy Key (local) | ~/.ssh/id_rsa_cbci_bundle_service |
| K8s Secret — OC Retriever | casc-retriever-ssh |
| K8s Secret — Bundle Service | casc-bundle-service-config |
| K8s Secret — OIDC | oidc-credentials |
| K8s Secret — GCP Registry (agents ns) | gcp-registry-dockerconfig |
| GCP Service Account — Artifact Pusher | cbci-artifact-pusher@blazeup-staging.iam.gserviceaccount.com |
| GCP Artifact Registry | us-west1-docker.pkg.dev/blazeup-staging/blazeupai |
| EFS Access Point — nx-cache (build agents) | fsap-01d05255e60b315f1 |
| K8s PV — Nx build cache | nx-cache-efs-static (10Gi, efs-cloudbees, RWX) |
| K8s PVC — Nx build cache (agents ns) | nx-cache-pvc (10Gi, efs-cloudbees, RWX — was EBS RWO) |
| EFS Access Point — dev1 HA | fsap-0021943b87892f67a |
| K8s PV — dev1 RWX JENKINS_HOME | jenkins-home-dev1-rwx (50Gi, efs-cloudbees, RWX) |
| K8s PVC — dev1 RWX JENKINS_HOME | jenkins-home-dev1-rwx (cloudbees-core ns) |
| dev1 StatefulSet replicas | 0 (scaled down — HA via OC UI on mc2 instead) |
| EFS Access Point — mc2 HA | fsap-05a91e5315b572526 |
| K8s PV — mc2 JENKINS_HOME | jenkins-home-mc2-efs-static (50Gi, efs-cloudbees, RWX) |
| K8s PVC — mc2 JENKINS_HOME (OC-created) | jenkins-home-mc2-0 (cloudbees-core ns) |
| mc2 Deployment replicas | 2 (OC-managed HA, sessionPersistence wired) |
| mc2 Controller URL | https://mc2.cbci-terralogic.click/ |
