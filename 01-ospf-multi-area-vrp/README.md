# Lab 01 — OSPF Multi-Area on Huawei VRP

**Level:** HCIP · **Platform:** eNSP AR routers (VRP V5) · **Time:** about 60 minutes

## What you will build

- Area 0 backbone between two ABRs (R2 and R3).
- Area 1 with an internal router (R1) and two campus LANs, summarised at the ABR.
- Area 2 as an **NSSA**, with R4 importing a branch LAN as a Type-7 external route that R3 translates into a Type-5.

## Topology

```text
   Area 1                  Area 0                  Area 2 (NSSA)

 [ R1 ] -------- [ R2 ABR ] -------- [ R3 ABR ] -------- [ R4 ASBR ]
 10.0.0.1  .1  .2  10.0.0.2   .2  .3   10.0.0.3   .3  .4   10.0.0.4
 LANs: 10.1.10.0/24          10.0.23.0/30          branch LAN 10.3.10.0/24
       10.1.20.0/24
       link R1-R2: 10.0.12.0/30                   link R3-R4: 10.0.34.0/30
```

```mermaid
graph LR
  R1["R1<br/>area 1<br/>10.0.0.1"] ---|"10.0.12.0/30"| R2["R2<br/>ABR<br/>10.0.0.2"]
  R2 ---|"10.0.23.0/30<br/>area 0"| R3["R3<br/>ABR<br/>10.0.0.3"]
  R3 ---|"10.0.34.0/30<br/>area 2 NSSA"| R4["R4<br/>ASBR<br/>10.0.0.4"]
```

| Link | Interface on left | Address | Interface on right | Address |
| --- | --- | --- | --- | --- |
| R1–R2 | R1 GE0/0/0 | 10.0.12.1/30 | R2 GE0/0/0 | 10.0.12.2/30 |
| R2–R3 | R2 GE0/0/1 | 10.0.23.2/30 | R3 GE0/0/0 | 10.0.23.3/30 |
| R3–R4 | R3 GE0/0/1 | 10.0.34.3/30 | R4 GE0/0/0 | 10.0.34.4/30 |

All links use `ospf network-type p2p`. The network type must match on both ends.

## Files

- `configs/R1.cfg` … `configs/R4.cfg` — paste each file into the matching router from the system view.
- `verification.md` — the `display` commands to run and what healthy output looks like.

## Tasks

1. Build the topology and confirm every adjacency is **Full**.
2. Confirm R3 and R4 see **10.1.0.0/16** instead of the two campus /24s.
3. Confirm R4 has a **Type-7 default** route, and that area 0 routers see **10.3.10.0/24** as an external route.
4. Ping from R1 Loopback1 (10.1.10.1) to R4 Loopback1 (10.3.10.1).

## Break it on purpose

- Remove `nssa` from R4 only. Watch the adjacency drop: every router in the area must agree on the N-bit.
- Change one end of a link to the default broadcast network type. The adjacency can still reach Full while routes go missing.
- On R2, add `filter ip-prefix <name> export` in `area 1` and compare it with `filter-policy import` in the process view.

More labs and a troubleshooting checklist: <https://www.nexgentech.co.za/huawei-datacom-labs>
