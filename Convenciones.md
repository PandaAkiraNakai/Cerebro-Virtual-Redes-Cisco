---
aliases: [Convenciones, Estilo, Preferencias]
tags: [cisco, convenciones]
---

# Convenciones del usuario

⬅ Volver a [[🧠 INICIO]]

## Idioma y tono
- Español neutro con tuteo, cercano y directo. Explicar el **porqué**, no solo el comando.

## 🔑 Contraseñas estándar
> De la *Guía de Configuración Básica*. Usadas en [[Protección de acceso]].

| Acceso | Contraseña |
|---|---|
| `enable secret` (modo privilegiado) | `class` |
| Consola (`line console 0`) | `cisco` |
| VTY / remoto (`line vty 0 15`) | `cisco` |
| Encriptación | `service password-encryption` (siempre) |

## 🏷️ Nombres de equipos (hostname)
- Routers → `R0`, `R1`, … (coinciden con la etiqueta de Packet Tracer)
- Switches → `SW0`, `SW1`, `SW2`, … (coinciden con la etiqueta de Packet Tracer)

## 🔢 Direccionamiento típico
- LAN por VLAN: `192.168.X0.0/24`, gateway `.1`
- Enlace entre routers (WAN /30): `192.168.0.0/30` → ver [[Enlace WAN]]
- DNS por defecto en DHCP: `8.8.8.8`

## 🎨 Formato de entrega preferido
- **HTML "copiar y pegar"**, tema oscuro synthwave:
  - fondo `#0d0221`, cian `#00ffff`, violeta `#bd00ff`, verde `#00ff9c`
  - un `<h2>` por equipo, cada bloque con botón **copiar**
- Ejemplo vivo: `~/Desktop/Configuracion-Topologia-InterVLAN.html`

---
Relacionado: [[Orden de configuración]] · [[Reglas frecuentes]]
