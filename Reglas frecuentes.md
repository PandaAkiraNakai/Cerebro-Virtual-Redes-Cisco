---
aliases: [Reglas frecuentes, Errores típicos, Checklist]
tags: [cisco, reglas, checklist]
---

# 📌 Reglas y errores frecuentes

⬅ [[🧠 INICIO]]

- [ ] `encapsulation dot1Q <id>` del router **= VLAN** del trunk del switch.
      Si no coinciden → no hay inter-VLAN. ([[Router-on-a-stick]] · [[Switch VLAN y port-security]])
- [ ] El **gateway** de cada PC = IP de la subinterface del router de su VLAN.
- [ ] Router con subinterfaces: `no shutdown` en la interfaz **física** (las sub heredan).
- [ ] Toda red **NO** directamente conectada necesita **ruta estática**. ([[Rutas estáticas]])
- [ ] `ip dhcp excluded-address` para no entregar el gateway ni IPs de servidores fijos. ([[DHCP]])
- [ ] **Guardar** siempre: `copy running-config startup-config` (si no, se pierde al reiniciar).
- [ ] Con `enable secret class`, para entrar a `#` se pide `class`; consola/VTY piden `cisco`. ([[Protección de acceso]])
- [ ] `violation restrict` en vez de `shutdown` para no morir por port-security en prácticas. ([[Port-security err-disabled]])
      ⚠ PERO si el **diagrama/consigna dice explícito `violation shutdown`**, respetá el diagrama (es requisito).
- [ ] Si el usuario pide **"todo MENOS SSH/Telnet"** → omitir el bloque `line vty 0 15` (y nada de `ip domain-name`/`crypto key`/`transport input`). Ver variante en [[Protección de acceso]].
- [ ] Los `show` van en `#`, no en `(config)#`. `ipconfig`/`ping` van en la PC. ([[Comandos de verificación]])
- [ ] El uplink switch→router va en **trunk**; los puertos de PC en **access**.

> [!summary] Orden mental rápido
> hostname → red (sub-if → WAN → DHCP → rutas / VLANs → trunk → access → port-sec)
> → 🔒 protección → guardar. Detalle en [[Orden de configuración]].
