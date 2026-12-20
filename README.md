# Static-routing-cisco-ccna-networking-Pnet
Static routing topology connecting two Cisco C3725 routers across four LAN segments (eight VPCS hosts) to practice manual static route configuration and reachability.

Nodes (14): 2 Routers (C3725 id=2, id=8), 3 L2 Switches (SW, SW2, SW3) + 1 IOL node (R10, L2 image with Router icon), 8 VPCS

Connections:
C3725(2) (fa1/0) ↔ C3725(8) (fa1/0) (router-to-router link)
C3725(2) (fa0/0) ↔ SW (e0/2) → SW (e0/0, e0/1) ↔ VPC (id=3), VPC2 (id=4)
C3725(2) (fa0/1) ↔ SW2 (e0/2) → SW2 (e0/0, e0/1) ↔ 2 VPCS (id=6, 7)
C3725(8) (fa0/0) ↔ SW3 (e0/2) → SW3 (e0/0, e0/1) ↔ 2 VPCS (id=11, 12)
C3725(8) (fa0/1) ↔ R10 (e0/2) → R10 (e0/0, e0/1) ↔ 2 VPCS (id=13, 14)
