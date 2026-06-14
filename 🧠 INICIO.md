---
aliases: [Inicio, Home, MOC, Cerebro]
tags: [moc, cisco, redes]
cssclass: dashboard
---

# 🧠 Cerebro — Redes Cisco

> [!info] Qué es esto
> **Vault de Obsidian** de referencia para configurar topologías Cisco (Packet Tracer).
> En futuras sesiones el usuario dice *"hazme esto"* y Claude lee este vault para saber
> el estilo, las plantillas y el manual de diagnóstico.
> 📍 `~/Desktop/Cerebro-Redes-Cisco/`

## 🗺️ Mapa del vault

### Fundamentos
- [[Convenciones]] — idioma, contraseñas estándar, nombres, direccionamiento, formato de entrega
- [[Orden de configuración]] — el workflow maestro paso a paso

### 🧩 Plantillas (copiar y rellenar `<placeholders>`)
- [[Protección de acceso]] 🔒
- [[Router-on-a-stick]]
- [[Enlace WAN]]
- [[DHCP]]
- [[Rutas estáticas]]
- [[OSPF]] — enrutamiento dinámico (alternativa a rutas estáticas)
- [[Switch VLAN y port-security]]

### 🌐 Topologías
- [[Doble router-on-a-stick 8 VLANs]] — la topología actual de referencia
- [[Triple router-on-a-stick OSPF area 15]] — TOPO 17: 3 routers en cadena, WAN /30, OSPF área 15

### 🩺 Diagnóstico
- [[APIPA 169.254]] — DHCP falló
- [[Destination host unreachable]]
- [[Port-security err-disabled]]
- [[Comandos de verificación]]

### 📌 Otros
- [[Reglas frecuentes]] — errores típicos a recordar

---

## 🚀 Cómo usa Claude este cerebro
1. Lee [[Convenciones]] y [[Orden de configuración]].
2. Arma la config con las notas de **Plantillas**.
3. Entrega en **HTML "copiar y pegar"** (estilo en [[Convenciones]]).
4. Ante un problema → carpeta **Diagnóstico**.
5. Mantiene el vault actualizado cuando surge una nueva preferencia.

> [!tip] Para abrir
> Abrí la carpeta `Cerebro-Redes-Cisco` como **vault** en Obsidian (Open folder as vault).
