# Lab 03 — L3VPNv4 over SRv6 BE (Starter)

**Level:** HCIE · **Platform:** NetEngine-class VRP V8 images or hardware. Classic eNSP AR images do not support SRv6. · **Time:** about 90 minutes

## What you will build

- An IPv6 IS-IS Level-2 core with multi-topology.
- An SRv6 locator on every core node, advertised by IS-IS.
- VPN **NEXGEN** carried as L3VPNv4 over **SRv6 BE**: VPNv4 routes exchanged over IPv6 IBGP sessions with the route reflector P1, each PE allocating an End.DT4 SID.
- CE-A (R1) and CE-B (R2) peering with their PEs over EBGP.

The core needs no MPLS. P2 does not even run BGP.

## Topology

```text
                                   AS 65000

                     +---------- [ P1 RR ] ----------+
                     |          2001:DB8::21         |
                     |                               |
 [ R1 CE-A ] --- [ PE1 ]                         [ PE2 ] --- [ R2 CE-B ]
  AS 65001      2001:DB8::11                     2001:DB8::12   AS 65002
 10.0.0.31           |                               |        10.0.0.32
                     +---------- [ P2 ] -------------+
                                2001:DB8::22

 PE1-R1: 10.2.6.0/24 (.11 / .31)      PE2-R2: 10.2.7.0/24 (.12 / .32)
```

```mermaid
graph LR
  R1["R1 CE-A<br/>AS 65001"] --- PE1["PE1<br/>2001:DB8::11"]
  PE1 --- P1["P1 RR<br/>2001:DB8::21"]
  PE1 --- P2["P2<br/>2001:DB8::22"]
  P1 --- PE2["PE2<br/>2001:DB8::12"]
  P2 --- PE2
  PE2 --- R2["R2 CE-B<br/>AS 65002"]
```

| Node | Loopback0 | Locator | Static End SID |
| --- | --- | --- | --- |
| PE1 | 2001:DB8::11/128 | 2001:DB8:100:11::/64 | 2001:DB8:100:11::1 |
| PE2 | 2001:DB8::12/128 | 2001:DB8:100:12::/64 | 2001:DB8:100:12::1 |
| P1 | 2001:DB8::21/128 | 2001:DB8:100:21::/64 | 2001:DB8:100:21::1 |
| P2 | 2001:DB8::22/128 | 2001:DB8:100:22::/64 | 2001:DB8:100:22::1 |

| Core link | Addresses |
| --- | --- |
| PE1 GE0/5/0 – P1 GE0/5/0 | 2001:DB8:2:1::11/64 – ::21/64 |
| PE1 GE0/5/1 – P2 GE0/5/0 | 2001:DB8:2:2::11/64 – ::22/64 |
| P1 GE0/5/1 – PE2 GE0/5/0 | 2001:DB8:2:3::21/64 – ::12/64 |
| P2 GE0/5/1 – PE2 GE0/5/1 | 2001:DB8:2:4::22/64 – ::12/64 |

## Files

- `configs/PE1.cfg`, `configs/PE2.cfg`, `configs/P1.cfg`, `configs/P2.cfg`, `configs/R1.cfg`, `configs/R2.cfg`
- `verification.md`

V8 uses two-stage configuration: paste the file, then run `commit`.

## Tasks

1. Confirm IS-IS IPv6 adjacencies and loopback reachability.
2. Confirm every locator is reachable from every core node.
3. Confirm the VPNv4 sessions to P1 are Established and carry the Prefix-SID.
4. Ping from R1 Loopback0 (10.0.0.31) to R2 Loopback0 (10.0.0.32).

## Next step: SRv6 TE Policy

Once BE works, steer the VPN over an SRv6 Policy. The segment list, policy and colour-steering commands are walked through in the NexGen TeCH SRv6 lab article, and the full design is in the handbook. Start from <https://www.nexgentech.co.za/huawei-datacom-labs>.

## Break it on purpose

- Remove `segment-routing ipv6 locator NEXGEN` under IS-IS on PE2. The locator disappears from remote routing tables.
- Remove `prefix-sid` toward P1 on PE1. VPN routes arrive without the SRv6 SID.
- Shut the PE1–P1 link and confirm traffic moves to the path via P2.
