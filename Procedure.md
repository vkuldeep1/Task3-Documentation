## Database Implementation – Mental Checklist (From Scratch)

### 1. Networking (foundation)

* Create **VPC**
* Create **2 private subnets** (different AZs)
* Create **1 public subnet**
* Attach **Internet Gateway**
* Create **public route table** → IGW
* Associate **public subnet**
* Create **private route table** → NAT Gateway
* Associate **both private subnets**

👉 *(You already had this right)*

---

### 2. Outbound access

* Allocate **Elastic IP**
* Create **NAT Gateway** in public subnet
* Update private route table

👉 *(You remembered NAT, good)*

---

### 3. Security boundaries (often missed)

* Create **Bastion SG**

  * SSH from your IP
* Create **Private EC2 SG**

  * SSH from Bastion SG
* Create **RDS SG**

  * DB port from **Private EC2 SG**

👉 **Key point:** SG → SG, not CIDR

---

### 4. Compute (client, not database)

* Launch **Bastion EC2** (public subnet, public IP)
* Launch **Private EC2** (private subnet, no public IP)

👉 EC2 is just a **client**, nothing more

---

### 5. Database prerequisites (you mentioned this, but here’s the exact framing)

* Create **DB Subnet Group**

  * Uses **both private subnets**
  * Different AZs

👉 This is **for availability**, not scaling

---

### 6. RDS creation (people skip options here)

* Engine (Postgres)
* **Multi-AZ enabled**
* Subnet group = custom DB subnet group
* Public access = **No**
* Security group = custom RDS SG
* Encryption enabled
* Backup retention > 0

👉 If any of these are defaulted blindly, problems appear later

---

### 7. Connectivity test (mandatory)

* SSH → Bastion
* SSH → Private EC2
* Install DB client
* Connect using **RDS endpoint**
* Create + read test data

👉 Don’t trust “Available” status without testing

---

### 8. Backup & recovery (often skipped, but critical)

* Take **manual snapshot**
* Delete DB
* Restore snapshot
* **Explicitly select**:

  * VPC
  * DB subnet group
  * RDS SG
* Reconnect
* Verify data exists

👉 Snapshots ≠ networking (this is the big lesson)

---
