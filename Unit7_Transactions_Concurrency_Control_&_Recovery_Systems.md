# Unit VII – Transactions, Concurrency Control and Recovery Systems

## What is a Transaction

A transaction is a logical unit of work with multiple database operations that must execute as a whole – all succeed or none take effect.

**Example:** Money transfer from A to B requires debit A and credit B. If either fails, both roll back.

---

## 7.1 Simple Transaction Models

Transactions are short, independent, and execute sequentially.

**Characteristics:** Atomic unit, no concurrency, on failure restart from beginning.

**Limitations:** Poor performance in multi-user environments, not suitable for modern databases.

---

## 7.2 ACID Properties

| Property | Meaning | How Achieved |
|----------|---------|---------------|
| Atomicity | All or nothing | Logs with before images for undo |
| Consistency | Integrity maintained | Constraints, triggers |
| Isolation | Concurrent transactions appear serial | Locks, timestamps, MVCC |
| Durability | Committed changes persist after crash | Write to stable storage before commit |

---

## 7.3 Transaction Isolation Levels

### Problems to Prevent

| Problem | Description |
|---------|-------------|
| Dirty Read | Read uncommitted data that may roll back |
| Non-repeatable Read | Same query returns different results |
| Phantom Read | New rows appear/disappear between reads |

### Isolation Levels (Weakest to Strongest)

| Level | Dirty Read | Non-repeatable | Phantom | Performance |
|-------|------------|----------------|---------|-------------|
| READ UNCOMMITTED | ✓ | ✓ | ✓ | Fastest |
| READ COMMITTED | ✗ | ✓ | ✓ | Fast |
| REPEATABLE READ | ✗ | ✗ | ✓ | Moderate |
| SERIALIZABLE | ✗ | ✗ | ✗ | Slowest |

> **Default in most DBMS:** READ COMMITTED

---

## 7.4 Serializability

A schedule is **serializable** if its effect equals some serial execution of transactions.

**Conflict rules:** Two operations conflict if on same data and at least one is write.

**Checking method:** Build precedence graph (nodes = transactions, edges = conflicts). No cycles = conflict serializable.

**Why it matters:** Guarantees database consistency with concurrent transactions.

---

## 7.5 Lock-Based Protocols

### Lock Types

| Lock | Operation | Compatibility |
|------|-----------|---------------|
| Shared (S) | Read only | Multiple S locks compatible |
| Exclusive (X) | Write | Only one X lock, no S with X |

### Two-Phase Locking (2PL)

- **Phase 1 (Growing):** Acquire locks, cannot release
- **Phase 2 (Shrinking):** Release locks, cannot acquire

**Strict 2PL:** Hold all exclusive locks until commit → prevents cascading rollbacks

---

## 7.6 Deadlock Handling

**Deadlock:** T1 holds A waiting for B, T2 holds B waiting for A

### Prevention (ensure deadlocks impossible)

| Scheme | Rule |
|--------|------|
| Wait-Die | Older waits for younger; younger dies (aborts) |
| Wound-Wait | Older wounds (aborts) younger; younger waits for older |

### Detection + Recovery

**Wait-for graph:** Node = transaction, edge T1→T2 means T1 waits for T2. Cycle = deadlock.

**Recovery:** Choose victim (youngest, least work, fewest locks) → abort → rollback → restart

---

## 7.7 Concurrency Control Mechanisms

| Mechanism | How It Works | Deadlocks | Best For |
|-----------|--------------|-----------|----------|
| Lock-based (2PL) | Acquire locks before access | Yes | General purpose |
| Timestamp | Older transactions priority | No | Low conflict |
| Optimistic | Validate before commit | No | Very low conflict |
| MVCC | Multiple versions (readers never block writers) | Rare | Read-heavy workloads |

> **MVCC used by:** PostgreSQL, Oracle, MySQL InnoDB

---

## 7.8 Recovery Algorithms

### Log Records (Write-Ahead Logging)

```
<START T>, <COMMIT T>, <ABORT T>
<UPDATE T, X, old_value, new_value>
```


### Recovery Protocols

| Protocol | Undo | Redo | Description |
|----------|------|------|-------------|
| Deferred Update | No | Yes | Updates only at commit |
| Immediate Update | Yes | Yes | Updates before commit possible |
| Shadow Paging | No | No | Two page tables, no log needed |

### ARIES (Industry Standard – DB2, SQL Server)

**Three phases:**

1. **Analysis** – Find active transactions and dirty pages
2. **Redo** – Forward scan, redo all updates
3. **Undo** – Backward scan, undo uncommitted transactions

**Checkpoint:** Periodic snapshot reducing recovery time

---

## 7.10 Remote Backup Systems

Geographically separate copy for disaster recovery (fire, flood, hardware failure).

### Backup Types

| Type | Failover Time | Data Loss |
|------|---------------|-----------|
| Cold standby | Hours | None |
| Warm standby | Minutes | Small |
| Hot standby | Seconds | Minimal |

### Log Shipping

| Method | Durability | Speed |
|--------|------------|-------|
| Synchronous | No data loss | Slower |
| Asynchronous | Possible loss | Faster |

### Key Metrics

| Metric | Meaning |
|--------|---------|
| **RTO** (Recovery Time Objective) | How long until available |
| **RPO** (Recovery Point Objective) | How much data can be lost |

---

## Summary Table

| Concept | Key Point |
|---------|-----------|
| Transaction | All-or-nothing unit of work |
| ACID | Atomicity, Consistency, Isolation, Durability |
| Isolation Levels | READ UNCOMMITTED → READ COMMITTED → REPEATABLE READ → SERIALIZABLE |
| Serializability | Concurrent execution equals some serial order |
| 2PL | Two-phase locking (growing, then shrinking) |
| Deadlock | Circular wait; prevent or detect+recover |
| MVCC | Multiple versions for read-heavy workloads |
| WAL | Log before write to disk |
| ARIES | Analysis → Redo → Undo recovery |
| RTO/RPO | Recovery time and data loss objectives |
