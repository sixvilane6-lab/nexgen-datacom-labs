# NexGen Datacom Labs — Starter eNSP / VRP Lab Pack

[![Labs](https://img.shields.io/badge/labs-3%20starter%20topologies-blue)](https://www.nexgentech.co.za/huawei-datacom-labs)
[![Study guide](https://img.shields.io/badge/HCIE--Datacom%20V2.0-free%20study%20guide-orange)](https://www.nexgentech.co.za/hcie-datacom-study-guide)
[![Handbook](https://img.shields.io/badge/Handbook-Edition%201.6-green)](https://books2read.com/u/kZ8nln)

Hands-on Huawei VRP labs for engineers working toward HCIP and HCIE-Datacom, and for anyone who learns routing by typing it. Each lab has a topology, copy-paste device configs, and a verification guide that tells you what healthy `display` output looks like — and what to check when it doesn't.

Built by **NexGen TeCH**, headquartered in South Africa and delivering international-standard network and security engineering for teams worldwide.

## Labs

| # | Lab | Level | Platform |
| --- | --- | --- | --- |
| 01 | [OSPF multi-area: backbone, ABR summarisation, NSSA](01-ospf-multi-area-vrp/) | HCIP | eNSP AR routers (VRP V5) |
| 02 | [BGP EVPN VXLAN fabric with distributed gateways](02-bgp-evpn-vxlan-fabric/) | HCIP → HCIE | VXLAN-capable CloudEngine / S-series (V5 syntax; V8 notes) |
| 03 | [L3VPNv4 over SRv6 BE](03-srv6-be-starter-lab/) | HCIE | NetEngine VRP V8 |

## How to use this pack

1. Sketch the topology before you cable anything. Label loopbacks, links and protocol boundaries.
2. Paste each file in `configs/` into the matching device from the system view. On VRP V8, run `commit` afterwards.
3. Work through `verification.md` top to bottom. Don't jump to the end-to-end ping before the layers underneath are proven.
4. Break something on purpose, using the ideas in each lab README, and fix it from the `display` output.
5. Save with `save`.

## Learn more

- **Huawei Datacom labs** — eNSP setup, multi-protocol scenarios and a troubleshooting checklist: <https://www.nexgentech.co.za/huawei-datacom-labs>
- **HCIE-Datacom V2.0 study guide** — written exam, 8-hour lab and lab timing strategy: <https://www.nexgentech.co.za/hcie-datacom-study-guide>
- **NEXGEN HUAWEI Datacom Technical Handbook, Edition 1.6** — launched; eBook on Apple Books and Kobo: <https://books2read.com/u/kZ8nln>. Global launch price US$14.99 until 31 January 2027, then US$18.99.

## Notes

- Commands follow the VRP V5/V8 syntax used in the handbook. Some features differ between releases and licences; confirm with `?` on your image.
- Addresses and AS numbers are documentation or private values (RFC 1918, RFC 3849, RFC 6996) for lab use only.
- Found an error? Open an issue or email info@nexgentech.co.za.

## Disclaimer

Independent lab material from NexGen TeCH. **Not affiliated with, authorised, sponsored or endorsed by Huawei.** Huawei, HCIA, HCIP, HCIE, VRP, NetEngine, CloudEngine and eNSP are trademarks of Huawei Technologies Co., Ltd.
