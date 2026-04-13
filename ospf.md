# OSPF Complete Lab Guide — CML

> **Lab environment:** Cisco CML — 7 × IOSv routers
> **One topology, all tasks.** Build the topology once and use it for every part.
> **Legend:** ✅ Observe | ❌ Break it | ❓ Interview Q | 💡 Tip
> **Topology files:** See `ospf_topology.html` for the full colour diagram.

---

## Topology — Quick Reference (Mermaid)

```mermaid
graph TD
    subgraph A0["AREA 0 — BACKBONE"]
        R1["R1\n1.1.1.1"]
        R2["R2 ABR\n2.2.2.2"]
        R3["R3 ABR\n3.3.3.3"]
        R1 -- "10.0.12.0/30" --- R2
        R2 -- "10.0.23.0/30" --- R3
    end

    subgraph A1["AREA 1"]
        R4["R4\n4.4.4.4"]
        R5["R5\n5.5.5.5"]
    end

    subgraph A2["AREA 2"]
        R6["R6\n6.6.6.6"]
        R7["R7\n7.7.7.7"]
    end

    R1 -- "10.0.14.0/30" --- R4
    R2 -- "10.0.24.0/30" --- R4
    R2 -- "10.0.25.0/30" --- R5
    R3 -- "10.0.36.0/30" --- R6
    R3 -- "10.0.37.0/30" --- R7

    style A0 fill:#EBF4FF,stroke:#2B7CD3,stroke-width:2px
    style A1 fill:#E8F8F0,stroke:#1a9e6e,stroke-width:2px
    style A2 fill:#FFF7E6,stroke:#d4830a,stroke-width:2px
    style R2 fill:#1a5fa8,color:#fff,stroke:#0d3d7a
    style R3 fill:#1a5fa8,color:#fff,stroke:#0d3d7a
```

> 💡 For the full colour topology with all interface labels clearly visible, open **`ospf_topology.html`** in your browser.

---

## Topology — Detail Reference

**Router roles:**

| Router | Role | Areas |
|--------|------|-------|
| R1 | Internal | Area 0 only |
| R2 | ABR | Area 0 + Area 1 |
| R3 | ABR | Area 0 + Area 2 |
| R4 | Internal | Area 1 only |
| R5 | Internal | Area 1 only |
| R6 | Internal | Area 2 only |
| R7 | Internal | Area 2 only |

**Interface IPs:**

| Link | Subnet | Left end | Right end |
|------|--------|----------|-----------|
| R1 ↔ R2 | 10.0.12.0/30 | R1: .1 | R2: .2 |
| R2 ↔ R3 | 10.0.23.0/30 | R2: .1 | R3: .2 |
| R1 ↔ R4 | 10.0.14.0/30 | R1: .1 | R4: .2 |
| R2 ↔ R4 | 10.0.24.0/30 | R2: .1 | R4: .2 |
| R2 ↔ R5 | 10.0.25.0/30 | R2: .1 | R5: .2 |
| R3 ↔ R6 | 10.0.36.0/30 | R3: .1 | R6: .2 |
| R3 ↔ R7 | 10.0.37.0/30 | R3: .1 | R7: .2 |

**Loopbacks (Router IDs):**

| Router | Loopback0 |
|--------|-----------|
| R1 | 1.1.1.1/32 |
| R2 | 2.2.2.2/32 |
| R3 | 3.3.3.3/32 |
| R4 | 4.4.4.4/32 |
| R5 | 5.5.5.5/32 |
| R6 | 6.6.6.6/32 |
| R7 | 7.7.7.7/32 |

---

## Part 1 — Base Configuration

### Task 1.1 — Hostnames, loopbacks, and interface IPs

> 💡 Configure all routers before touching OSPF. Ping every directly connected neighbour — all pings must succeed before proceeding.

**R1:**
```
hostname R1
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
!
interface GigabitEthernet0/0
 description to-R2
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 description to-R4
 ip address 10.0.14.1 255.255.255.252
 no shutdown
```

> Repeat the same pattern for R2–R7 using the IP table above.

---

### Task 1.2 — Configure OSPF multi-area

**R1 (Area 0 only):**
```
router ospf 1
 router-id 1.1.1.1
 network 1.1.1.1 0.0.0.0 area 0
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.14.0 0.0.0.3 area 0
```

**R2 (ABR — Area 0 and Area 1):**
```
router ospf 1
 router-id 2.2.2.2
 network 2.2.2.2 0.0.0.0 area 0
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 10.0.24.0 0.0.0.3 area 1
 network 10.0.25.0 0.0.0.3 area 1
```

**R3 (ABR — Area 0 and Area 2):**
```
router ospf 1
 router-id 3.3.3.3
 network 3.3.3.3 0.0.0.0 area 0
 network 10.0.23.0 0.0.0.3 area 0
 network 10.0.36.0 0.0.0.3 area 2
 network 10.0.37.0 0.0.0.3 area 2
```

**R4 (Area 1 only):**
```
router ospf 1
 router-id 4.4.4.4
 network 4.4.4.4 0.0.0.0 area 1
 network 10.0.14.0 0.0.0.3 area 1
 network 10.0.24.0 0.0.0.3 area 1
```

**R5 (Area 1 only):**
```
router ospf 1
 router-id 5.5.5.5
 network 5.5.5.5 0.0.0.0 area 1
 network 10.0.25.0 0.0.0.3 area 1
```

**R6 and R7 (Area 2) — follow same pattern with `area 2`.**

**✅ Verify:**
```
show ip ospf neighbor          ! All neighbours — state must be FULL
show ip ospf                   ! Process ID, Router ID, area memberships
show ip route ospf             ! O = intra-area, O IA = inter-area
show ip ospf database          ! Full LSDB — Type 1, 2, 3 LSAs present
```

> ❓ **Interview Q:** *"What is an ABR?"* — R2 and R3 are ABRs. They have interfaces in two areas and generate Type 3 Summary LSAs to advertise routes between areas.

---

## Part 2 — Neighbour States and Timers

### Task 2.1 — Watch neighbour states form live

```
! On R1 — enable debug then bounce the interface
debug ip ospf adj
interface GigabitEthernet0/0
 shutdown
 no shutdown
```

**✅ Watch the console — states appear in order:**
```
Down → Init → 2-Way → ExStart → Exchange → Loading → Full
```

```
undebug all   ! Turn off after observing
```

---

### Task 2.2 — Break: Hello timer mismatch

```
! On R1 only — change Hello timer
interface GigabitEthernet0/0
 ip ospf hello-interval 5
```

**❌ Watch:** Adjacency drops after Dead timer expires. Run `show ip ospf neighbor` repeatedly.

**✅ Compare timers on both sides:**
```
show ip ospf interface GigabitEthernet0/0   ! Run on R1 AND R2 — timers won't match
```

**Fix:**
```
interface GigabitEthernet0/0
 no ip ospf hello-interval   ! Revert to default 10s
```

> ❓ **Interview Q:** *"OSPF neighbour is flapping — what do you check?"* — Hello/Dead timer mismatch. `show ip ospf interface` on both sides and compare.

---

### Task 2.3 — Break: MTU mismatch (ExStart stuck)

```
! On R1 only — change MTU
interface GigabitEthernet0/0
 ip mtu 1400
```

**❌ Watch:** Adjacency drops and gets stuck in **ExStart**. DBD packets get fragmented — OSPF can't sync.

```
show ip ospf neighbor   ! State shows ExStart — never progresses to Full
```

**Fix:**
```
! Option 1 — match MTU (correct fix)
interface GigabitEthernet0/0
 no ip mtu

! Option 2 — ignore MTU (workaround only)
interface GigabitEthernet0/0
 ip ospf mtu-ignore
```

> ❓ **Interview Q:** *"OSPF neighbour stuck in ExStart — what's the cause?"* — MTU mismatch. Always check this first.

---

## Part 3 — DR/BDR Election

### Task 3.1 — Add a broadcast segment and observe election

Add an IOSvL2 switch in CML. Connect R1, R2, and R4 to the same switch on the same VLAN. Assign IPs on `10.0.100.0/24`.

```
! R1
interface GigabitEthernet0/2
 ip address 10.0.100.1 255.255.255.0
 no shutdown

router ospf 1
 network 10.0.100.0 0.0.0.255 area 0
```

Repeat for R2 (`10.0.100.2`) and R4 (`10.0.100.4`) in area 0.

**✅ Verify:**
```
show ip ospf neighbor                      ! Look for DR and BDR roles
show ip ospf interface GigabitEthernet0/2  ! Shows DR IP, BDR IP, this router's role
```

> ❓ **Interview Q:** *"How is the DR elected?"* — Highest OSPF priority (default 1). Tiebreak = highest Router ID. R4 (4.4.4.4) should win.

---

### Task 3.2 — Force DR using priority

```
! On R1 — force it to always win DR
interface GigabitEthernet0/2
 ip ospf priority 255

! On R4 — prevent it from ever being DR
interface GigabitEthernet0/2
 ip ospf priority 0
```

> 💡 Priority is non-preemptive — force re-election:
```
clear ip ospf process   ! Say yes — run on all three routers
```

**✅ Verify:** `show ip ospf neighbor` — R1 is DR, R4 is DROther.

> ❓ **Interview Q:** *"How do you prevent a router from becoming DR?"* — `ip ospf priority 0` on the interface.

---

## Part 4 — OSPF Area Types

### Task 4.1 — Create external routes (ASBR setup)

```
! On R1 — redistribute connected routes into OSPF
router ospf 1
 redistribute connected subnets
```

**✅ On R4:**
```
show ip ospf database external   ! Type 5 LSAs from R1 visible everywhere
show ip route ospf               ! O E2 routes present
```

> ❓ **Interview Q:** *"What is an ASBR?"* — R1 is now an ASBR. It generates Type 5 LSAs that flood the entire OSPF domain.

---

### Task 4.2 — Stub Area

```
! On R2 (ABR), R4, and R5 — ALL routers in area must match
router ospf 1
 area 1 stub
```

**✅ On R4:**
```
show ip ospf database            ! Type 5 LSAs are GONE
show ip ospf database summary    ! Type 3 default route (0.0.0.0) injected by R2
show ip route ospf               ! O*IA 0.0.0.0/0 — default replaces all external routes
```

**❌ Try adding a router to Area 1 without the stub keyword** — adjacency refuses to form.

> ❓ **Interview Q:** *"What is a stub area?"* — Blocks Type 5 External LSAs. ABR injects a default route instead. Reduces LSDB size on routers that don't need specific external routes.

---

### Task 4.3 — Totally Stubby Area

```
! Only on R2 (ABR) — add no-summary
! R4 and R5 keep just "stub" — no change needed
router ospf 1
 area 1 stub no-summary
```

**✅ On R4:**
```
show ip ospf database            ! Type 3 inter-area LSAs also gone
show ip route ospf               ! Only intra-area (O) + one default O*IA 0.0.0.0
```

> ❓ **Interview Q:** *"Stub vs totally stubby?"* — Stub blocks Type 5. Totally stubby blocks Type 3 AND Type 5. Only the ABR needs `no-summary`.

---

### Task 4.4 — NSSA

```
! Revert Area 1 first — on R2, R4, R5
router ospf 1
 no area 1 stub

! Configure Area 2 as NSSA
! On R3 (ABR)
router ospf 1
 area 2 nssa

! On R6 — ASBR within NSSA
router ospf 1
 area 2 nssa
 redistribute connected subnets

! On R7
router ospf 1
 area 2 nssa
```

**✅ Verify:**
```
! On R6
show ip ospf database nssa-external   ! Type 7 LSAs generated by R6

! On R1 (Area 0)
show ip ospf database external        ! R3 converts Type 7 → Type 5 at boundary
show ip route ospf                    ! External routes from Area 2 visible in Area 0
```

> ❓ **Interview Q:** *"What is an NSSA?"* — Blocks external LSAs from the backbone but allows local redistribution via Type 7 LSAs. ABR converts Type 7 → Type 5 at the boundary.

---

## Part 5 — Route Summarisation

### Task 5.1 — Inter-area summarisation at the ABR

```
! Add loopbacks on R4 and R5
! On R4
interface Loopback1
 ip address 172.16.1.1 255.255.255.0
interface Loopback2
 ip address 172.16.2.1 255.255.255.0
router ospf 1
 network 172.16.1.0 0.0.0.255 area 1
 network 172.16.2.0 0.0.0.255 area 1

! On R5
interface Loopback1
 ip address 172.16.3.1 255.255.255.0
router ospf 1
 network 172.16.3.0 0.0.0.255 area 1
```

**✅ On R1 before summarisation:**
```
show ip route ospf   ! Three separate routes: O IA 172.16.1.0, 172.16.2.0, 172.16.3.0
```

```
! On R2 (ABR) — summarise
router ospf 1
 area 1 range 172.16.0.0 255.255.0.0
```

**✅ On R1 after summarisation:**
```
show ip route ospf             ! One summary: O IA 172.16.0.0/16
show ip ospf database summary  ! One Type 3 LSA instead of three

! On R2
show ip route                  ! Null0 route for 172.16.0.0/16 — prevents loops
```

> ❓ **Interview Q:** *"How do you summarise OSPF routes between areas?"* — `area X range` on the ABR. ABR automatically installs a Null0 discard route to prevent loops.

---

## Part 6 — Redistribution and Authentication

### Task 6.1 — Redistribute static route (E1 vs E2)

```
! On R1
ip route 192.168.100.0 255.255.255.0 Null0

router ospf 1
 redistribute static subnets metric-type 2   ! E2 — default
```

**✅ On R4:** `show ip route ospf` — `O E2 192.168.100.0`

```
! Change to E1
router ospf 1
 redistribute static subnets metric-type 1
```

**✅ On R4:** `show ip route ospf` — `O E1` — metric increases with each hop

> ❓ **Interview Q:** *"E1 vs E2?"* — E2 keeps the same metric everywhere. E1 adds internal OSPF cost as the route propagates. E1 is more accurate when multiple ASBRs exist.

---

### Task 6.2 — MD5 Authentication

```
! On R1 — toward R2
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Barclays123

! On R2 — toward R1
interface GigabitEthernet0/0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 Barclays123
```

**✅ Verify:** `show ip ospf neighbor` — adjacency stays up.

**❌ Break it — wrong password on R1 only:**
```
interface GigabitEthernet0/0
 ip ospf message-digest-key 1 md5 WrongPassword
```

Watch adjacency drop. Check syslog for authentication failure.

> ❓ **Interview Q:** *"How do you secure OSPF?"* — MD5 authentication. Both sides must have matching key ID and password. Mismatch = neighbour won't form.

---

## Part 7 — Troubleshooting Scenarios

> Troubleshoot using **show commands only** — don't look at running config until you've diagnosed the issue.

---

### Scenario 7.1 — Route is missing

**Symptom:** R4 cannot reach R6's loopback (6.6.6.6).

**Break it:**
```
! On R3
ip prefix-list BLOCK_R6 seq 5 deny 6.6.6.6/32
ip prefix-list BLOCK_R6 seq 10 permit 0.0.0.0/0 le 32

router ospf 1
 distribute-list prefix BLOCK_R6 out
```

**Troubleshoot:**
```
! On R4
show ip route 6.6.6.6      ! Not in table
show ip ospf database       ! Is the LSA in the LSDB?
! LSA in LSDB but not in routing table = distribute-list filtering
! LSA not in LSDB = problem at source or ABR
```

> ❓ **Interview Q:** *"OSPF route in LSDB but not in routing table?"* — Distribute-list filtering, or another protocol with lower admin distance is preferred.

---

### Scenario 7.2 — Neighbour won't form

**Symptom:** R1 and R2 won't become neighbours.

**Break it:**
```
! On R1 — put interface in wrong area
router ospf 1
 no network 10.0.12.0 0.0.0.3 area 0
 network 10.0.12.0 0.0.0.3 area 1
```

**Troubleshoot:**
```
show ip ospf neighbor                      ! R2 missing
show ip ospf interface GigabitEthernet0/0  ! R1 says Area 1, R2 says Area 0
```

> ❓ **Interview Q:** *"Neighbour stuck in 2-Way, never reaches Full?"* — Area mismatch. Also happens on broadcast segments where both routers are DROther.

---

### Scenario 7.3 — One-way adjacency (Init state)

**Symptom:** R1 sees R2 in Init state. R2 doesn't see R1 at all.

**Break it:**
```
! On R2 — block OSPF Hellos from R1
ip access-list extended BLOCK_OSPF_R1
 deny ospf host 10.0.12.1 any
 permit ip any any

interface GigabitEthernet0/0
 ip access-group BLOCK_OSPF_R1 in
```

**Troubleshoot:**
```
! On R1
show ip ospf neighbor    ! R2 shows Init — receiving R2's Hellos but R2 can't see R1
debug ip ospf hello      ! Hellos going out but none coming back

! On R2
show ip ospf neighbor    ! R1 not showing at all
```

> ❓ **Interview Q:** *"Neighbour stuck in Init?"* — One-way communication. ACL blocking OSPF multicast (224.0.0.5) in one direction.

---

## Area Types — Reference Table

| Area Type | Blocks | Allows | Default route from ABR | Config keyword |
|-----------|--------|--------|----------------------|----------------|
| Standard | Nothing | Type 1,2,3,4,5 | No | None (default) |
| Stub | Type 5 | Type 1,2,3 | Yes — automatic | `area X stub` on ALL routers |
| Totally Stubby | Type 3,4,5 | Type 1,2 only | Yes — automatic | `area X stub no-summary` on ABR only |
| NSSA | Type 5 | Type 1,2,3,7 | Not automatic | `area X nssa` on ALL routers |
| Totally NSSA | Type 3,4,5 | Type 1,2,7 | Yes — automatic | `area X nssa no-summary` on ABR only |

> 💡 **Key interview distinction:** Stub blocks external LSAs and doesn't allow local redistribution. NSSA blocks external LSAs from the backbone but DOES allow local redistribution via Type 7 LSAs.

---

## Command Reference

| Command | What it shows | When to use |
|---------|--------------|-------------|
| `show ip ospf neighbor` | All neighbours, state, dead timer | First command always |
| `show ip ospf neighbor detail` | Full detail per neighbour | When basic show isn't enough |
| `show ip ospf interface [int]` | Hello/Dead timers, cost, DR/BDR, auth | When neighbour won't form — compare both sides |
| `show ip ospf database` | Full LSDB — all LSA types | Check what LSAs exist |
| `show ip ospf database router` | Type 1 Router LSAs | Each router's link advertisements |
| `show ip ospf database summary` | Type 3 Summary LSAs | Inter-area routes and stub default route |
| `show ip ospf database external` | Type 5 External LSAs | Redistributed external routes |
| `show ip ospf database nssa-external` | Type 7 NSSA LSAs | NSSA redistributed routes |
| `show ip route ospf` | OSPF routes in routing table | Confirm installed — O, O IA, O E1, O E2 |
| `debug ip ospf adj` | Live adjacency events | Watch states form in real time |
| `debug ip ospf hello` | Hello packets sent/received | Diagnose one-way / Init state |
| `clear ip ospf process` | Resets OSPF — reforms adjacencies | After priority changes, force re-election |

---

## Files in This Lab

| File | Purpose |
|------|---------|
| `ospf_lab_guide.md` | This file — full lab guide with Mermaid topology |
| `ospf_topology.html` | Full colour topology diagram — open in browser |

---

*Lab guide v1.0 — OSPF Complete*
