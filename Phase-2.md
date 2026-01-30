# Phase 2: RDS Deployment, Subnet Groups, and Secure Connectivity

## Purpose of Phase 2

The goal of **Phase 2** was to deploy a **managed PostgreSQL database using Amazon RDS** in a **private network**, and then securely connect to it from internal compute.

Phase 1 solved *how traffic moves*. Phase 2 answers:

* Where does the database live?
* How does AWS manage it?
* How do applications connect to it securely?
* What are the mandatory AWS-specific abstractions?

This phase is where most people think they “know RDS” — but usually don’t.

---

## What We Were Trying to Achieve

By the end of Phase 2, we wanted:

* A PostgreSQL database **not exposed to the internet**
* The database deployed across **multiple Availability Zones**
* Access restricted to **only internal compute**
* Successful read/write operations from a private EC2

In short:

> A production-style RDS deployment

---

## High-Level Architecture (Phase 2 Scope)

```
Private EC2 (DB client)
   |
   | TCP 5432
   v
RDS PostgreSQL (Private Subnets, Multi-AZ)
```

Supporting infrastructure (from Phase 1):

* VPC
* Private subnets (multiple AZs)
* NAT Gateway (for outbound only)
* Bastion (for admin access)

---

## Core AWS Concepts Introduced in Phase 2

Before deployment, several **RDS-specific concepts** had to be understood.

### 1. RDS Is NOT an EC2

Key clarifications:

* You do NOT SSH into RDS
* You do NOT manage the OS
* You do NOT install PostgreSQL yourself

AWS manages:

* OS
* Database engine
* Patching
* Backups
* Failover

You manage:

* Schema
* Users
* Queries
* Performance tuning

---

### 2. DB Subnet Group (Critical)

A **DB Subnet Group** defines:

* Which subnets RDS is allowed to use
* Which AZs RDS can span

Requirements:

* At least **2 subnets**
* In **different Availability Zones**
* In the **same VPC** as your application

Important rule:

> RDS never accepts raw subnets — only subnet groups

This abstraction caused multiple issues later.

---

### 3. Multi-AZ Deployment

Multi-AZ provides:

* High availability
* Automatic failover

It does **not** provide:

* Read scaling
* Performance improvement

Architecture:

* One primary (read/write)
* One standby (sync replication)

Only the primary is accessible.

---

## Step-by-Step: What We Did

### Step 1: Create DB Subnet Group

We created a DB Subnet Group with:

* Private Subnet A (AZ-1)
* Private Subnet B (AZ-2)

**Why:**

* Required for Multi-AZ
* Required for private RDS

---

### Step 2: Create RDS PostgreSQL Instance

Key configuration choices:

* Engine: PostgreSQL
* Deployment: Multi-AZ
* Public access: No
* Subnet group: Custom DB Subnet Group
* Security group: Custom RDS SG
* Storage: gp3
* Encryption: Enabled

This ensured:

* No public IP
* No internet exposure
* High availability

---

### Step 3: RDS Security Group

Inbound rule:

* PostgreSQL (5432)
* Source: **Private EC2 Security Group**

Outbound:

* Default allow all

**Important Lesson:**

> Databases should allow access based on *who*, not *where*

SG-to-SG rules are identity-based and safer than CIDR rules.

---

### Step 4: Connect from Private EC2

From private EC2:

```bash
psql -h <RDS_ENDPOINT> -U postgres -d postgres -p 5432
```

Observations:

* RDS endpoint is DNS, not IP
* No SSH, only TCP
* Password prompt is silent by design

---

## Problems Faced in Phase 2

### Problem 1: “Subnet group dropdown is empty”

**What happened:**

* RDS creation showed no subnet groups

**Root Cause:**

* DB Subnet Group did not exist yet

**Fix:**

* Created DB Subnet Group explicitly

**Lesson:**

> RDS filters options silently if prerequisites are missing

---

### Problem 2: Confusion about EC2 vs RDS

**What happened:**

* Assumed PostgreSQL was running on EC2

**Root Cause:**

* EC2 mental model applied to managed service

**Fix:**

* Clarified RDS is network-access-only

**Lesson:**

> Managed services remove OS-level access entirely

---

### Problem 3: SSH and DB access confusion

**What happened:**

* Tried connecting directly from laptop

**Root Cause:**

* Misunderstanding of private networking

**Fix:**

* Used Private EC2 as DB client

**Lesson:**

> Databases are accessed from compute, not humans

---

### Problem 4: `psql` appears to hang

**What happened:**

* `psql` showed no output

**Root Cause:**

* Waiting for password input

**Fix:**

* Waited and typed password

**Lesson:**

> Unix tools often fail silently by design

---

## Verification Steps (Proof of Correctness)

Inside `psql`:

```sql
CREATE TABLE test (
  id SERIAL PRIMARY KEY,
  name TEXT
);

INSERT INTO test (name) VALUES ('alpha'), ('beta');

SELECT * FROM test;
```

Result:

* Rows returned successfully

This confirmed:

* Network routing works
* SGs are correct
* Authentication works
* RDS is reachable

---

## What Phase 2 Taught

By the end of this phase, we clearly understood:

* How RDS differs from EC2-hosted databases
* Why DB Subnet Groups are mandatory
* How Multi-AZ actually works
* How to securely connect to RDS
* Why private databases require internal clients

---

## Why Phase 2 Is Critical

Most production outages involving RDS happen because of:

* Wrong subnet group
* Wrong security group
* Wrong assumptions during restore or migration

Phase 2 eliminated those gaps.

---

## End of Phase 2

Next:
**Phase 3 – Snapshots, Restore, Failure Scenarios, and Debugging in Real Systems**
