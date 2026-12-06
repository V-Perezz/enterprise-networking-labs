# Lab 01 — OSPFv2 de área única con redundancia

## 🎯 Objetivo
Conectar tres sedes con **OSPFv2 en el área 0** usando una topología en triángulo, y demostrar que si se cae un enlace la red **converge sola** y sigue funcionando por la otra ruta.

## 🗺️ Topología
![Topología](./evidencias/01-topologia.png)

Tres routers Cisco 2911 en triángulo. Cada uno tiene una LAN con su switch 2960 y dos PCs.

## 📋 Direccionamiento

| Dispositivo | Interfaz | Red | Rol |
|---|---|---|---|
| R1 | G0/0 | 192.168.10.0/24 | LAN sede 1 (Router ID 192.168.10.1) |
| R2 | G0/0 | 192.168.20.0/24 | LAN sede 2 (Router ID 192.168.20.1) |
| R3 | G0/0 | 192.168.30.0/24 | LAN sede 3 (Router ID 192.168.30.1) |
| R1 – R2 | G0/1 | 10.0.12.0/30 | Enlace punto a punto |
| R1 – R3 | G0/2 | 10.0.13.0/30 | Enlace punto a punto |
| R2 – R3 | G0/2 – G0/1 | 10.0.23.0/30 | Enlace punto a punto |

## ⚙️ Configuración clave (R1)
```
router ospf 1
 router-id 192.168.10.1
 network 192.168.10.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
 passive-interface GigabitEthernet0/0
```
R2 y R3 se configuran igual, cada uno con su Router ID y sus redes.

> La **wildcard** es la inversa de la máscara: un /30 (255.255.255.252) se escribe `0.0.0.3` y un /24 se escribe `0.0.0.255`.

## ✅ Verificación

Los tres routers forman adyacencias **FULL** con sus dos vecinos y aprenden las LAN remotas como rutas `O`:

| R1 | R2 | R3 |
|---|---|---|
| ![R1](./evidencias/02-r1-vecinos-y-rutas.png) | ![R2](./evidencias/03-r2-vecinos-y-rutas.png) | ![R3](./evidencias/04-r3-vecinos-y-rutas.png) |

Comandos usados: `show ip ospf neighbor`, `show ip ospf`, `show ip route`.

Conectividad de extremo a extremo entre las tres LAN:

![Ping](./evidencias/05-pruebas-conectividad.png)

## 💥 Prueba de failover
Apagué la interfaz de R1 hacia R2 (`shutdown` en G0/1). OSPF detectó la caída del vecino (`Neighbor Down: Interface down or detached`), recalculó con SPF y **R1 empezó a llegar a la red 192.168.20.0/24 pasando por R3**. Las PCs no perdieron comunicación.

![Failover](./evidencias/06-failover-enlace-caido.png)

## 🧠 Lo que aprendí
- El **Router ID** identifica a cada router dentro de OSPF. Es mejor fijarlo a mano para que no cambie.
- Un diseño con **enlaces redundantes** junto con un protocolo de estado de enlace da alta disponibilidad sin hacer nada manual: la red se recupera sola en segundos.
- `passive-interface` hacia la LAN evita enviar hellos donde no hay routers, y eso también es una buena práctica de seguridad.

---

[⬅️ Volver al índice](../README.md)
