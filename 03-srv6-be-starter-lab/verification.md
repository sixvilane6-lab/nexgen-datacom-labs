# Lab 03 — Verification

Expected results follow the design and the VRP V8 behaviour described in the NEXGEN HUAWEI Datacom Technical Handbook (Edition 1.6), sections 9.4 and 9.9. Some SRv6 keywords and output fields differ between NetEngine V800 releases; confirm with `?` on your image.

## 1. Underlay

```text
<PE1> display isis peer
<PE1> display isis route ipv6
```

Expected: neighbours P1 and P2 **Up**, type L2; all core loopbacks 2001:DB8::11, ::12, ::21 and ::22 learned through IS-IS.

## 2. Locators and End SIDs

```text
<PE1> display segment-routing ipv6 locator
<PE1> display segment-routing ipv6 local-sid end forwarding
<P2> display ipv6 routing-table 2001:DB8:100:12::
```

Expected:

- Locator **NEXGEN** listed with prefix 2001:DB8:100:11::/64 on PE1.
- Local End SID **2001:DB8:100:11::1**.
- On P2, a route to the remote locator 2001:DB8:100:12::/64 via IS-IS.

## 3. BGP VPNv4 with SRv6 SID

```text
<P1> display bgp vpnv4 all peer
<PE1> display bgp vpnv4 all routing-table
<PE1> display segment-routing ipv6 local-sid end-dt4 forwarding
```

Expected:

- P1: clients 2001:DB8::11 and 2001:DB8::12 **Established**.
- PE1: remote VPN routes from PE2 present, carrying PE2's SRv6 VPN SID.
- PE1: a local **End.DT4** SID allocated for VPN NEXGEN.

## 4. VPN routing and traffic

```text
<PE1> display ip routing-table vpn-instance NEXGEN verbose
<PE1> display bgp vpnv4 vpn-instance NEXGEN peer
<R1> ping -a 10.0.0.31 10.0.0.32
<R1> tracert -a 10.0.0.31 10.0.0.32
```

Expected:

- PE1's VPN table has 10.0.0.32/32 via PE2, tunnel type **SRv6 BE**.
- PE-CE EBGP sessions Established.
- R1 reaches 10.0.0.32. The tracert shows the CE hops; the SRv6 core appears as IPv6 transit.

## Fault table

| Symptom | Likely cause |
| --- | --- |
| IS-IS up, IPv6 routes missing | `cost-style wide` mismatch, or `ipv6 enable topology ipv6` missing |
| Remote locator unreachable | Locator not enabled under IS-IS on the source node |
| VPNv4 routes present, no SID | `prefix-sid` missing on the PE or on the RR toward its clients |
| RR has no VPNv4 routes | `undo policy vpn-target` missing on P1 |
| VPN route present, ping fails | Remote End.DT4 SID missing; a P node lacks the remote locator route |
| CE routes missing on remote PE | PE-CE EBGP down, or CE not advertising its loopback |
