---
aliases: [Switch VLAN y port-security, VLANs, Trunk, Port-security]
tags: [cisco, plantilla, switch, vlan, seguridad]
---

# Switch — VLANs + trunk + acceso + port-security

⬅ [[🧠 INICIO]] · parte de [[Orden de configuración]] (paso 2e)

```
enable
configure terminal
hostname <SW#>
vlan <VLAN_ID>
 name <NOMBRE_VLAN>
 exit
! ... repetir por cada VLAN ...
interface <Gig-uplink-al-router>
 switchport mode trunk
 switchport trunk allowed vlan <VLAN_A>,<VLAN_B>
 exit
interface range <rango-de-puertos>
 switchport mode access
 switchport access vlan <VLAN_ID>
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict   ! ver nota
 exit
end
copy running-config startup-config
```

## Reglas
- Las VLANs del `trunk allowed` deben coincidir con los `encapsulation dot1Q` del router
  ([[Router-on-a-stick]]).
- El uplink al router va en **trunk**; los puertos de PCs en **access**.

> [!warning] violation: shutdown vs restrict
> - `violation shutdown` → si el puerto ve más de 1 MAC, queda **err-disabled** (muerto).
>   Muy molesto en prácticas → ver [[Port-security err-disabled]].
> - `violation restrict` → descarta el tráfico extra pero **NO apaga** el puerto. ✅ recomendado
>   para topologías de práctica.

---
Relacionado: [[Router-on-a-stick]] · [[Port-security err-disabled]] · [[Protección de acceso]]
