# Phase 3: Snapshots, Restore, Failure Scenarios, and Debugging

## Purpose of Phase 3

Phase 3 focuses on **what happens after a database already exists**.

Most engineers can create an RDS instance.
Far fewer understand:

* what backups really contain
* what *is not* backed up
* why restores often fail in production
* how to debug database connectivity issues systematically

This phase intentionally broke a working system and then **recovered it correctly**.

---

## What We Were Trying to Achieve

By the end of Phase 3, we wanted to:

* Take a snapshot of a live RDS database
* Delete the database instance
* Restore it from snapshot
* Reconnect successfully
* Verify that **data survived**
* Understand **why restore-time failures happen**

In short:

> Prove data durability and learn restore-time pitfalls

---

## Important Concept: What an RDS Snapshot Is

### What a snapshot **contains**

An RDS snapshot stores:

* Database data (tables, rows, indexes)
* Transaction state
* Internal storage metadata

### What a snapshot **does NOT contain**

An RDS snapshot does **not** store:

* VPC selection
* Subnet group
* Security groups
* Route tables
* Internet/NAT configuration

**Critical rule:**

> Snapshots store **data only**, not networking

This rule explains most failures in this phase.

---

## Step-by-Step: What We Did

### Step 1: Create Test Data

Before snapshotting, we intentionally created data:

```sql
CREATE TABLE test (
  id SERIAL PRIMARY KEY,
  name TEXT
);

INSERT INTO test (name) VALUES ('alpha'), ('beta');
```

This gave us a clear validation target after restore.

---

### Step 2: Take Manual Snapshot

Actions performed:

* RDS → Databases → Actions → Take snapshot
* Waited until snapshot status = Available

**Why manual snapshot:**

* Controlled timing
* Explicit restore source

---

### Step 3: Delete the Database Instance

Deletion choices:

* Final snapshot: enabled
* Instance fully removed

This simulated:

* Accidental deletion
* Planned teardown
* Disaster recovery scenario

---

### Step 4: Restore from Snapshot (First Attempt)

This is where the **main failure occurred**.

During restore:

* Default options were accepted
* Networking was not reviewed carefully

Result:

* Restore succeeded
* Database became **unreachable**

---

## Major Failure Faced in Phase 3

### Symptom

From private EC2:

```bash
psql -h <endpoint> -U postgres -d postgres -p 5432
```

Result:

```
Connection timed out
```

DNS resolved correctly, but TCP connection failed.

---

### Root Cause

The restored database was placed into:

* Default DB subnet group
* Default security group

This happened because:

* No custom DB Subnet Group was selectable
* AWS silently fell back to defaults

The restored RDS ended up:

* In a configuration that **did not allow traffic from private EC2**

---

## Why AWS Allowed This

AWS behavior:

* Snapshot restore does not validate application reachability
* AWS assumes the user knows networking requirements

AWS optimizes for:

* Flexibility
* Speed

Not for:

* Safety
* Opinionated defaults

---

## The Fix (Correct Restore Process)

### Step 1: Create DB Subnet Group (If Missing)

Requirements:

* Same VPC as EC2
* Two private subnets
* Different AZs

Without this, RDS limits restore options.

---

### Step 2: Restore Snapshot Again (Correctly)

Explicit selections made:

* VPC: custom VPC
* DB Subnet Group: custom group
* Public access: No
* Security Group: custom RDS SG

Nothing left as default.

---

### Step 3: Reconnect and Verify

From private EC2:

```bash
psql -h <new-endpoint> -U postgres -d postgres -p 5432
```

Inside `psql`:

```sql
SELECT * FROM test;
```

Result:

* Data present
* Restore successful

---

## Debugging Methodology Learned

This phase reinforced a **systematic debugging approach**.

### 1. Classify the failure

* DNS resolves → routing problem
* Immediate rejection → auth issue
* Timeout → network path blocked

---

### 2. Check layers in order

1. DNS resolution
2. Route tables
3. Security Groups
4. Subnet groups
5. Service state

Skipping layers leads to confusion.

---

### 3. Never trust defaults

Defaults are:

* Generic
* Insecure
* Often incompatible with custom VPCs

Always select explicitly.

---

## Real-World Failure Scenarios This Phase Maps To

* Restored DB after incident but app cannot connect
* DR drills failing at networking layer
* Migration to new VPC breaking connectivity
* “Database is up but app is down” situations

These are **common production incidents**.

---

## Key Lessons from Phase 3

1. Snapshots ≠ infrastructure
2. Restore is a **deployment event**, not a data operation
3. DB Subnet Groups are gating controls
4. AWS hides invalid options instead of warning
5. Connectivity issues are almost always networking-related

---

## Final Outcome of the Entire Journey

By the end of Phase 3, you:

* Built a secure VPC
* Deployed RDS correctly
* Backed it up
* Destroyed it
* Restored it
* Debugged restore failures
* Verified data integrity

This is **end-to-end ownership**.

---

## Why This Documentation Matters

This is not tutorial documentation.
It captures:

* real mistakes
* real debugging
* real AWS behavior

Someone reading this later will:

* avoid the same traps
* debug faster
* understand AWS intent

---

## End of Phase 3

