---
aliases: [Protección de acceso, Passwords, Seguridad de acceso]
tags: [cisco, plantilla, seguridad]
---

# 🔒 Protección de acceso

⬅ [[🧠 INICIO]] · parte de [[Orden de configuración]] (paso 3)

Igual en **TODOS los equipos** (routers y switches). Contraseñas en [[Convenciones]].

```
enable
configure terminal
enable secret class
service password-encryption
line console 0
 password cisco
 login
 exit
line vty 0 15
 password cisco
 login
 exit
end
copy running-config startup-config
```

## Qué hace cada línea
| Comando | Efecto |
|---|---|
| `enable secret class` | protege el modo privilegiado (`#`) — pedirá `class` |
| `service password-encryption` | encripta TODAS las claves en el running-config |
| `line console 0` + `password`/`login` | clave al entrar por consola |
| `line vty 0 15` + `password`/`login` | clave al entrar por Telnet/SSH (remoto) |

> [!warning] No te bloquees
> Tras aplicar: `enable` pide `class`; consola/VTY piden `cisco`.
> Verificá con `show running-config` (las claves aparecen como `7 08...`).

## 🚫 Variante: SIN SSH ni Telnet (acceso remoto)
> Preferencia del usuario (2026-06-01): a veces pide **toda la config EXCEPTO SSH/Telnet**.
> En ese caso, en TODOS los equipos:
> - **Omitir por completo** el bloque `line vty 0 15` (es el acceso remoto Telnet/SSH).
> - **No** poner `ip domain-name`, `crypto key generate rsa`, `username … secret`, ni `transport input ssh/telnet`.
> - Conservar igual: `enable secret class`, `service password-encryption`, `line console 0`.

```
enable
configure terminal
enable secret class
service password-encryption
line console 0
 password cisco
 login
 exit
end
copy running-config startup-config
```

---
Relacionado: [[Switch VLAN y port-security]] · [[Comandos de verificación]]
