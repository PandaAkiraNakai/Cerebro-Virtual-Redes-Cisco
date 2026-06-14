---
aliases: [Comandos de verificación, show commands, Verificación]
tags: [cisco, diagnóstico, comandos]
---

# 🩺 Comandos de verificación

⬅ [[🧠 INICIO]]

> [!important] Dónde se ejecutan
> Los `show` van en modo **privilegiado** (`#`), **no** en `(config)#`.
> `ipconfig` / `ping` / `tracert` van en la **PC**, no en el equipo Cisco.

| Comando | Para qué |
|---|---|
| `show ip interface brief` | IPs y estado up/down de interfaces (router) |
| `show interfaces status` | estado, VLAN y conexión de cada puerto (switch) |
| `show port-security` | violaciones y puertos en secure-shutdown → [[Port-security err-disabled]] |
| `show ip route` | tabla de rutas — ¿está la red destino? → [[Rutas estáticas]] |
| `show running-config` | config actual (claves encriptadas con `7 ...`) → [[Protección de acceso]] |
| `show vlan brief` | qué puertos están en cada VLAN |
| `show interfaces trunk` | qué VLANs pasan por los trunks |
| `ping <ip>` (en la PC) | conectividad básica |
| `tracert <ip>` (en la PC) | por dónde viaja el paquete |
| `ipconfig` (en la PC) | ver IP asignada → [[APIPA 169.254]] |

> [!tip] Salir de config para hacer show
> ```
> end          ! de (config)# a #
> show ...
> ```

---
Ver también: [[APIPA 169.254]] · [[Destination host unreachable]] · [[Port-security err-disabled]]
