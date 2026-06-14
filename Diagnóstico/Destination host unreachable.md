---
aliases: [Destination host unreachable, host unreachable]
tags: [cisco, diagnóstico, routing]
---

# 🩺 "Destination host unreachable"

⬅ [[🧠 INICIO]]

```
Reply from <gateway>: Destination host unreachable.
```

> [!info] Qué significa
> El **router te responde** (tu PC SÍ llega a su gateway), pero el router **no tiene ruta**
> hacia el destino, o el destino tiene una IP inválida.

## Causas y soluciones
| Causa | Solución |
|---|---|
| Falta una **ruta estática** a esa red | agregar `ip route ...` → [[Rutas estáticas]] |
| Estás pingeando una IP **APIPA** (`169.254.x.x`) | la PC destino no tomó DHCP → [[APIPA 169.254]] |
| El destino realmente está apagado/desconectado | revisar el equipo destino |

> [!tip] Diferencia clave
> - `Destination host unreachable` desde el **gateway** = problema de **ruteo** (tu lado llega al router).
> - `Request timed out` = el paquete se fue pero nadie respondió (destino caído o sin ruta de vuelta).

Verificar la tabla de rutas con `show ip route` → [[Comandos de verificación]].

---
Ver también: [[Rutas estáticas]] · [[APIPA 169.254]]
