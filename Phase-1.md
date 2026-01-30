# Phase 1: VPC, Subnets, and Access Foundations

## Purpose of Phase 1

The goal of **Phase 1** was to build a *correct networking foundation* for running a database in AWS. Before touching RDS itself, we needed to understand **where resources live**, **how traffic flows**, and **why private resources behave the way they do**.

This phase intentionally focused on **VPC fundamentals**, because almost every issue later came from gaps here.

If this phase is wrong, *nothing above it works reliably*.

---

## What We Were Trying to Achieve

By the end of Phase 1, the system should satisfy these conditions:

* A database **must not** be exposed to the internet
* Administrative access **must still be possible**
* Internal AWS resources **must communicate privately**
* Outbound internet access should exist **only where required**

In short:

> Secure access without public exposure

---

## Initial Mental Model (Before Phase 1)

At the beginning, the understanding was roughly:

* “Private subnet means more secure”
* “If I create EC2 or RDS in a subnet, AWS will handle access”
* “Security Groups control everything”

These assumptions are **partially true**, but incomplete.

Phase 1 corrected these assumptions.

---

## Architecture We Built in Phase 1

### Final Architecture (Phase 1 Scope)

```
Internet
   |
   v
Bastion EC2 (Public Subnet)
   |
   v
Private EC2 (Private Subnet)
```

At this stage:

* No RDS yet
* Focus purely on **networking + access**

---

## Components Created

### 1. VPC

* A custom VPC was created
* CIDR block defined (example: 10.0.0.0/16)

**Why:**

* Isolation from AWS defaults
* Full control over routing and subnets

---

### 2. Subnets

We created:

* **Two private subnets** (different AZs)
* **One public subnet** (added later)

Important realization:

> Subnets are NOT public or private by name. They are defined by **route tables**.

This was a key learning.

---

### 3. Internet Gateway (IGW)

* Created and attached to the VPC

**Why:**

* Required for any resource to talk to the internet
* Without IGW, a subnet can never be public

---

### 4. Route Tables

This is where most confusion happened.

#### Public Route Table

```
VPC CIDR  -> local
0.0.0.0/0 -> Internet Gateway
```

Associated with:

* Public subnet only

#### Private Route Table (initially missing)

Initially, private subnets were using the **main route table**, which only had:

```
VPC CIDR -> local
```

This meant:

* Internal communication worked
* Internet access did NOT

---

### 5. Bastion Host (Public EC2)

A bastion EC2 instance was launched in the **public subnet**.

Characteristics:

* Has a public IP
* SSH allowed only from user’s IP

**Purpose:**

* Act as a controlled entry point into the VPC
* No direct internet access to private resources

---

### 6. Private EC2 Instance

A second EC2 instance was launched in a **private subnet**.

Characteristics:

* No public IP
* Not reachable from the internet

**Purpose:**

* Represent internal compute (like ECS/EKS later)
* Used as a client to access RDS later

---

## Security Groups (Critical Learning)

### Bastion Security Group

Inbound:

* SSH (22) from *user public IP*

Outbound:

* Allow all

---

### Private EC2 Security Group

Inbound:

* SSH (22) **from Bastion Security Group** (NOT CIDR)

Outbound:

* Allow all

**Important Lesson:**

> Security Groups can reference other Security Groups

This enables:

* Identity-based access
* No hardcoded IPs

---

## Major Problems Faced in Phase 1

### Problem 1: “Why can’t I SSH into private EC2 directly?”

**What happened:**

* Tried to SSH from laptop → private EC2
* Connection failed

**Root Cause:**

* Private subnet has no route to Internet Gateway

**Fix:**

* Introduced a bastion host

**Lesson:**

> Private subnet = no inbound internet routing

---

### Problem 2: SSH hanging (no error, no prompt)

**What happened:**

* SSH from bastion → private EC2 just hung

**Root Cause:**

* Private EC2 SG had SSH rule with CIDR
* AWS does not allow converting CIDR rules into SG-reference rules

**Fix:**

* Delete inbound SSH rule
* Recreate rule with **Bastion SG as source**

**Lesson:**

> Hanging SSH = network blocked, not auth failure

---

### Problem 3: No outbound internet from private EC2

**What happened:**

* Package installs timed out
* Errors while accessing AWS repositories

**Root Cause:**

* Private subnets were using main route table
* No NAT Gateway

**Fix:**

* Created NAT Gateway in public subnet
* Created private route table:

```
0.0.0.0/0 -> NAT Gateway
```

* Associated it with both private subnets

**Lesson:**

> NAT is required for outbound internet from private subnets

---

## Key Conceptual Gaps That Were Fixed

### Misconception 1

> “Security Groups control everything”

**Reality:**

* Route tables decide *if traffic can move*
* Security Groups decide *if traffic is allowed*

Both must be correct.

---

### Misconception 2

> “Private subnet means completely isolated”

**Reality:**

* Private means *no direct internet access*
* Internal VPC communication still works

---

### Misconception 3

> “AWS will auto-handle networking”

**Reality:**

* AWS gives primitives
* Architecture decisions are yours

---

## Outcome of Phase 1

By the end of Phase 1:

* Bastion → Private EC2 SSH worked
* Private EC2 had outbound internet via NAT
* Clear understanding of:

  * IGW vs NAT
  * Public vs private subnets
  * Route tables vs Security Groups

This foundation made **Phase 2 (RDS deployment)** possible.

---

## Why Phase 1 Matters

Every real AWS production system:

* Uses private subnets
* Uses bastions or SSM
* Uses NAT for outbound
* Fails badly if routing is wrong

This phase converts theoretical knowledge into **operational understanding**.

---

## End of Phase 1

Next:
**Phase 2 – Deploying RDS in Private Subnets and Securing Access**
