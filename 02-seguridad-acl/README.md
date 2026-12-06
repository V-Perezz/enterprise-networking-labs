# Lab 02 — Seguridad de red con ACL

## 🎯 Objetivo
Analizar las amenazas a las que se expone una red empresarial y aplicar **listas de control de acceso (ACL)** para segmentarla: proteger el acceso remoto al router, aislar la red de invitados y limitar lo que puede alcanzar cada departamento.

## 1️⃣ Análisis de amenazas
Antes de configurar, hice el análisis de riesgos del escenario:

| Categoría | Lo identificado |
|---|---|
| **Actores de amenaza** | Ciberdelincuentes, atacantes internos, hacktivistas, grupos organizados, atacantes oportunistas |
| **Herramientas** | Nmap (reconocimiento), Wireshark (captura), Metasploit (explotación), Burp Suite (web), Hydra (fuerza bruta) |
| **Malware** | Ransomware, troyanos, gusanos |
| **Ataques de red** | DoS/DDoS, ARP spoofing, DNS spoofing, fuerza bruta, Man-in-the-Middle |
| **Debilidades de protocolos** | IP spoofing, SYN flood en TCP, reflexión y amplificación en UDP, DHCP falso, manipulación de DNS |

**Medidas propuestas:** segmentar la red, firewall/ACL en el borde, parches al día, contraseñas fuertes, EDR, copias de seguridad, monitoreo continuo, apagar servicios y puertos que no se usan, y capacitar al personal.

![Diagrama lógico](./evidencias/01-diagrama-logico-seguridad.png)

## 2️⃣ Implementación de ACL

### Escenario
![Topología](./evidencias/02-topologia-vlans.png)

| VLAN | Red | Política |
|---|---|---|
| 10 – Administración | 192.168.1.0/24 | Única red que puede administrar el router por VTY |
| 20 – Ventas | 192.168.2.0/24 | Solo puede llegar al servidor 192.168.1.100 |
| 30 – Invitados | 192.168.3.0/24 | No puede entrar a ninguna red interna |

El router hace inter-VLAN routing con subinterfaces (router-on-a-stick).

### a) Proteger el acceso remoto (ACL estándar en VTY)
```
access-list 15 permit 192.168.1.0 0.0.0.255
line vty 0 4
 access-class 15 in
```
![ACL VTY](./evidencias/03-acl-estandar-vty.png)
![access-class](./evidencias/04-access-class-vty.png)

### b) Aislar la red de invitados (ACL estándar)
```
access-list 20 deny 192.168.3.0 0.0.0.255
interface GigabitEthernet0/0.30
 ip access-group 20 in
```
![Invitados](./evidencias/05-acl-bloqueo-invitados.png)

### c) Ventas solo hacia el servidor (ACL extendida)
```
access-list 110 permit ip 192.168.2.0 0.0.0.255 host 192.168.1.100
access-list 110 deny   ip 192.168.2.0 0.0.0.255 any
interface GigabitEthernet0/0.20
 ip access-group 110 in
```
![Ventas](./evidencias/06-acl-extendida-ventas.png)

### d) Editar una ACL sin borrarla (ACL con nombre y números de secuencia)
```
ip access-list standard ADMIN-VTY
 no 10
 10 permit 192.168.1.0 0.0.0.127
```
![ACL nombrada](./evidencias/07-acl-nombrada-modificacion.png)

## 📐 Criterios de diseño
- **Las ACL estándar se ponen cerca del destino y las extendidas cerca del origen**, para no bloquear tráfico legítimo y no cargar la red con tráfico que de todas formas se va a descartar.
- **El orden importa:** se evalúan de arriba hacia abajo y se aplica la primera regla que coincide. Las reglas específicas van antes que las generales.
- Al final de toda ACL hay un **`deny any` implícito**.
- Siempre documento con `remark` y pruebo tanto lo que se permite como lo que se bloquea antes de aplicar en producción.

## 🧠 Lo que aprendí
Restringir el acceso VTY a la red de administración y aislar a los invitados son controles sencillos, pero cortan buena parte de los vectores de ataque internos que identifiqué en el análisis. Una ACL mal ubicada o con el orden equivocado puede dejar sin servicio a usuarios legítimos o, peor, permitir más de la cuenta.

---

[⬅️ Volver al índice](../README.md)
