# CCNA Troubleshooting Labs

20 broken Cisco Packet Tracer networks to diagnose and fix, at CCNA (200-301) level.

Each lab opens with a trouble ticket, a goal and the number of faults. The rest is up to you: map the network, find every fault, fix it and prove that it works.

![Lab 20 topology](images/lab-20.png)

## Requirements

Cisco Packet Tracer **9.0.1** or newer. Older versions may not open the files.

## How to use the labs

1. Download a `.pkt` file and open it. Wait about a minute so STP, OSPF, HSRP and DHCP can settle.
2. Read the ticket and the goal in the workspace.
3. Find and fix the faults. Change the configuration only: do not move cables or delete devices.
4. Check your result against the goal, then compare with the answer key.

Good to know:

- Choose **No** when Packet Tracer asks to save, so the broken version stays intact.
- After a DHCP fix, run `ipconfig /renew` on the PCs. Try it twice if the first attempt fails.
- An err-disabled port needs `shutdown` and then `no shutdown`.
- Some faults hide others, so a new symptom can appear after a correct fix.

## Part 1: easy to mid

| Lab | Name | Difficulty | Devices | Faults | Topology |
|---|---|---|---|---|---|
| 01 | [Small Branch Office](part-1-easy-mid/lab-01-small-branch-office.pkt) | 1/10 | 7 | 3 | [view](images/lab-01.png) |
| 02 | [Two Floor Office VLANs](part-1-easy-mid/lab-02-two-floor-office-vlans.pkt) | 2/10 | 6 | 3 | [view](images/lab-02.png) |
| 03 | [Router on a Stick with DHCP](part-1-easy-mid/lab-03-router-on-a-stick-with-dhcp.pkt) | 3/10 | 8 | 3 | [view](images/lab-03.png) |
| 04 | [EtherChannel Campus](part-1-easy-mid/lab-04-etherchannel-campus.pkt) | 4/10 | 10 | 3 | [view](images/lab-04.png) |
| 05 | [Layer 3 Switch Core](part-1-easy-mid/lab-05-layer-3-switch-core.pkt) | 5/10 | 9 | 3 | [view](images/lab-05.png) |
| 06 | [Three Site WAN Static Routing](part-1-easy-mid/lab-06-three-site-wan-static-routing.pkt) | 6/10 | 12 | 3 | [view](images/lab-06.png) |
| 07 | [OSPF Company](part-1-easy-mid/lab-07-ospf-company.pkt) | 7/10 | 12 | 4 | [view](images/lab-07.png) |
| 08 | [Internet Edge NAT](part-1-easy-mid/lab-08-internet-edge-nat.pkt) | 7/10 | 9 | 4 | [view](images/lab-08.png) |
| 09 | [Secured Access Layer](part-1-easy-mid/lab-09-secured-access-layer.pkt) | 8/10 | 7 | 4 | [view](images/lab-09.png) |
| 10 | [Full Enterprise](part-1-easy-mid/lab-10-full-enterprise.pkt) | 10/10 | 14 | 6 | [view](images/lab-10.png) |

## Part 2: mid to hard

Larger topologies and different fault types. Difficulty is rated separately in each part, so a 6/10 here is harder than a 6/10 in part 1.

| Lab | Name | Difficulty | Devices | Faults | Topology |
|---|---|---|---|---|---|
| 11 | [Growing Office](part-2-mid-hard/lab-11-growing-office.pkt) | 5/10 | 9 | 4 | [view](images/lab-11.png) |
| 12 | [Crowded Office](part-2-mid-hard/lab-12-crowded-office.pkt) | 6/10 | 14 | 4 | [view](images/lab-12.png) |
| 13 | [Head Office and Branches](part-2-mid-hard/lab-13-head-office-and-branches.pkt) | 6/10 | 16 | 4 | [view](images/lab-13.png) |
| 14 | [Two Building Campus](part-2-mid-hard/lab-14-two-building-campus.pkt) | 6/10 | 13 | 4 | [view](images/lab-14.png) |
| 15 | [Redundant Core](part-2-mid-hard/lab-15-redundant-core.pkt) | 7/10 | 13 | 5 | [view](images/lab-15.png) |
| 16 | [Web Company](part-2-mid-hard/lab-16-web-company.pkt) | 7/10 | 13 | 5 | [view](images/lab-16.png) |
| 17 | [Ring Network](part-2-mid-hard/lab-17-ring-network.pkt) | 8/10 | 14 | 4 | [view](images/lab-17.png) |
| 18 | [Locked Management](part-2-mid-hard/lab-18-locked-management.pkt) | 8/10 | 10 | 5 | [view](images/lab-18.png) |
| 19 | [Two Companies](part-2-mid-hard/lab-19-two-companies.pkt) | 9/10 | 15 | 6 | [view](images/lab-19.png) |
| 20 | [Final Exam](part-2-mid-hard/lab-20-final-exam.pkt) | 10/10 | 20 | 8 | [view](images/lab-20.png) |

## Topics

VLANs and trunking, DTP, EtherChannel, spanning tree, inter-VLAN routing, static and floating static routes, OSPF, HSRP, DHCP and DHCP relay, NAT and PAT, access lists, port security, DHCP snooping and SSH access.

## Solutions (spoilers)

Every fault is explained with its symptom, how to find it, why it breaks and the exact fix.

- [Part 1 answer key](solutions/part-1-answer-key.txt)
- [Part 1 design info](solutions/part-1-design-info.txt): intended addressing only, no answers
- [Part 2 answer key](solutions/part-2-answer-key.txt)

## Related

[CCNA 200-301 mega lab](https://github.com/saman-asad/ccna-200-301-mega-lab)
