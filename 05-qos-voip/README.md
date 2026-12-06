# Lab 05 — QoS para voz sobre IP (LLQ)

## 🎯 Objetivo
Garantizar la calidad de las **llamadas VoIP** cuando comparten la red con tráfico de datos (web y FTP): clasificar, marcar y **priorizar** la voz con Low Latency Queuing.

## 🗺️ Topología
![Topología](./evidencias/01-topologia.png)

Router **R-QoS**, un switch, un teléfono IP Cisco 7960, dos PCs y un servidor web/FTP en la red 192.168.50.0/24. El teléfono recibe su IP por **DHCP**.

| Conectividad interna | DHCP del teléfono |
|---|---|
| ![Ping](./evidencias/02-conectividad.png) | ![DHCP](./evidencias/03-dhcp-telefono-ip.png) |

## ⚙️ Configuración

### 1. Clasificación con ACL
```
! Voz: RTP + SCCP + SIP
access-list 101 permit udp any any range 16384 32767
access-list 101 permit tcp any any eq 2000
access-list 101 permit udp any any eq 2000
access-list 101 permit udp any any eq 5060
! Datos: web y FTP
access-list 102 permit tcp any any eq www
access-list 102 permit tcp any eq www any
access-list 102 permit tcp any any eq ftp
access-list 102 permit tcp any any eq 20
```

### 2. Class-maps
```
class-map match-any CLASE-VOZ
 match access-group 101
class-map match-any CLASE-DATOS
 match access-group 102
```

### 3. Policy-map: prioridad estricta para la voz
```
policy-map POLITICA-QOS
 class CLASE-VOZ
  priority 1000
  set ip dscp ef
 class CLASE-DATOS
  bandwidth 500
  set ip dscp af11
 class class-default
  fair-queue
```

### 4. Aplicación en la salida
```
interface GigabitEthernet0/0
 service-policy output POLITICA-QOS
```

## ✅ Verificación
`show class-map`, `show policy-map` y `show policy-map interface g0/0`. La voz queda en *Strict Priority* con 1000 kbps y marcado **EF**, y los datos con 500 kbps y marcado **AF11**:

![Policy-map](./evidencias/04-class-map-policy-map.png)
![ACL y colas](./evidencias/05-acl-y-colas.png)

Simulación de tráfico HTTP y congestión para ver cómo se clasifican los paquetes:

![Simulación](./evidencias/06-simulacion-trafico.png)

## 🧠 Lo que aprendí
Sin QoS, el router atiende los paquetes en el orden en que llegan: si la red se llena, una llamada espera en la misma fila que una descarga y aparecen cortes y retrasos. Con **LLQ** la voz tiene una cola de prioridad estricta y los datos un ancho de banda garantizado. **La QoS no hace la red más rápida, la hace más inteligente:** decide qué tráfico no puede esperar.

> Nota: la central telefónica no se pudo configurar por una limitación de licencia de Packet Tracer, pero eso no afectó al objetivo de QoS.

---

[⬅️ Volver al índice](../README.md)
