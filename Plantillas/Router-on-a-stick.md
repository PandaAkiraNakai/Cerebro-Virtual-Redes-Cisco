---
aliases: [Router-on-a-stick, Inter-VLAN, Subinterfaces, dot1Q]
tags: [cisco, plantilla, router, vlan]
---

# Router-on-a-stick (Inter-VLAN)

⬅ [[🧠 INICIO]] · parte de [[Orden de configuración]] (paso 2a)

Un router enruta entre VLANs usando **subinterfaces** con encapsulación `dot1Q`.

```
enable
configure terminal
hostname <R#>
interface <Gig-física>
 no shutdown
 exit
interface <Gig-física>.<VLAN_ID>
 encapsulation dot1Q <VLAN_ID>
 ip address <gateway_VLAN> 255.255.255.0
 exit
! ... repetir un subinterface por cada VLAN ...
```

## Reglas
- `encapsulation dot1Q <VLAN_ID>` **debe coincidir** con la VLAN del trunk del switch
  ([[Switch VLAN y port-security]]). Si no coinciden → no hay inter-VLAN.
- El IP de la subinterface es el **default-gateway** de esa VLAN (las PCs lo usan).
- El número de subinterface puede ser cualquiera; por claridad usar `= VLAN_ID`.
- Hacé `no shutdown` en la interfaz **física**; las subinterfaces lo heredan.

> [!example] Ejemplo
> ```
> interface GigabitEthernet0/0/0.10
>  encapsulation dot1Q 10
>  ip address 192.168.10.1 255.255.255.0
> ```

---
Relacionado: [[DHCP]] · [[Enlace WAN]] · [[Rutas estáticas]] · [[Doble router-on-a-stick 8 VLANs]]
