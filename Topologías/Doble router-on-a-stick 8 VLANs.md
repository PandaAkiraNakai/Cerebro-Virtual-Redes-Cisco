---
aliases: [Doble router-on-a-stick 8 VLANs, Topología actual]
tags: [cisco, topología, vlan]
---

# Topología: doble router-on-a-stick · 8 VLANs

⬅ [[🧠 INICIO]]

> Config completa "copiar y pegar": `~/Desktop/Configuracion-Topologia-InterVLAN.html`
> Usa: [[Router-on-a-stick]] · [[Enlace WAN]] · [[DHCP]] · [[Rutas estáticas]] · [[Switch VLAN y port-security]] · [[Protección de acceso]]

## Enlace WAN
R0 `192.168.0.1/30` ↔ R1 `192.168.0.2/30`  ([[Enlace WAN]])

## Router0 (R0) — sub-ifaces en Gig0/0/0 y Gig0/0/1, WAN en Gig0/0/2
| VLAN | dot1Q | Red | Gateway | Pool | Switch |
|---|---|---|---|---|---|
| 10 | g0/0/0.10 | 192.168.10.0/24 | 192.168.10.1 | VLAN10 | SW2 |
| 22 | g0/0/0.22 | 192.168.20.0/24 | 192.168.20.1 | VLAN22 | SW2 |
| 15 | g0/0/1.15 | 192.168.30.0/24 | 192.168.30.1 | VLAN15 | SW3 |
| 36 | g0/0/1.36 | 192.168.40.0/24 | 192.168.40.1 | VLAN36 | SW3 |

## Router1 (R1) — sub-ifaces en Gig0/0/0 y Gig0/0/1, WAN en Gig0/0/2
| VLAN | dot1Q | Red | Gateway | Pool | Switch |
|---|---|---|---|---|---|
| 88 | g0/0/0.88 | 192.168.50.0/24 | 192.168.50.1 | VLAN88 | SW0 |
| 69 | g0/0/0.69 | 192.168.60.0/24 | 192.168.60.1 | VLAN69 | SW0 |
| 76 | g0/0/1.76 | 192.168.70.0/24 | 192.168.70.1 | VLAN76 | SW1 |
| 99 | g0/0/1.99 | 192.168.80.0/24 | 192.168.80.1 | VLAN99 | SW1 |

## Rutas estáticas ([[Rutas estáticas]])
- **R0** → redes 50/60/70/80 vía `192.168.0.2` (R1)
- **R1** → redes 10/20/30/40 vía `192.168.0.1` (R0)

## Switches (uplink trunk en Gig0/1)
| Switch | Router | VLANs | Fa0/1-12 | Fa0/13-24 |
|---|---|---|---|---|
| SW2 | R0 | 10, 22 | VLAN 10 | VLAN 22 |
| SW3 | R0 | 15, 36 | VLAN 15 | VLAN 36 |
| SW0 | R1 | 88, 69 | VLAN 88 | VLAN 69 |
| SW1 | R1 | 76, 99 | VLAN 76 | VLAN 99 |

> [!note] Caso real resuelto en esta topología
> PC en `169.254.124.x` (APIPA) en SW de VLAN 69 → DHCP había fallado. Ver [[APIPA 169.254]].
> El ping daba `Reply from 192.168.60.1: Destination host unreachable` → ver [[Destination host unreachable]].
