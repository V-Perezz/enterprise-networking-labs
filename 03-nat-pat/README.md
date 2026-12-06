# Lab 03 — NAT estático, dinámico y PAT

## 🎯 Objetivo
Configurar las tres formas de **NAT para IPv4** en un router de borde y comparar cuándo conviene cada una.

## 🗺️ Topología
![Topología](./evidencias/01-topologia.png)

| Elemento | Detalle |
|---|---|
| Red interna (inside) | 192.168.10.0/24: PCs y servidor 192.168.10.10 |
| Router de borde | Router0: G0/0 inside, G0/1 outside |
| Red pública (outside) | 200.50.50.0/24, con el router ISP en 200.50.50.1 |

## ⚙️ Configuración

### NAT estático: publicar el servidor
```
interface GigabitEthernet0/0
 ip nat inside
interface GigabitEthernet0/1
 ip nat outside
ip nat inside source static 192.168.10.10 200.50.50.20
```
![NAT estático](./evidencias/02-nat-estatico.png)

### NAT dinámico: pool de direcciones públicas
```
access-list 1 permit 192.168.10.0 0.0.0.255
ip nat pool PUBLIC_POOL 200.50.50.20 200.50.50.30 netmask 255.255.255.0
ip nat inside source list 1 pool PUBLIC_POOL
```
![NAT dinámico](./evidencias/03-nat-dinamico-pool.png)

### PAT (NAT overload): muchas PCs con una sola IP pública
```
no ip nat inside source list 1 pool PUBLIC_POOL
ip nat inside source list 1 interface GigabitEthernet0/1 overload
```
![PAT](./evidencias/04-pat-overload.png)

## ✅ Verificación
- `show ip nat translations`: muestra las direcciones *inside local* y *inside global*, y con PAT los puertos de cada sesión.
- `show ip nat statistics`: interfaces inside/outside, hits y uso del pool.

![Ping](./evidencias/05-pruebas-conectividad.png)

## 📊 Comparación

| Tipo | Relación | Cuándo usarlo |
|---|---|---|
| **Estático** | 1 privada ↔ 1 pública fija | Servidores que se publican hacia afuera |
| **Dinámico** | Privadas ↔ pool de públicas | Cuando hay varias públicas disponibles; si el pool se agota, los demás no salen |
| **PAT** | Muchas privadas ↔ 1 pública (por puerto) | Lo normal en empresas y hogares; aprovecha al máximo IPv4 |

## 🧠 Lo que aprendí
PAT es lo que se usa casi siempre por la escasez de IPv4, y NAT estático sigue siendo necesario para publicar servicios. También vi que NAT **no es un mecanismo de seguridad**: oculta las direcciones internas, pero el filtrado lo tienen que hacer las ACL o el firewall.

---

[⬅️ Volver al índice](../README.md)
