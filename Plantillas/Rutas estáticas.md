---
aliases: [Rutas estáticas, ip route, Static routes]
tags: [cisco, plantilla, routing]
---

# Rutas estáticas

⬅ [[🧠 INICIO]] · parte de [[Orden de configuración]] (paso 2d)

Un router solo conoce sus **redes directamente conectadas**. Toda red detrás de otro
router necesita una ruta estática (o un protocolo dinámico).

```
ip route <red_destino> <máscara> <próximo_salto>
```

- `<próximo_salto>` = IP del router vecino por donde se llega ([[Enlace WAN]]).

> [!example] Doble router
> ```
> ! En R0, para alcanzar las redes de R1:
> ip route 192.168.50.0 255.255.255.0 192.168.0.2
> ip route 192.168.60.0 255.255.255.0 192.168.0.2
> ! En R1, para alcanzar las redes de R0:
> ip route 192.168.10.0 255.255.255.0 192.168.0.1
> ```

> [!bug] Síntoma de ruta faltante
> `Reply from <gateway>: Destination host unreachable` → ver [[Destination host unreachable]].

Verificar con `show ip route` ([[Comandos de verificación]]).

---
Relacionado: [[Enlace WAN]] · [[Destination host unreachable]] · [[Doble router-on-a-stick 8 VLANs]]
