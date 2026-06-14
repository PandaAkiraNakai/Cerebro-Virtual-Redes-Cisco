---
aliases: [DHCP, Pool DHCP, Servidor DHCP]
tags: [cisco, plantilla, dhcp]
---

# DHCP en el router (un pool por VLAN)

⬅ [[🧠 INICIO]] · parte de [[Orden de configuración]] (paso 2c)

```
ip dhcp excluded-address <gateway_VLAN>       ! excluir gateway (y servidores fijos)
ip dhcp pool <NOMBRE_POOL>
 network <red_VLAN> 255.255.255.0
 default-router <gateway_VLAN>
 dns-server 8.8.8.8
 exit
```

## Reglas
- `network` y `default-router` deben coincidir con la VLAN/subinterface ([[Router-on-a-stick]]).
- `default-router` = IP de la subinterface = gateway que usan las PCs.
- Excluí el gateway con `ip dhcp excluded-address` para que no se entregue a una PC.
- DNS por defecto: `8.8.8.8` (ver [[Convenciones]]).

> [!example]
> ```
> ip dhcp excluded-address 192.168.10.1
> ip dhcp pool VLAN10
>  network 192.168.10.0 255.255.255.0
>  default-router 192.168.10.1
>  dns-server 8.8.8.8
> ```

> [!bug] Si una PC queda en 169.254.x.x
> El DHCP falló → ver [[APIPA 169.254]].

---
Relacionado: [[Router-on-a-stick]] · [[APIPA 169.254]]
