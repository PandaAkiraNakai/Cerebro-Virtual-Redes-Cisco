---
aliases: [Port-security err-disabled, err-disabled, Secure-shutdown]
tags: [cisco, diagnóstico, switch, seguridad]
---

# 🩺 Puerto en err-disabled / Secure-shutdown

⬅ [[🧠 INICIO]]

> [!bug] Causa
> El puerto vio **más MACs que el `maximum`** con `violation shutdown`
> (mover cables, cambiar de PC). El puerto queda **muerto** → no pasa tráfico → DHCP falla.

## Detectar
```
show interfaces status     ! buscar "err-disabled"
show port-security         ! buscar "Secure-shutdown" o SecurityViolation > 0
```

## Reactivar el puerto
```
configure terminal
interface <Fa0/X>
 shutdown
 no shutdown
 end
```

## Prevenir (recomendado en prácticas)
Cambiar la acción de violación a `restrict` (descarta tráfico extra, NO apaga):
```
interface range FastEthernet0/1-24
 switchport port-security violation restrict
```
Ver plantilla en [[Switch VLAN y port-security]].

> [!note]
> Si tras reactivar la PC sigue sin IP, el problema puede ser otro → [[APIPA 169.254]].

---
Ver también: [[Comandos de verificación]] · [[Switch VLAN y port-security]]
