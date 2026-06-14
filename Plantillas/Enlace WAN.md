---
aliases: [Enlace WAN, Punto a punto, /30, Enlace entre routers]
tags: [cisco, plantilla, router, wan]
---

# Enlace WAN punto a punto (/30)

⬅ [[🧠 INICIO]] · parte de [[Orden de configuración]] (paso 2b)

Conecta dos routers con una red `/30` (`255.255.255.252` = solo 2 hosts útiles).

```
interface <Gig-física-WAN>
 ip address 192.168.0.1 255.255.255.252   ! .2 en el otro router
 no shutdown
 exit
```

| Router | IP WAN |
|---|---|
| R0 | `192.168.0.1/30` |
| R1 | `192.168.0.2/30` |

> [!note]
> Tras tener el enlace, cada router solo conoce sus redes directas.
> Para alcanzar las redes del OTRO router hacen falta [[Rutas estáticas]].

---
Relacionado: [[Router-on-a-stick]] · [[Rutas estáticas]] · [[Doble router-on-a-stick 8 VLANs]]
