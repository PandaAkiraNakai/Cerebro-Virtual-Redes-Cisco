<div align="center">

# `> CEREBRO_VIRTUAL.cisco`

### `// cisco-ios · vlan · ospf · dhcp · packet-tracer //`

![Obsidian](https://img.shields.io/badge/-Obsidian-0d0221?style=for-the-badge&logo=obsidian&logoColor=bd00ff)
![Cisco](https://img.shields.io/badge/-Cisco%20IOS-0d0221?style=for-the-badge&logo=cisco&logoColor=00ffff)
![Packet Tracer](https://img.shields.io/badge/-Packet%20Tracer-0d0221?style=for-the-badge&logoColor=ff0080)
![VLAN](https://img.shields.io/badge/-VLAN-0d0221?style=for-the-badge&logoColor=bd00ff)
![OSPF](https://img.shields.io/badge/-OSPF-0d0221?style=for-the-badge&logoColor=00ffff)
![DHCP](https://img.shields.io/badge/-DHCP-0d0221?style=for-the-badge&logoColor=ff0080)
![Markdown](https://img.shields.io/badge/-Markdown-0d0221?style=for-the-badge&logo=markdown&logoColor=ffffff)

</div>

---

**Vault de Obsidian** con plantillas y manuales operativos para configurar **topologías Cisco en Packet Tracer**: protección de acceso, router-on-a-stick, enlaces WAN, DHCP, enrutamiento estático y **OSPF**, switches con VLAN + port-security. Incluye **topologías de referencia** ya resueltas y un **manual de diagnóstico** para los errores más típicos del laboratorio.

<!-- profile-excerpt -->
Vault Obsidian de **configuración Cisco IOS** — 13 notas centradas en práctica con **Packet Tracer**: plantillas reutilizables (**Router-on-a-stick**, **OSPF**, **DHCP**, port-security, enlace WAN, rutas estáticas), topologías de referencia (doble y triple router-on-a-stick con OSPF área 15) y manual de diagnóstico (APIPA, host unreachable, err-disabled). Cada plantilla se copia y se rellenan los `<placeholders>`. `// cisco-ios · vlan · ospf · packet-tracer`
<!-- /profile-excerpt -->

> El punto de entrada del vault es la nota índice **`🧠 INICIO`**, que enlaza y organiza todo el conocimiento. El README queda fuera del grafo de Obsidian a propósito.

## `> tree ./`

### Fundamentos

| Nota | Contenido |
|------|-----------|
| [`Convenciones`](./Convenciones.md) | Idioma, contraseñas estándar, hostnames (`R0`, `SW0`), direccionamiento típico por VLAN, formato de entrega |
| [`Orden de configuración`](./Orden%20de%20configuraci%C3%B3n.md) | El workflow maestro paso a paso: del cable al `ping` final |
| [`Reglas frecuentes`](./Reglas%20frecuentes.md) | Errores típicos a recordar — checklist anti-tropezones |

### 🧩 Plantillas (copiar y rellenar `<placeholders>`)

| Plantilla | Para qué |
|-----------|----------|
| [`Protección de acceso`](./Plantillas/Protecci%C3%B3n%20de%20acceso.md) | `enable secret`, consola, VTY, `service password-encryption`, banners |
| [`Router-on-a-stick`](./Plantillas/Router-on-a-stick.md) | Inter-VLAN routing por subinterfaces dot1Q |
| [`Switch VLAN y port-security`](./Plantillas/Switch%20VLAN%20y%20port-security.md) | Definir VLANs, asignar puertos de acceso, trunk al router, port-security |
| [`Enlace WAN`](./Plantillas/Enlace%20WAN.md) | Enlace serial/ethernet /30 entre routers |
| [`DHCP`](./Plantillas/DHCP.md) | Pool DHCP en el router con DNS, gateway, exclusiones |
| [`Rutas estáticas`](./Plantillas/Rutas%20est%C3%A1ticas.md) | `ip route` para topologías chicas |
| [`OSPF`](./Plantillas/OSPF.md) | Enrutamiento dinámico link-state — alternativa a estáticas |

### 🌐 Topologías de referencia

| Topología | Lo que demuestra |
|-----------|------------------|
| [`Doble router-on-a-stick · 8 VLANs`](./Topolog%C3%ADas/Doble%20router-on-a-stick%208%20VLANs.md) | Dos routers, dos switches, inter-VLAN dot1Q + rutas estáticas |
| [`Triple router-on-a-stick · OSPF área 15`](./Topolog%C3%ADas/Triple%20router-on-a-stick%20OSPF%20area%2015.md) | Tres routers en cadena, enlaces WAN /30, OSPF área única (15) |

### 🩺 Diagnóstico

| Síntoma | Qué revisar |
|---------|-------------|
| [`APIPA 169.254`](./Diagn%C3%B3stico/APIPA%20169.254.md) | El cliente no encontró DHCP — chequeo del pool, del relay, del switch |
| [`Destination host unreachable`](./Diagn%C3%B3stico/Destination%20host%20unreachable.md) | Capa 2 / capa 3 / ARP / rutas — orden de inspección |
| [`Port-security err-disabled`](./Diagn%C3%B3stico/Port-security%20err-disabled.md) | El puerto se apagó solo — cómo levantarlo y por qué pasó |
| [`Comandos de verificación`](./Diagn%C3%B3stico/Comandos%20de%20verificaci%C3%B3n.md) | Catálogo de `show` y `debug` por capa |

## `> ./open.sh`

```bash
git clone https://github.com/PandaAkiraNakai/Cerebro-Virtual-Redes-Cisco.git
```

Abre la carpeta como vault en [Obsidian](https://obsidian.md) — *File → Open folder as vault* — y arranca por la nota **`🧠 INICIO`**. Activa la vista de **grafo** para navegar las conexiones entre plantillas, topologías y diagnóstico.

## `> ./workflow.sh`

```
Convenciones  ─┐
               ├─►  Plantillas  ─►  Topología armada  ─►  ping ✅
Orden config. ─┘                              │
                                              ▼
                                      Reglas frecuentes
                                              │
                                  ┌───────────┴───────────┐
                                  ▼                       ▼
                            ¿Algo falla?            ¿Todo verde?
                                  │                       │
                                  ▼                       ▼
                             Diagnóstico           Siguiente topología
```

Cada plantilla está diseñada para ser **autocontenida**: tiene su contexto, su lista de placeholders y su bloque de configuración listo para pegar en el CLI del router/switch.

---

<div align="center">

```
> exit 0 // jacked out
```

</div>
