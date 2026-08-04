# LAB 1 REPORT: Cloud Account Security, Identity & Access Management
**Identity Governance and Least Privilege — LocalStack IAM & Kubernetes RBAC**

---


| Field | Details |
| :--- | :--- |
| **Course** | **IKB42603 Cloud Computing Security Essentials** |
| **Institution** | Universiti Kuala Lumpur Malaysian Institute of Information Technology (UniKL MIIT) |
| **Instructor** | Prof. Dr. Shahrulniza Musa |
| **Student Name** | Muhammad Danish Bin Mohd Daud 
| **Student ID** | 52215124152 |
| **Lab** | Lab 1 |
| **Environment** | LocalStack (AWS IAM Emulator) & `kind` (Kubernetes-in-Docker) on Kali Linux |
| **Submission Date** | August 2026 |

---

## Course & Assessment Mapping

| Item | Mapping |
| :--- | :--- |
| **Course Learning Outcome** | **CLO2** — Construct secure cloud operations that safeguard data integrity |
| **Lecture Topics** | Weeks 1–2 (Fundamentals, Security Architecture) · Weeks 5 & 7 (Access Control, Identity) |
| **Value / Skill Clusters** | **VBE3** (Integrity) · **SC8** (Integrated Problem-Solving) |
| **Assessment Structure** | Lab Report (Screenshots + CLI Output + Short-Answer Deliverables) |

---

## Session A (Week 1) — Cloud Identity with LocalStack

### One-Time Environment Setup

The lab environment utilizes Docker Desktop to host LocalStack (an AWS API emulator) locally. The AWS CLI v2 is pointed to LocalStack's endpoint (`http://localhost:4566`) using dummy credentials.

#### Executed Setup Commands:
```bash
# 1. Confirm Docker is installed and running
docker --version

# 2. Start LocalStack in container
docker run -d --name localstack -p 4566:4566 localstack/localstack

# 3. Health check
curl http://localhost:4566/_localstack/health

# 4. Configure dummy AWS credentials
aws configure set aws_access_key_id test
aws configure set aws_secret_access_key test
aws configure set region us-east-1

# 5. Verify operating identity against LocalStack endpoint
aws --endpoint-url=http://localhost:4566 sts get-caller-identity
```

#### STS Caller Identity CLI Output:
```json
{
    "UserId": "AKIAIOSFODNN7EXAMPLE",
    "Account": "000000000000",
    "Arn": "arn:aws:iam::000000000000:root"
}
```

![alt text](image.png)
*Figure A.1: Docker start and LocalStack health confirmation.*

![alt text](image-1.png)
*Figure A.2: Initial AWS CLI configuration and `sts get-caller-identity` verification showing Root identity.*

---

### Task 1 — Map the Cloud Identity Landscape

| Concept | AWS Term | Purpose (Completed in Own Words) |
| :--- | :--- | :--- |
| **All-powerful owner** | **Root user** | The initial top-level identity created upon AWS account setup. Possesses unrestricted administrative capabilities across all services, data, and billing. It bypasses standard policy restrictions and must be secured immediately. |
| **Human/app identity** | **IAM User** | A persistent identity created within AWS to represent a specific person, team, or application that requires authenticated interaction with AWS resources using long-term credentials. |
| **Permission bundle** | **IAM Policy** | A structured JSON document defining explicit permission statements (Allow/Deny rules) for specific actions and resources, acting as the authorization contract. |
| **Collection of users** | **IAM Group** | A logical container for multiple IAM users that enables administrative scalability by allowing policies to be attached once and inherited by all group members. |
| **Temporary identity** | **IAM Role** | An identity with defined permissions that is not bound to permanent credentials, but assumed temporarily by trusted identities or services for time-limited operations. |

---

### Task 2 — Create a Least-Privilege Admin (Stop Using Root)

To eliminate daily operation risks associated with the AWS root user, a dedicated `Admins` group was created with `AdministratorAccess` policy attached, and an individual admin user (`CloudAdmin_itsdazen`) was added to the group.

#### Executed Commands:
```bash
EP='--endpoint-url=http://localhost:4566'

# 2.1 Create group and attach AdministratorAccess policy
aws $EP iam create-group --group-name Admins
aws $EP iam attach-group-policy --group-name Admins \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

# 2.2 Create personal admin user
aws $EP iam create-user --user-name CloudAdmin_itsdazen

# 2.3 Put user into the group
aws $EP iam add-user-to-group --group-name Admins \
  --user-name CloudAdmin_itsdazen

# 2.4 Verify group membership
aws $EP iam get-group --group-name Admins
```

![alt text](image-2.png)
*Figure A.3: Creating `Admins` group and attaching `AdministratorAccess`.*

![alt text](image-4.png)
*Figure A.4: Creating personal admin user `CloudAdmin_itsdazen`.*

![alt text](image-5.png)
*Figure A.5: Adding user `CloudAdmin_itsdazen` to `Admins` group.*

![alt text](image-6.png)
*Figure A.6: Group membership verification for `Admins`.*

#### Group Membership JSON Verification (`Task 2.4`):
```json
{
    "Users": [
        {
            "Path": "/",
            "UserName": "CloudAdmin_itsdazen",
            "UserId": "ikjtv85pwmxaafna7gm",
            "Arn": "arn:aws:iam::000000000000:user/CloudAdmin_itsdazen",
            "CreateDate": "2026-08-04T22:21:02.427844+00:00"
        }
    ],
    "Group": {
        "Path": "/",
        "GroupName": "Admins",
        "GroupId": "xd8259hp4q1oujiqt0v6",
        "Arn": "arn:aws:iam::000000000000:group/Admins",
        "CreateDate": "2026-08-04T22:20:02.683569+00:00"
    }
}
```

> **Security Tip:** Attaching policies to groups rather than users ensures scalable permission management and auditability. Updating group policies propagates changes to all members instantly.

---

### Task 3 — Enforce Least Privilege with a Scoped Policy

A restricted user (`Analyst_itsdazen`) was provisioned and attached with only `AmazonS3ReadOnlyAccess` to demonstrate fine-grained authorization boundaries.

#### Executed Commands:
```bash
# 3.1 Create read-only user
aws $EP iam create-user --user-name Analyst_itsdazen

# 3.2 Attach scoped read-only policy
aws $EP iam attach-user-policy --user-name Analyst_itsdazen \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# 3.3 List attached user policies
aws $EP iam list-attached-user-policies --user-name Analyst_itsdazen
```

![alt text](image-7.png)
*Figure A.7: Creating `Analyst_itsdazen` user.*

![alt text](image-8.png)
*Figure A.8: Attaching `AmazonS3ReadOnlyAccess` policy.*

![alt text](image-9.png)
*Figure A.9: Listing attached policies for `Analyst_itsdazen`.*

#### Attached Policy JSON Output (`Task 3.3`):
```json
{
    "AttachedPolicies": [
        {
            "PolicyName": "AmazonS3ReadOnlyAccess",
            "PolicyArn": "arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess"
        }
    ]
}
```

#### Blast-Radius Reduction Analysis:
If the `Analyst_itsdazen` account credentials were to be stolen or compromised by an adversary, the potential damage is strictly confined by `AmazonS3ReadOnlyAccess`. The attacker can only read existing S3 storage buckets. They cannot modify or delete S3 data, launch EC2 instances, tamper with IAM configurations, or disrupt other cloud infrastructure. Enforcing least privilege minimizes the **blast radius** of credential leaks.

---

### Task 4 — Credential Hygiene & Access Keys

Programmatic access key management requires proactive key lifecycle maintenance and rotation.

#### Executed Commands:
```bash
# 4.1 Create access key
aws $EP iam create-access-key --user-name Analyst_itsdazen

# 4.2 List access keys
aws $EP iam list-access-keys --user-name Analyst_itsdazen

# 4.3 Rotate / Deactivate old access key
aws $EP iam update-access-key --user-name Analyst_itsdazen \
  --access-key-id <PASTE_KEY_ID> --status Inactive
```

![alt text](image-10.png)
*Figure A.10: Creating access key for `Analyst_itsdazen`.*

![alt text](image-11.png)
*Figure A.11: Listing access keys for `Analyst_itsdazen`.*

![alt text](image-12.png)
*Figure A.12: Deactivating access key (`status Inactive`).*

> **Caution:** Long-lived static credentials present significant security risks if committed to version control repositories. Utilizing short-lived IAM roles or enforcing access key rotation reduces lifetime exposure.

---

## Session B (Week 2) — Enforced Access Control with Kubernetes RBAC

### Setup — Create a Local Kubernetes Cluster

A Kubernetes-in-Docker (`kind`) cluster named `ccse-lab1` was initialized.

#### Executed Commands:
```bash
kind create cluster --name ccse-lab1
kubectl cluster-info --context kind-ccse-lab1
kubectl get nodes
```

![alt text](image-13.png)
*Figure B.1: Creating and verifying `kind` cluster `ccse-lab1`.*

---

### Task 5 — Separate Environments with Namespaces

Namespaces establish logical boundaries for multi-tenant environment isolation.

#### Executed Commands:
```bash
kubectl create namespace dev
kubectl create namespace prod
kubectl get namespaces
```

![alt text](image-14.png)
*Figure B.2: Creating `dev` and `prod` namespaces.*

---

### Task 6 — Define a Role and Bind It (Least Privilege)

A service account was bound to a scoped Role permitting read-only access (`get`, `list`, `watch`) to pods strictly inside the `dev` namespace.

#### Executed Commands:
```bash
# 6.1 Create service account
kubectl create serviceaccount dev-user -n dev

# 6.2 Create Role for pod reading in dev
kubectl create role pod-reader -n dev \
  --verb=get,list,watch --resource=pods

# 6.3 Bind Role to service account
kubectl create rolebinding dev-user-binding -n dev \
  --role=pod-reader --serviceaccount=dev:dev-user
```

![alt text](image-15.png)
*Figure B.3: Provisioning ServiceAccount, Role, and RoleBinding in `dev`.*

---

### Task 7 — Test That Access Control Works

The authorization boundary was validated using `kubectl auth can-i`.

#### Executed Commands:
```bash
SA=system:serviceaccount:dev:dev-user

# Test 1: Should be YES (reading pods in dev allowed)
kubectl auth can-i list pods -n dev --as=$SA

# Test 2: Should be NO (deleting pods in dev not granted)
kubectl auth can-i delete pods -n dev --as=$SA

# Test 3: Should be NO (role does not extend to prod)
kubectl auth can-i list pods -n prod --as=$SA
```

![alt text](image-16.png)
*Figure B.4: Authorization testing results (`yes` / `no` / `no`).*

#### Summary of `can-i` Verification Results:

| Target Action & Scope | Expected | CLI Output | Result |
| :--- | :--- | :--- | :--- |
| `list pods -n dev` | **YES** | `yes` | **PASSED** |
| `delete pods -n dev` | **NO** | `no` | **PASSED** |
| `list pods -n prod` | **NO** | `no` | **PASSED** |

#### Authentication vs. Authorization Security Analysis:
- **Authentication (AuthN):** In all three `can-i` checks, the Kubernetes API server successfully authenticated the identity as `system:serviceaccount:dev:dev-user`.
- **Authorization (AuthZ):**
  1. `list pods -n dev`: AuthN succeeded, AuthZ checked `dev-user-binding` -> `pod-reader` in `dev` and permitted `list pods` (**YES**).
  2. `delete pods -n dev`: AuthN succeeded, but AuthZ denied the action because `delete` verb is omitted from `pod-reader` (**NO**).
  3. `list pods -n prod`: AuthN succeeded, but AuthZ denied access because `pod-reader` and `dev-user-binding` are scoped exclusively to `dev` (**NO**).

---

## Deliverables & Assessment

### 1. Required Screenshot Showcase

| Deliverable Description | Verification Reference | Screenshot Link |
| :--- | :--- | :--- |
| **Output of `sts get-caller-identity`** | Shows operating identity (`arn:aws:iam::000000000000:root`) | ![alt text](image-19.png) |
| **Output of `get-group Admins`** | Shows `CloudAdmin_itsdazen` as group member | ![alt text](image-20.png) |
| **Output of `list-attached-user-policies`** | Shows `Analyst_itsdazen` with `AmazonS3ReadOnlyAccess` | ![alt text](image-21.png) |
| **Three `kubectl auth can-i` results** | Confirms RBAC boundaries (`yes` / `no` / `no`) | ![alt text](image-22.png) |

---

### 2. Short-Answer Questions

#### Q1. Why is attaching policies to groups better than attaching them directly to users?
> **Answer:** Attaching policies to IAM Groups rather than individual users adheres to the **Role-Based Access Control (RBAC)** paradigm, offering key security and management benefits:
> 1. **Administrative Efficiency & Scalability:** When permissions need adjustment for a specific job function, updating a single group policy automatically updates permissions for all member users. Attaching policies directly to individual users leads to configuration drift, permission creep, and maintenance overhead.
> 2. **Least Privilege Consistency:** Group management ensures all users assigned to a role maintain consistent baseline privileges, preventing unauthorized access when onboarding or offboarding personnel.

#### Q2. What is the difference between an IAM User and an IAM Role?
> **Answer:**
> - **IAM User:** A persistent identity tied to a specific physical user or long-running service within an AWS account. It possesses permanent authentication credentials (a console password or static API access key pairs).
> - **IAM Role:** An identity with permissions that is **not** associated with permanent credentials or a single user. Instead, trusted entities (e.g., EC2 instances, AWS Lambda functions, or federated identities) temporarily *assume* the role via AWS Security Token Service (STS) to acquire short-lived, self-expiring security credentials.

#### Q3. Explain least privilege using the Analyst account, and how it reduces blast radius if compromised.
> **Answer:** The principle of least privilege states that an identity must be granted only the absolute minimum permissions required to perform its function.
> In Task 3, `Analyst_itsdazen` was granted strictly `AmazonS3ReadOnlyAccess`. If this account's credentials are stolen:
> - The attacker can only view/read S3 objects.
> - The attacker **cannot** delete data, modify S3 buckets, alter IAM policies, launch expensive infrastructure, or elevate privileges.
> Consequently, limiting permissions restricts damage exclusively to reading S3 content, minimizing the overall **blast radius** of the security incident.

#### Q4. In Kubernetes, what is the difference between a Role and a RoleBinding?
> **Answer:**
> - **Role:** A namespaced Kubernetes RBAC object that defines permission rules—specifying allowed API groups, resources (e.g., `pods`, `services`), and actions/verbs (e.g., `get`, `list`, `watch`, `create`). A `Role` defines *what* actions can be taken.
> - **RoleBinding:** A namespaced Kubernetes RBAC object that attaches (binds) a defined `Role` to one or more subjects (e.g., `ServiceAccount`, `User`, `Group`). A `RoleBinding` grants *who* is allowed to perform the actions defined in the `Role`.

#### Q5. Why did the developer service account fail to access prod, and which security principle does that demonstrate?
> **Answer:** The service account `dev-user` failed to access `prod` because Kubernetes RBAC roles and rolebindings are **namespaced by default**. The `dev-user-binding` and `pod-reader` Role exist exclusively inside the `dev` namespace (`-n dev`). When `kubectl auth can-i list pods -n prod --as=$SA` was called, the API server evaluated authorization in `prod` and found no binding granting `dev-user` rights in that namespace.
> This demonstrates the security principle of **Multi-Tenancy Environment Isolation** and **Defense-in-Depth**, ensuring that compromised or scoped credentials in a non-production environment cannot cross perimeter boundaries into production environments.

---

### 3. Verification Command Output

#### Command Executed:
```bash
kubectl get rolebinding dev-user-binding -n dev -o yaml
```

#### Complete YAML Manifest Output:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  creationTimestamp: "2026-08-04T22:36:00Z"
  name: dev-user-binding
  namespace: dev
  resourceVersion: "858"
  uid: 97c99c9f-414e-4b10-83bb-abdd66b54e2b
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
subjects:
- kind: ServiceAccount
  name: dev-user
  namespace: dev
```

![alt text](image-17.png)
*Figure 3.1: YAML manifest output of `dev-user-binding`.*

---

### 4. Security Best-Practices Checklist

- [x] **Root user is not used for daily tasks** (a dedicated admin identity `CloudAdmin_itsdazen` exists).
- [x] **Permissions are granted via groups/roles**, not directly to individual users (`Admins` group used).
- [x] **At least one least-privilege (read-only) identity was created and tested** (`Analyst_itsdazen` with `AmazonS3ReadOnlyAccess`).
- [x] **Access keys were listed and a rotation (deactivate) was demonstrated** (`status Inactive`).
- [x] **Kubernetes RBAC blocks an unauthorised action** (delete pods blocked; cross-namespace `prod` access blocked).

---

### 5. Cleanup & Teardown Verification

#### Executed Commands:
```bash
# Remove Kubernetes cluster
kind delete cluster --name ccse-lab1

# Stop and remove LocalStack container
docker stop localstack && docker rm localstack
```

![alt text](image-18.png)

*Figure 5.1: Clean removal of `kind` cluster `ccse-lab1` and LocalStack Docker container.*

---

## References

1. Prof. Dr. Shahrulniza Musa, *IKB42603 Cloud Computing Security Essentials*, Lab 1 Manual, UniKL MIIT.
2. LocalStack Documentation — *AWS Services Emulation*, https://docs.localstack.cloud/
3. Kubernetes Documentation — *Using RBAC Authorization*, https://kubernetes.io/docs/reference/access-authn-authz/rbac/
4. Cloud Security Alliance (CSA), *Security Guidance for Critical Areas of Focus in Cloud Computing v5*, Domain 03: Identity, Entitlement, and Access Management.
