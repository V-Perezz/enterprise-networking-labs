# Lab 06 — Red empresarial jerárquica: segmentación, administración segura y automatización

Este laboratorio reúne cuatro prácticas que juntas forman una red empresarial completa: **diseño jerárquico**, **VLAN con acceso seguro**, **servicios de administración** y **automatización**.

---

## 1️⃣ Diseño jerárquico y escalabilidad
![Diseño jerárquico](./evidencias/01-diseno-jerarquico.png)

- **Núcleo/distribución:** switch multicapa 3560 conectado al router R1.
- **Acceso:** switches 2960 con los usuarios de cada departamento.
- Departamentos separados por **VLAN** (192.168.10.0/24 y 192.168.20.0/24).

Para comprobar la **escalabilidad**, agregué un equipo nuevo (Laptop *NUEVO-EQUIPO*) sin tocar la estructura principal, y se comunicó con todas las VLAN de inmediato:

![Escalabilidad](./evidencias/02-escalabilidad-nuevo-equipo.png)

---

## 2️⃣ Red segmentada con VLAN y acceso por SSH
![Topología](./evidencias/03-topologia-empresa-vlans.png)

| VLAN | Nombre | Red | Gateway (R-EMPRESA) |
|---|---|---|---|
| 10 | ADMINISTRACION | 192.168.10.0/24 | G0/0.10 – 192.168.10.1 |
| 20 | OPERACIONES | 192.168.20.0/24 | G0/0.20 – 192.168.20.1 |
| 30 | TI | 192.168.30.0/24 | G0/0.30 – 192.168.30.1 |

**Router-on-a-stick** en R-EMPRESA:
```
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
! (igual para .20 y .30)
```
![Router](./evidencias/04-router-on-a-stick.png)

**Troncales 802.1Q** entre SW-DIST y los switches de acceso:
```
interface GigabitEthernet0/1
 switchport mode trunk
```
![Trunks](./evidencias/05-sw-dist-trunks.png)

**Endurecimiento del acceso a los equipos:**
```
ip domain-name <dominio>
crypto key generate rsa modulus 1024
ip ssh version 2
username admin secret <clave>
banner motd ^ACCESO RESTRINGIDO - Solo personal autorizado^
line vty 0 15
 login local
 transport input ssh
```
![SW acceso](./evidencias/06-sw-acceso-ssh-vlans.png)

**Verificación:** ping entre VLAN y administración remota por **SSH** desde el equipo de TI (*CONTROLADOR-SDN*):

| Inter-VLAN | SSH |
|---|---|
| ![Pings](./evidencias/07-pings-entre-vlans.png) | ![SSH](./evidencias/08-acceso-ssh-controlador.png) |

---

## 3️⃣ Administración de red: CDP, LLDP, NTP y Syslog
Red de administración 192.168.100.0/24 con R1 (.1), SW1 (.2) y un servidor NTP/Syslog (.100).

```
! Sincronización de hora y registro centralizado
ntp server 192.168.100.100
logging trap debugging
logging 192.168.100.100
! Descubrimiento de vecinos
lldp run
! Acceso
banner motd ^ACCESO NO AUTORIZADO PROHIBIDO^
line vty 0 4
 exec-timeout 4 0
 transport input ssh
```

| CDP | LLDP |
|---|---|
| ![CDP](./evidencias/09-cdp.png) | ![LLDP](./evidencias/10-lldp.png) |

| NTP sincronizado (stratum 2) | Logs recibidos en el servidor Syslog |
|---|---|
| ![NTP](./evidencias/11-ntp.png) | ![Syslog](./evidencias/12-syslog.png) |

> 🔒 Por seguridad, en producción dejaría **CDP/LLDP apagados en los puertos hacia usuarios**, porque revelan el modelo y la versión de IOS de los equipos.

---

## 4️⃣ Automatización y administración centralizada
![Topología automatización](./evidencias/13-topologia-automatizacion.png)

Red con R1 (2911), SW1 y SW2 (2960) y una **PC-ADMIN** que representa de forma conceptual a **Cisco DNA Center** como controlador central.

- **Configuración estándar** en todos los equipos: hostname, `service password-encryption`, banner y direccionamiento de administración. Es justo lo que un controlador puede enviar automáticamente a cada dispositivo.
- **Representación de datos en JSON** para que otros sistemas la consuman:
```json
{
  "dispositivo": "R1",
  "direccion_ip": "192.168.10.1",
  "interfaz": "Gig0/0",
  "estado": "activo"
}
```
- **API REST:** `GET` para consultar el estado de interfaces y dispositivos, y `POST` para enviar o aplicar una configuración.
- **IBN (Intent-Based Networking):** se define *qué* se quiere lograr y el controlador se encarga de *cómo* configurarlo.

---

## 🧠 Lo que aprendí
- Un diseño **jerárquico** hace la red ordenada, fácil de diagnosticar y de ampliar.
- Segmentar por **VLAN** y administrar solo por **SSH** con usuarios locales, banners y timeouts reduce mucho la superficie de ataque.
- **NTP** y **Syslog** son clave para la respuesta a incidentes: sin hora sincronizada y logs centralizados es muy difícil reconstruir qué pasó.
- La **automatización** (controladores, JSON y API REST) conecta las redes con lo que hago como desarrollador. Las mismas peticiones HTTP que uso en mis aplicaciones sirven para administrar infraestructura.

---

[⬅️ Volver al índice](../README.md)
