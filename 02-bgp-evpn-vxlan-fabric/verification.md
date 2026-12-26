# Lab 02 — Verification

Expected results follow the design and the VRP behaviour described in the NEXGEN HUAWEI Datacom Technical Handbook (Edition 1.6), Chapter 13. Output layout varies by switch model and release.

## 1. Underlay

```text
<SW3> display ospf peer brief
<SW3> ping -a 10.1.255.3 10.1.255.4
<SW3> ping -a 10.1.255.3 10.1.255.1
```

Expected: SW3 and SW4 each have one **Full** adjacency to SW1; loopback-to-loopback pings succeed.

## 2. EVPN control plane

```text
<SW1> display bgp evpn peer
<SW3> display bgp evpn peer
<SW3> display bgp evpn all routing-table
<SW1> display bgp evpn all routing-table prefix-route
```

Expected:

- On SW1: peers 10.1.255.3 and 10.1.255.4 **Established**, PrefRcv above 0.
- **Type-3** routes from each VTEP for VNI 10010 and 10020.
- **Type-2** MAC/IP routes for hosts that have sent traffic or ARP.
- **Type-5** prefix routes: 10.1.10.0/24 and 10.1.20.0/24 from the edges, and **0.0.0.0/0** from SW1.

## 3. Data plane

```text
<SW3> display vxlan tunnel
<SW3> display vxlan peer
<SW3> display bridge-domain 10
<SW3> display mac-address bridge-domain 10
<SW3> display ip routing-table vpn-instance OA
```

Expected:

- Dynamic VXLAN tunnels from SW3 to SW4 (10.1.255.4) and SW1 (10.1.255.1), state up.
- BD 10 up, with the VNI 10010 and the access sub-interface listed.
- Remote host MACs learned behind the remote VTEP.
- In VN OA: connected VBDIF subnets, host routes learned through EVPN, and 0.0.0.0/0 via SW1 over VXLAN.

## 4. Host tests

| Test | Expected |
| --- | --- |
| VLAN 10 host on ACC1 → VLAN 10 host on ACC2 | Success, bridged with L2 VNI 10010 |
| VLAN 10 host on ACC1 → VLAN 20 host on ACC2 | Success, routed at both edges with L3 VNI 5010 |
| Any host → R1 10.1.110.2 | Success, via the Type-5 default route to SW1 |

## Fault table

| Symptom | Likely cause |
| --- | --- |
| Tunnel down | Underlay loopback unreachable; NVE source wrong |
| EVPN peer Idle | Peer not enabled in `l2vpn-family evpn`; `connect-interface LoopBack0` missing |
| Same subnet works, different subnets fail | `advertise irb` missing; L3 VNI or VN RT mismatch |
| Edges have no default route | Border `import-route static` or `advertise l2vpn evpn` missing in VN OA |
| RR reflects nothing to the other edge | `undo policy vpn-target` missing on SW1 |
| Host keeps old gateway after moving | VBDIF IP or MAC differs between edges |
