---
aliases: [OSPF, router ospf, Enrutamiento dinámico, Open Shortest Path First]
tags: [cisco, plantilla, routing, ospf]
---

# OSPF — Open Shortest Path First

⬅ [[🧠 INICIO]] · alternativa dinámica al paso 2d de [[Orden de configuración]]

OSPF es un protocolo de enrutamiento **dinámico**: los routers se "avisan" sus redes
entre sí y arman solos la tabla de rutas. Reemplaza a las [[Rutas estáticas]] cuando hay
muchas redes y no querés cargar cada `ip route` a mano.

- **Tipo:** link-state (estado de enlace), algoritmo **Dijkstra/SPF**.
- **Métrica:** costo, según el ancho de banda (a más BW, menos costo).
- **Áreas:** el **área 0** es el backbone; en topologías chicas todo va en `area 0`.

```
router ospf <id-proceso>
 router-id <X.X.X.X>
 network <red> <wildcard> area 0
 network <red> <wildcard> area 0
```

> [!important] Wildcard, no máscara
> OSPF usa **wildcard** (máscara invertida), no la máscara normal.
> `/24` → `0.0.0.255` · `/30` → `0.0.0.3` · `/32` → `0.0.0.0`.
> Regla rápida: `255 − octeto de la máscara`.

| Comando | Significado |
|---|---|
| `router ospf 1` | Inicia OSPF con ID de proceso **1** (es local, no tiene que coincidir entre routers). |
| `router-id 1.1.1.1` | Identificador único del router en el dominio. Fijalo siempre, no lo dejes automático. |
| `network … area 0` | Activa OSPF en las interfaces de esa red y las mete al área 0. |

## Ejemplo sobre la topología de referencia

Misma topología que [[Doble router-on-a-stick 8 VLANs]], pero con OSPF **en lugar** de rutas estáticas.

> [!example] R0 (anuncia sus 4 LAN + el enlace WAN)
> ```
> router ospf 1
>  router-id 1.1.1.1
>  network 192.168.0.0 0.0.0.3 area 0
>  network 192.168.10.0 0.0.0.255 area 0
>  network 192.168.20.0 0.0.0.255 area 0
>  network 192.168.30.0 0.0.0.255 area 0
>  network 192.168.40.0 0.0.0.255 area 0
> ```

> [!example] R1 (anuncia sus 4 LAN + el enlace WAN)
> ```
> router ospf 1
>  router-id 2.2.2.2
>  network 192.168.0.0 0.0.0.3 area 0
>  network 192.168.50.0 0.0.0.255 area 0
>  network 192.168.60.0 0.0.0.255 area 0
>  network 192.168.70.0 0.0.0.255 area 0
>  network 192.168.80.0 0.0.0.255 area 0
> ```

Con esto cada router aprende solo las redes del otro vía `192.168.0.x` ([[Enlace WAN]]),
sin un solo `ip route`.

> [!tip] No anuncies de más
> En las subinterfaces que dan a las PC podés agregar `passive-interface` para que OSPF
> no mande "hellos" hacia las LAN (no hay routers ahí). Optativo en Packet Tracer.

## Verificación

```
show ip ospf neighbor     ! ¿los routers se ven como vecinos? estado FULL
show ip route ospf        ! rutas aprendidas (aparecen con O)
show ip protocols         ! confirma que OSPF corre y qué redes anuncia
```

Ver también [[Comandos de verificación]]. En `show ip route`, las rutas de OSPF
se marcan con **`O`** (las estáticas con `S`, las directas con `C`).

> [!bug] No levantan los vecinos
> Si `show ip ospf neighbor` está vacío:
> - el enlace WAN no está `up` → revisá `no shutdown` ([[Enlace WAN]]);
> - dos `router-id` iguales → cada router debe tener el suyo;
> - la `wildcard` del `network` no cubre la IP de la interfaz.

## OSPF vs. rutas estáticas

| | [[Rutas estáticas]] | OSPF |
|---|---|---|
| Configuración | una `ip route` por red ajena | `network` por red propia, se propaga solo |
| Escala | tedioso con muchas redes | cómodo, se adapta solo |
| Caída de enlace | no recalcula | recalcula ruta alternativa solo |
| Cuándo usar | topología chica y fija | varias redes / quieren dinámico |

---
Relacionado: [[Rutas estáticas]] · [[Enlace WAN]] · [[Doble router-on-a-stick 8 VLANs]] · [[Comandos de verificación]] · [[Orden de configuración]]
