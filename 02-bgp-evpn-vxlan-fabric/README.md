# Lab 02 — BGP EVPN VXLAN Fabric with Distributed Gateways

**Level:** HCIP → HCIE · **Platform:** CloudEngine / S-series switches that support VXLAN BGP EVPN (V5 S-series syntax, as in the HCIE lab). Classic eNSP S5700 images do not support VXLAN; use hardware, a virtual CloudEngine image, or a vendor cloud lab. · **Time:** about 90 minutes

## What you will build

- An OSPF underlay between the border (SW1) and two edges (SW3, SW4).
- iBGP EVPN in AS 65010, with SW1 as the route reflector.
- VN **OA** (L3 VNI 5010) with BD 10 (STAFF, 10.1.10.0/24) and BD 20 (VOICE, 10.1.20.0/24).
- Distributed anycast gateways on both edges, symmetric IRB.
- A default route from the border's external network, advertised to the edges as a Type-5 route.

## Topology

```text
                     [ R1 external ]
                     10.1.110.2/30
                           |
                 [ SW1 border + EVPN RR ]
                    10.1.255.1  AS 65010
                   / VLAN 251        \ VLAN 252
          10.1.251.0/30            10.1.251.4/30
                 /                      \
     [ SW3 edge/VTEP ]            [ SW4 edge/VTEP ]
        10.1.255.3                   10.1.255.4
            |                            |
     [ ACC1 / hosts ]             [ ACC2 / hosts ]
      VLAN 10, VLAN 20             VLAN 10, VLAN 20
```

```mermaid
graph TD
  R1["R1 external<br/>10.1.110.2"] --- SW1["SW1 border + RR<br/>10.1.255.1"]
  SW1 ---|"VLAN 251"| SW3["SW3 edge<br/>10.1.255.3"]
  SW1 ---|"VLAN 252"| SW4["SW4 edge<br/>10.1.255.4"]
  SW3 --- ACC1["ACC1<br/>VLAN 10 / 20"]
  SW4 --- ACC2["ACC2<br/>VLAN 10 / 20"]
```

| VN | L3 VNI / RT | BD | L2 VNI / RT | Subnet / gateway |
| --- | --- | --- | --- | --- |
| OA | 5010 / 65010:5010 | 10 STAFF | 10010 / 65010:10 | 10.1.10.0/24 / .1 |
| OA | 5010 / 65010:5010 | 20 VOICE | 10020 / 65010:20 | 10.1.20.0/24 / .1 |

## Files

- `configs/SW1.cfg`, `configs/SW3.cfg`, `configs/SW4.cfg`
- `verification.md`

## VRP V5 vs V8

On V8 CloudEngine, run `evpn-overlay enable` in the system view before any EVPN VXLAN configuration, and use `commit` to apply changes. The EVPN instance, VPN instance and NVE views are otherwise the same.

## Tasks

1. Confirm underlay reachability between all loopbacks.
2. Confirm EVPN peers are **Established** and Type-2, Type-3 and Type-5 routes are present.
3. Ping between a VLAN 10 host on ACC1 and a VLAN 10 host on ACC2 (bridged).
4. Ping between a VLAN 10 host on ACC1 and a VLAN 20 host on ACC2 (routed, symmetric IRB).
5. Ping from a host to R1 through the border (Type-5 default route).

## Break it on purpose

- Remove `advertise irb` on one edge and watch inter-subnet traffic fail while same-subnet traffic still works.
- Remove `undo policy vpn-target` on SW1 and see which routes the RR stops reflecting.
- Change the L3 VNI on SW4 and look at the VPN routing table.

More labs: <https://www.nexgentech.co.za/huawei-datacom-labs>
