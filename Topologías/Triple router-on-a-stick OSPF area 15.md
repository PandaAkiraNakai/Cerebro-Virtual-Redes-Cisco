---
aliases: [Triple router-on-a-stick OSPF area 15, TOPO 17]
tags: [cisco, topología, vlan, ospf]
---

# Topología: triple router-on-a-stick · OSPF área 15 (TOPO 17)

⬅ [[🧠 INICIO]]

> Config completa "copiar y pegar": `~/Desktop/Configuracion-Topo-17.html`
> Origen: captura `~/Desktop/Topo 17.png` + `~/Desktop/TOPO 17.pkt`
> Usa: [[Router-on-a-stick]] · [[Enlace WAN]] · [[DHCP]] · [[OSPF]] · [[Switch VLAN y port-security]] · [[Protección de acceso]]

3× ISR4331 en **cadena** unidos por WAN /30, cada router con su switch 2960 (3 VLANs c/u).
Enrutamiento **dinámico con OSPF en área 15** (NO área 0), en vez de [[Rutas estáticas]].

```
[SW0]──Gig0/1                                              Gig0/1──[SW2]
 vlan 10/20/33                                              vlan 90/91/92
     │                                                            │
   [R0]═══192.168.0.0/30═══[R1]═══192.168.4.0/30═══[R2]
                            │ Gig0/0/2
                         [SW1] vlan 12/22/30          OSPF AREA 15
```

## Enlaces WAN ([[Enlace WAN]])
- R0 `192.168.0.1/30` (Gig0/0/0) ↔ R1 `192.168.0.2/30` (Gig0/0/0)
- R1 `192.168.4.1/30` (Gig0/0/1) ↔ R2 `192.168.4.2/30` (Gig0/0/1)

## Router0 (R0) — sub-ifaces en Gig0/0/1, WAN en Gig0/0/0
| VLAN | dot1Q | Red | Gateway | Pool | Switch |
|---|---|---|---|---|---|
| 10 | g0/0/1.10 | 192.168.10.0/24 | 192.168.10.1 | VLAN10 | SW0 |
| 20 | g0/0/1.20 | 192.168.20.0/24 | 192.168.20.1 | VLAN20 | SW0 |
| 33 | g0/0/1.33 | 192.168.30.0/24 | 192.168.30.1 | VLAN33 | SW0 |

## Router1 (R1) — sub-ifaces en Gig0/0/2, WAN en Gig0/0/0 y Gig0/0/1
| VLAN | dot1Q | Red | Gateway | Pool | Switch |
|---|---|---|---|---|---|
| 12 | g0/0/2.12 | 192.168.11.0/24 | 192.168.11.1 | VLAN12 | SW1 |
| 22 | g0/0/2.22 | 192.168.22.0/24 | 192.168.22.1 | VLAN22 | SW1 |
| 30 | g0/0/2.30 | 192.168.33.0/24 | 192.168.33.1 | VLAN30 | SW1 |

## Router2 (R2) — sub-ifaces en Gig0/0/0, WAN en Gig0/0/1
| VLAN | dot1Q | Red | Gateway | Pool | Switch |
|---|---|---|---|---|---|
| 90 | g0/0/0.90 | 192.168.90.0/24 | 192.168.90.1 | VLAN90 | SW2 |
| 91 | g0/0/0.91 | 192.168.110.0/24 | 192.168.110.1 | VLAN91 | SW2 |
| 92 | g0/0/0.92 | 192.168.92.0/24 | 192.168.92.1 | VLAN92 | SW2 |

> [!warning] VLANs trampa (número ≠ red)
> El `encapsulation dot1Q` usa el número de VLAN, pero la IP es la red del cartel:
> - SW0: vlan **33** → red 192.168.**30**.0
> - SW1: vlan **30** → red 192.168.**33**.0
> - SW2: vlan **91** → red 192.168.**110**.0

## OSPF área 15 ([[OSPF]])
Proceso `1` en los 3 routers, todo en `area 15`. Reemplaza a las rutas estáticas.
| Router | router-id | Redes anunciadas |
|---|---|---|
| R0 | 1.1.1.1 | 192.168.0.0/30 + 10/20/30 |
| R1 | 2.2.2.2 | 192.168.0.0/30 + 192.168.4.0/30 + 11/22/33 |
| R2 | 3.3.3.3 | 192.168.4.0/30 + 90/110/92 |

> Wildcards: /30 → `0.0.0.3`, /24 → `0.0.0.255`. R1 anuncia **ambos** enlaces WAN.

## Switches (uplink trunk en Gig0/1)
| Switch | Router | VLANs | Fa0/1-8 | Fa0/9-16 | Fa0/17-24 |
|---|---|---|---|---|---|
| SW0 | R0 | 10, 20, 33 | VLAN 10 | VLAN 20 | VLAN 33 |
| SW1 | R1 | 12, 22, 30 | VLAN 12 | VLAN 22 | VLAN 30 |
| SW2 | R2 | 90, 91, 92 | VLAN 90 | VLAN 91 | VLAN 92 |

> [!note] Verificación
> `show ip ospf neighbor` (vecinos FULL: R1 debe ver a R0 y a R2) · `show ip route ospf` (rutas con **O**) ·
> entre VLANs de distintos routers el tráfico cruza por OSPF, sin un solo `ip route`.

---
Relacionado: [[OSPF]] · [[Router-on-a-stick]] · [[Enlace WAN]] · [[DHCP]] · [[Switch VLAN y port-security]] · [[Doble router-on-a-stick 8 VLANs]]
