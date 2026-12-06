# Lab 04 — WAN entre sucursales + VPN site-to-site IPsec

Este laboratorio tiene dos partes: primero conecto dos sucursales por **WAN** y les doy salida a Internet. Después protejo la comunicación entre sedes con una **VPN IPsec**.

---

## Parte A — WAN entre sucursales

### 🗺️ Topología
![Topología WAN](./evidencias/01-topologia-wan.png)

| Segmento | Red |
|---|---|
| LAN Sucursal A | 192.168.1.0/24 |
| LAN Sucursal B | 192.168.2.0/24 |
| Enlace serial A ↔ B | 10.0.0.0/30 |
| Enlace Sucursal A ↔ ISP | 200.100.100.0/30 |
| "Internet" simulado | 8.8.8.8 (loopback del ISP) |

### ⚙️ Configuración clave (R1 – Sucursal A)
```
interface Serial0/0/0
 ip address 10.0.0.1 255.255.255.252
 no shutdown
ip route 192.168.2.0 255.255.255.0 10.0.0.2
ip route 0.0.0.0 0.0.0.0 200.100.100.1
```

### ✅ Verificación
| Enlace serial | Ping entre sucursales | Salida a Internet |
|---|---|---|
| ![Serial](./evidencias/02-enlace-serial.png) | ![Sucursales](./evidencias/03-ping-entre-sucursales.png) | ![Internet](./evidencias/04-salida-internet.png) |

Tabla de rutas de R1: redes conectadas, la ruta estática a la Sucursal B y el *gateway of last resort* hacia el ISP.

![Rutas](./evidencias/05-tabla-enrutamiento-r1.png)

---

## Parte B — VPN site-to-site con IPsec

### 🗺️ Topología
![Topología VPN](./evidencias/06-topologia-vpn.png)

| Sede | LAN | IP pública del router |
|---|---|---|
| R1-A | 192.168.10.0/24 | 200.10.10.2 |
| R2-B | 192.168.20.0/24 | 200.10.10.3 |

### ⚙️ Configuración (R1-A)
```
! 1. Tráfico que se va a proteger
access-list 110 permit ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255

! 2. Fase 1 – ISAKMP: autenticación y canal seguro
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 5
crypto isakmp key <clave> address 200.10.10.3

! 3. Fase 2 – IPsec: cómo se cifran los datos
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac

! 4. Crypto map aplicado en la interfaz pública
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 200.10.10.3
 set transform-set VPN-SET
 match address 110
interface GigabitEthernet0/1
 crypto map VPN-MAP
```
R2-B lleva la configuración en espejo: la ACL invertida y el peer 200.10.10.2.

### ✅ Verificación
![Ping con VPN](./evidencias/07-ping-entre-sedes-con-vpn.png)

`show crypto isakmp sa`, `show crypto ipsec sa` y `show crypto map` en los dos routers: peer, ACL 110, transform-set VPN-SET y crypto map en G0/1.

![Crypto](./evidencias/08-verificacion-crypto-ipsec.png)

### 🔍 Con VPN y sin VPN
- **Sin VPN:** en el modo simulación se veía todo el paquete ICMP, con las IPs internas de las PCs y su contenido, como una carta abierta.
- **Con VPN:** el paquete viaja como **ESP cifrado** y solo se ven las IPs públicas de los routers. Si alguien lo intercepta, no puede leerlo ni modificarlo sin que se note.
- Los primeros pings pierden uno o dos paquetes mientras se negocia el túnel (Fase 1 y Fase 2). Después la comunicación queda estable.

## 🧠 Lo que aprendí
Una WAN con rutas estáticas conecta las sedes, pero el tráfico viaja en claro por un medio que no controlamos. Con IPsec cada pieza tiene su función: la ACL define *qué* se protege, ISAKMP *cómo* se autentican los extremos, el transform-set *cómo* se cifra y el crypto map lo une todo en la interfaz. Así se logra **confidencialidad, integridad y autenticación** sobre Internet.

---

[⬅️ Volver al índice](../README.md)
