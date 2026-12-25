---
aliases: [Orden de configuración, Workflow, Pasos]
tags: [cisco, workflow]
---

# Orden de configuración (workflow maestro)

⬅ Volver a [[🧠 INICIO]]

Para **cada equipo**, en este orden:

```
1º  hostname
2º  config funcional:
      · Router → interfaces físicas (no shutdown) → subinterfaces dot1Q → IP
                 → enlace WAN → DHCP → rutas estáticas
      · Switch → VLANs → trunk(s) → puertos de acceso → port-security
3º  protección 🔒
4º  guardar
```

## Paso a paso

| #   | Paso                                              | Nota                                      |
| --- | ------------------------------------------------- | ----------------------------------------- |
| 1   | `hostname`                                        | ver nombres en [[Convenciones]]           |
| 2a  | Router: subinterfaces + IP                        | [[Router-on-a-stick]]                     |
| 2b  | Router: enlace entre routers                      | [[Enlace WAN]]                            |
| 2c  | Router: servidor DHCP                             | [[DHCP]]                                  |
| 2d  | Router: rutas a redes ajenas                      | [[Rutas estáticas]] o, dinámico, [[OSPF]] |
| 2e  | Switch: VLANs, trunk, acceso, seguridad de puerto | [[Switch VLAN y port-security]]           |
| 3   | Protección de acceso                              | [[Protección de acceso]]                  |
| 4   | `copy running-config startup-config`              | si no, se pierde al reiniciar             |

> [!important] Regla de oro
> **Primero conectividad, después seguridad.** Si ponés la seguridad antes y algo falla,
> no sabés si el problema es de red o de password.

---
Relacionado: [[Convenciones]] · [[Reglas frecuentes]]
