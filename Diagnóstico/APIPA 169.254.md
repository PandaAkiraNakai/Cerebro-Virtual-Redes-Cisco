---
aliases: [APIPA 169.254, APIPA, 169.254, DHCP falló]
tags: [cisco, diagnóstico, dhcp]
---

# 🩺 PC con IP 169.254.x.x (APIPA)

⬅ [[🧠 INICIO]]

> [!bug] Significado
> El **DHCP falló** y la PC se autoasignó una dirección link-local (APIPA).
> Esa IP **no sirve** para comunicarse fuera de su segmento. La PC no tiene IP real.

## Revisar en orden
1. La PC está en **DHCP**, no en Static (Desktop → IP Configuration).
2. El **puerto del switch** no está caído ni en `err-disabled`
   (`show interfaces status`, `show port-security`) → [[Port-security err-disabled]].
3. La **subinterface del router** de esa VLAN está `up` con IP (`show ip interface brief`).
4. El **trunk** permite esa VLAN (`switchport trunk allowed vlan`) → [[Switch VLAN y port-security]].
5. El **pool DHCP** existe y `network`/`default-router` coinciden con la VLAN → [[DHCP]].

## Tras corregir
En la PC:
```
ipconfig /release
ipconfig /renew
ipconfig          ! verificar que ahora tenga 192.168.x.x
```

> [!tip]
> `ipconfig` va en la **PC**, no en el switch/router.

---
Ver también: [[Comandos de verificación]] · [[Destination host unreachable]]
