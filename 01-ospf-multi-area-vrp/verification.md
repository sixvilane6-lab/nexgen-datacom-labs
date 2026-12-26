# Lab 01 — Verification

Expected results are described from the design and the VRP command behaviour used in the NEXGEN HUAWEI Datacom Technical Handbook (Edition 1.6). Exact column layout varies slightly by VRP release.

## 1. Adjacencies

```text
<R2> display ospf peer brief
```

| Router | Expected neighbours | State |
| --- | --- | --- |
| R1 | R2 | Full |
| R2 | R1, R3 | Full |
| R3 | R2, R4 | Full |
| R4 | R3 | Full |

```text
<R2> display ospf interface GigabitEthernet0/0/0
```

Expected: interface type **P2P** on every link.

## 2. Summarisation at R2

```text
<R3> display ospf lsdb summary
<R3> display ip routing-table 10.1.0.0
<R3> display ip routing-table 10.1.10.0
```

Expected:

- Area 0 contains a summary (Type-3) LSA for **10.1.0.0/16** advertised by R2 (10.0.0.2).
- No separate Type-3 LSAs for 10.1.10.0/24 or 10.1.20.0/24 in area 0.
- R3 has a route to 10.1.0.0/16 via R2. A lookup of 10.1.10.0 matches that summary route.
- R2 installs a discard route for 10.1.0.0/16 automatically.

## 3. NSSA

```text
<R4> display ospf lsdb nssa
<R3> display ospf lsdb nssa
<R2> display ospf lsdb ase
<R4> display ip routing-table 0.0.0.0
```

Expected:

- R4 and R3 hold a **Type-7** LSA for 10.3.10.0/24 originated by R4, external type 1.
- R4 holds a **Type-7 default** LSA originated by R3 (`nssa default-route-advertise`) and has a default route via 10.0.34.3.
- R2 (area 0) sees **10.3.10.0/24** as a Type-5 ASE LSA advertised by the translator R3 (10.0.0.3).
- Area 0 routers do **not** hold Type-7 LSAs.

## 4. End-to-end reachability

```text
<R1> ping -a 10.1.10.1 10.3.10.1
<R1> tracert -a 10.1.10.1 10.3.10.1
```

Expected: replies from 10.3.10.1; path R1 → R2 → R3 → R4.

## Fault table

| Symptom | Likely cause |
| --- | --- |
| Adjacency stuck in Init or never forms | Area mismatch, NSSA flag mismatch, authentication mismatch |
| Full adjacency but no routes | Network-type mismatch (broadcast vs p2p) |
| Campus /24s visible in area 0 | `abr-summary` configured in the wrong area (must be the source area, area 1) |
| R4 has no default route | `nssa default-route-advertise` missing on R3 |
| 10.3.10.0/24 missing in area 0 | Route-policy `BRANCH-LAN` does not match, or translation on R3 failed |
