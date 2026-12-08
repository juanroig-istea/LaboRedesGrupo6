# LaboRedesGrupo6

Laboratorio de redes del **Grupo 6 (ISTEA)**: diseño e implementación en **Cisco Packet Tracer 9.0** de la red de la empresa ficticia **Vértice Logística S.A.**, con Casa Central en Buenos Aires, una Sucursal en Córdoba, un sitio remoto de un socio en Rosario y una Internet simulada con tres proveedores.

> Estado al 04/12/2026: puntos 1 a 3 terminados (el 3.4 al 80%), punto 4 (seguridad de capa 2) aplicado en el archivo 4.2. Wi-Fi, red Legacy con EIGRP y túnel IPsec todavía sin configurar.

---

## Contenido del repositorio

| Archivo | Qué es |
|---|---|
| `TOPOLOGIA.pkt` | Topología base: equipos cableados, sin configuración. |
| `CONFIGURACIONES.pkt` | Topología con el punto 1 (enlace de core) aplicado. |
| `TOPOLOGIA - Grupo 6 3.2.pkt` | Puntos 1, 2 y 3: core, servicios de Internet/NAT y LAN de ambas sedes. |
| `TOPOLOGIA - Grupo 6 4.2.pkt` | **Versión más reciente.** Suma la seguridad de capa 2 (port-security, BPDU guard, root guard, DHCP snooping). |
| `Grupo 6 – Nomenclatura y configuraciones 24-11.pdf` | Documento de nomenclatura y punto 1 (versión del 24/11). |
| `Grupo 6 – Nomenclatura y configuraciones 29-11.pdf` | Documento completo con los puntos 1 a 3, pruebas y problemas (versión del 29/11). |
| `configs/` | Running-config de cada equipo configurado, exportada de `TOPOLOGIA.pkt` el 08/12/2026 (incluye los puntos 5 y 6). |
| `configs/punto6/` | Scripts del punto 6 (accesos) para pegar en cada equipo, y su guía [`LEEME.md`](configs/punto6/LEEME.md). |

---

## Cómo ejecutar el proyecto

### Requisitos

- **Cisco Packet Tracer 9.0** o posterior. Los archivos se guardaron con la 9.0.1; una versión anterior no los abre.
- Una cuenta de Cisco Networking Academy o Skills for All para iniciar sesión en Packet Tracer.
- Git, si vas a clonar el repo en lugar de descargarlo.

### Abrir la simulación

1. Cloná o descargá el repositorio.
2. Abrí **`TOPOLOGIA - Grupo 6 4.2.pkt`**, que es la versión más reciente. Los otros `.pkt` son etapas anteriores y sirven solo como referencia.
3. Trabajá en modo **Realtime** (abajo a la derecha). Usá Simulation solo para seguir paquetes uno por uno.
4. Al abrir, los enlaces tardan en converger. Podés esperar hasta que todos los puntos de los cables estén en verde o apretar **Fast Forward Time** varias veces. Ese tiempo lo necesitan STP, LACP, OSPF y HSRP.
5. Las PCs que usan DHCP pueden quedar sin IP si arrancaron antes de que la red convergiera. En ese caso andá a **Desktop → IP Configuration**, pasá a **Static** y volvé a **DHCP**.

### Verificar que todo funciona

Corré estas pruebas después de la convergencia. La tabla completa está en [Pruebas](#pruebas).

| Desde | Qué hacer | Resultado esperado |
|---|---|---|
| BUE-PC-EMP-02 | `ipconfig` en Command Prompt | IP 10.10.20.x, gateway 10.10.20.1, DNS 10.10.60.10 |
| BUE-PC-EMP-02 | Web Browser → `intranet.vertice.lab` | Página "Intranet Vertice Logistica" |
| COR-PC-EMP-01 | Web Browser → `www.publico.com` | Página pública |
| INET-PC-01 | Web Browser → `www.verticelogistica.com` | Intranet, publicada por 200.10.10.10 |
| BUE-RTR-01 | `show standby brief` y `show ip ospf neighbor` | HSRP activo en el grupo 100; vecinos en FULL |
| BUE-DSW-01 | `show etherchannel summary` | Po1 y Po2 en (SU) |

### Configuraciones necesarias fuera de la CLI

Packet Tracer guarda estos ajustes en el `.pkt`. Revisalos si algo no responde o si armás la topología de cero. **La configuración de IOS no los incluye.**

**IP de los servidores** (Desktop → IP Configuration → Static). Sin este paso no hay conectividad, aunque el Gateway y el DNS estén cargados.

| Servidor | IP / máscara | Gateway | DNS |
|---|---|---|---|
| BUE-SRV-WEB01 | 10.10.50.10 /24 | 10.10.50.1 | 10.10.60.10 |
| BUE-SRV-DNS01 | 10.10.60.10 /24 | 10.10.60.1 | 10.10.60.10 |
| BUE-SRV-RAD01 | 10.10.60.20 /24 | 10.10.60.1 | 10.10.60.10 |
| INET-SRV-WEB | 200.20.20.10 /24 | 200.20.20.1 | 200.20.20.53 |
| INET-SRV-DNS | 200.20.20.53 /24 | 200.20.20.1 | 200.20.20.53 |
| ROS-SRV-FTP01 | 192.168.100.10 /24 | — (ROS-RTR-01 sin configurar) | 200.20.20.53 |
| INET-PC-01 | 200.20.20.100 /24 | 200.20.20.1 | 200.20.20.53 |

**Servicios de los servidores** (pestaña Services):

- **INET-SRV-WEB → HTTP:** On, con `index.html` titulado "www.publico.com".
- **INET-SRV-DNS → DNS:** On, con registros A `www.publico.com` → 200.20.20.10 y `www.verticelogistica.com` → 200.10.10.10.
- **BUE-SRV-WEB01 → HTTP:** On, con `index.html` titulado "Intranet Vertice Logistica".
- **BUE-SRV-DNS01 → DNS:** On, con registros A `intranet.vertice.lab` y `www.verticelogistica.com` → 10.10.50.10, `ftp.vertice.lab` → 192.168.100.10 y `www.publico.com` → 200.20.20.10.
- **BUE-SRV-DNS01 → DHCP:** servicio **On**, con estos pools:

| Pool | Gateway | DNS | IP inicial | Máscara | Cantidad |
|---|---|---|---|---|---|
| VLAN10 | 10.10.10.1 | 10.10.60.10 | 10.10.10.21 | 255.255.255.0 | 230 |
| VLAN20 | 10.10.20.1 | 10.10.60.10 | 10.10.20.21 | 255.255.255.0 | 230 |
| VLAN30 | 10.10.30.1 | 10.10.60.10 | 10.10.30.21 | 255.255.255.0 | 230 |

**PCs:**
- Usuarios, Empleados y Finanzas, en las dos sedes: **DHCP**.
- BUE-PC-ING-01 / 02: 10.10.99.100 / .101, máscara /24, gateway 10.10.99.1, DNS 10.10.60.10.
- COR-PC-ING-01 / 02: 10.20.99.100 / .90, máscara /24, gateway 10.20.99.1, DNS 10.10.60.10. La .90 queda fuera del rango .101–.150 que se reserva para los APs.

### Cargar las configuraciones de IOS en una topología nueva

Los archivos de `configs/` son la `running-config` de cada equipo. Para reproducir la red sobre `TOPOLOGIA.pkt`, que no tiene configuración:

1. Cableá la topología igual que en [Enlaces principales](#enlaces-principales). Respetá los puertos: las configuraciones dependen de ellos.
2. Agregá los módulos **HWIC-2T** en los routers que usan seriales. Con el router apagado, colocalos en el slot 0/3 (en ISP-ZONDA también en el 0/2) y después encendelo.
3. Para cada equipo: CLI → `enable` → `configure terminal` → pegá el contenido del archivo → `end` → `write memory`.
4. Aplicá las configuraciones en este orden: ISP e INET-RTR, después los routers de borde, después los switches de distribución y al final los de acceso.
5. **EtherChannel:** dejá apagados los puertos miembro mientras configurás las dos puntas y encendelos al final, en ambos lados a la vez. Si no, LACP los suspende y el Port-channel queda en (SD).
6. Las líneas `port-security mac-address sticky <MAC>` llevan las MAC de las PCs del `.pkt` original. Si las PCs son nuevas, borrá esas líneas: el switch aprende las MAC nuevas solo. Si no las borrás, el puerto descarta el tráfico (`violation restrict`).
7. La running-config no incluye las claves RSA del SSH (punto 6). En cada equipo de la empresa ejecutá `crypto key generate rsa general-keys modulus 1024` después de pegar el archivo; hasta entonces el SSH no responde. Para entrar por consola mientras el RADIUS no está cargado usá el usuario local `contingencia`.
8. Cargá las configuraciones de servidores y PCs que se detallan arriba, incluidos los clientes y usuarios del AAA de BUE-SRV-RAD01 (ver `configs/punto6/LEEME.md`).

### Problemas comunes al ejecutar

| Síntoma | Qué revisar |
|---|---|
| Una PC no recibe IP ("DHCP request failed") | Que el servicio DHCP de BUE-SRV-DNS01 esté On y el servidor tenga IP; el `ip helper-address` en los SVIs |
| "Request Timeout" al abrir la intranet | La IP de BUE-SRV-WEB01 |
| El navegador muestra "Server Reset Connection" en la Sucursal | Las dos rutas estáticas por defecto de COR-DSW-01 |
| El Port-channel aparece en (SD) | Ver el paso 5 de la sección anterior |
| Un puerto de acceso no pasa tráfico | `show port-security interface fa0/x`: una MAC distinta a la sticky dispara la violación |
| Un puerto queda en err-disabled | BPDU Guard detectó un switch en un puerto de acceso: sacá el equipo y aplicá `shutdown` / `no shutdown` |

---

## Convención de nombres

Formato **`SITIO-ROL-NÚMERO`**. Los equipos de red llevan el nombre en el *Display Name* y en el `hostname` de IOS; PCs, notebooks y servidores solo en el *Display Name*.

| Sitio | Significado | | Rol | Significado | Modelo en PT |
|---|---|---|---|---|---|
| `BUE` | Casa Central (Buenos Aires) | | `RTR` | Router | Cisco 2911 |
| `COR` | Sucursal (Córdoba) | | `DSW` | Switch de distribución L3 | Cisco 3560-24PS |
| `ROS` | Sitio remoto (Rosario), extremo IPsec | | `ASW` | Switch de acceso L2 | Cisco 2960-24TT |
| `INET` | Internet simulada | | `SW` | Switch genérico (fuera de la empresa) | Cisco 2960-24TT |
| | | | `WLC` / `AP` | Controladora / access point | WLC-2504 / 3702i |
| | | | `SRV` / `PC` / `NB` | Servidor / PC / notebook | Server-PT / PC-PT / Laptop-PT |
| | | | `LEG` | Red heredada (EIGRP) | — |

Las PCs y notebooks agregan el área: `USR` (Usuarios), `EMP` (Empleados), `FIN` (Finanzas), `ING` (Ingeniería / MGMT), `INV` (Invitados). Los proveedores son `ISP-AURORA` y `ISP-CENIT` (Casa Central) e `ISP-ZONDA` (Sucursal); `MAN-A` y `MAN-B` son los enlaces del proveedor entre sitios.

---

## Topología

```
INTERNET     INET-SRV-WEB, INET-SRV-DNS, INET-PC-01 ── INET-SW ── INET-RTR
                                                                  │  │  │  └── ROS-RTR-01* ── ROS-SRV-FTP01
                                              ┌───────────────────┘  │  └───────────┐
                                         ISP-AURORA              ISP-CENIT       ISP-ZONDA
                                              │ (serial a ambos BUE-RTR) │          │ (serial a ambos COR-RTR)
CASA CENTRAL                        BUE-RTR-01 / BUE-RTR-02  ════ MAN-A / MAN-B ════  COR-RTR-01 / COR-RTR-02   SUCURSAL
                                       │ VLAN 100 (HSRP .1)                              │ /30 ruteados   │
                                 BUE-DSW-01 ══Po1══ BUE-DSW-02                     COR-DSW-01      COR-RTR-LEG*
                                    ║   ╲         ╱   ║                             ║Po1   ║Po2         │
                                   Po2   cruzados     Po3                     COR-ASW-01  COR-ASW-02  COR-ASW-LEG*
                                    ║                 ║                       (EMP, ING)  (WLC, 2 AP)  (PCs y SRV Legacy)
                               BUE-ASW-01        BUE-ASW-02
                            (USR, EMP, DMZ)   (FIN, ING, SRV)

  ══ Port-channel LACP / enlace multiacceso      * cableado pero sin configurar
```

### Enlaces principales

| Desde | Hacia | Tipo |
|---|---|---|
| ISP-AURORA s0/3/0, s0/3/1 | BUE-RTR-01 s0/3/0, BUE-RTR-02 s0/3/0 | Serial (DCE en el ISP) |
| ISP-CENIT s0/3/0, s0/3/1 | BUE-RTR-01 s0/3/1, BUE-RTR-02 s0/3/1 | Serial |
| ISP-ZONDA s0/3/0, s0/3/1 | COR-RTR-01 s0/3/0, COR-RTR-02 s0/3/0 | Serial |
| INET-RTR g0/1, g0/2, s0/3/0 | ISP-AURORA, ISP-CENIT, ISP-ZONDA | Ethernet / Serial |
| BUE-RTR-01/02 y COR-RTR-01/02 g0/1 – g0/2 | MAN-A Fa0/1–4 – MAN-B Fa0/1–4 | Ethernet (multiacceso) |
| BUE-RTR-01/02 g0/0 | BUE-DSW-01/02 Fa0/24 | Acceso VLAN 100 |
| BUE-DSW-01 g0/1–2 | BUE-DSW-02 g0/1–2 | **Po1** |
| BUE-DSW-01 Fa0/1–2 / BUE-DSW-02 Fa0/1–2 | BUE-ASW-01 / BUE-ASW-02 Fa0/23–24 | **Po2 / Po3** |
| BUE-DSW-01 Fa0/3 / BUE-DSW-02 Fa0/3 | BUE-ASW-02 / BUE-ASW-01 Fa0/22 | Troncales cruzados |
| COR-RTR-01/02 g0/0 | COR-DSW-01 g0/1 – g0/2 | Ruteado (/30) |
| COR-DSW-01 Fa0/1–2 / Fa0/3–4 | COR-ASW-01 / COR-ASW-02 Fa0/23–24 | **Po1 / Po2** |
| COR-ASW-02 Fa0/1 – Fa0/2–3 | COR-WLC-01 – COR-AP-01/02 | Troncal / acceso VLAN 99 |
| COR-RTR-02 s0/3/1 | COR-RTR-LEG s0/3/0 | Serial (Legacy) |
| INET-RTR s0/3/1 | ROS-RTR-01 s0/3/0 | Serial (apagado) |

---

## Direccionamiento

### WAN, MAN e Internet

| Red | Uso |
|---|---|
| 200.10.1.0/29 | ISP-AURORA ↔ BUE-RTR-01 (.0/30) y BUE-RTR-02 (.4/30) |
| 200.10.2.0/29 | ISP-CENIT ↔ BUE-RTR-01 (.0/30) y BUE-RTR-02 (.4/30) |
| 200.40.1.0/29 | ISP-ZONDA ↔ COR-RTR-01 (.0/30) y COR-RTR-02 (.4/30) |
| 200.100.1.0/30, .2.0/30, .3.0/30 | INET-RTR ↔ ISP-AURORA / ISP-CENIT / ISP-ZONDA |
| 200.20.20.0/24 | Servidores públicos (gateway .1) |
| **200.10.10.8/29** | Bloque público propio de la empresa (PAT .9, NAT estático .10) |
| 172.16.1.0/29 – 172.16.2.0/29 | MAN-A – MAN-B (BUE-RTR .1/.2, COR-RTR .3/.4) |
| 10.10.100.0/29 | Tránsito Casa Central (VLAN 100): VIP HSRP .1, BUE-RTR .2/.3, BUE-DSW .4/.5 |
| 10.20.100.0/30 – .4/30 | Tránsito Sucursal: COR-DSW .1/.5, COR-RTR-01 .2, COR-RTR-02 .6 |

### Loopbacks (router-ID)

| Equipo | Loopback0 | | Equipo | Loopback0 |
|---|---|---|---|---|
| BUE-RTR-01 | 10.255.0.1 | | COR-RTR-01 | 10.255.0.11 |
| BUE-RTR-02 | 10.255.0.2 | | COR-RTR-02 | 10.255.0.12 |
| BUE-DSW-01 | 10.255.0.3 | | COR-DSW-01 | 10.255.0.13 |
| BUE-DSW-02 | 10.255.0.4 | | | |

### VLANs de Casa Central

| VLAN | Nombre | Red | Gateway (VIP HSRP) | Root STP / HSRP activo |
|---|---|---|---|---|
| 10 | USUARIOS | 10.10.10.0/24 | 10.10.10.1 | BUE-DSW-01 |
| 20 | EMPLEADOS | 10.10.20.0/24 | 10.10.20.1 | BUE-DSW-02 |
| 30 | FINANZAS | 10.10.30.0/24 | 10.10.30.1 | BUE-DSW-01 |
| 50 | DMZ | 10.10.50.0/24 | 10.10.50.1 | BUE-DSW-01 |
| 60 | SERVIDORES | 10.10.60.0/24 | 10.10.60.1 | BUE-DSW-02 |
| 99 | MGMT (nativa) | 10.10.99.0/24 | 10.10.99.1 | BUE-DSW-02 |
| 100 | TRANSITO | 10.10.100.0/29 | 10.10.100.1 (HSRP de los BUE-RTR) | BUE-DSW-01 (solo STP) |

SVIs: `.2` en BUE-DSW-01 y `.3` en BUE-DSW-02. Gestión de los switches de acceso: BUE-ASW-01 10.10.99.11, BUE-ASW-02 10.10.99.12.

### VLANs de la Sucursal

| VLAN | Nombre | Red | Gateway | DNS entregado | Asignación |
|---|---|---|---|---|---|
| 10 | EMPLEADOS | 10.20.10.0/24 | 10.20.10.1 | 10.10.60.10 | DHCP desde .21 |
| 20 | WIFI-EMPLEADOS | 10.20.20.0/24 | 10.20.20.1 | 10.10.60.10 | DHCP desde .21 |
| 40 | WIFI-INVITADOS | 10.20.40.0/24 | 10.20.40.1 | 200.20.20.53 | DHCP desde .21 |
| 99 | MGMT (nativa) | 10.20.99.0/24 | 10.20.99.1 | — | Fija; APs por DHCP .101–.150 |

Gestión: COR-ASW-01 10.20.99.11, COR-ASW-02 10.20.99.12.

### Servidores

| Servidor | IP | Servicio |
|---|---|---|
| BUE-SRV-WEB01 | 10.10.50.10 | Intranet (HTTP), publicada como 200.10.10.10 |
| BUE-SRV-DNS01 | 10.10.60.10 | DNS interno y DHCP de Casa Central |
| BUE-SRV-RAD01 | 10.10.60.20 | RADIUS / 802.1X (pendiente) |
| COR-SRV-LEG01 | 172.16.10.10 | Servidor de la red Legacy |
| ROS-SRV-FTP01 | 192.168.100.10 | FTP del sitio remoto |
| INET-SRV-WEB | 200.20.20.10 | `www.publico.com` |
| INET-SRV-DNS | 200.20.20.53 | DNS público |
| INET-PC-01 | 200.20.20.100 | PC de prueba "en Internet" |

### PCs y notebooks

| Equipo | Switch / puerto | VLAN | IP |
|---|---|---|---|
| BUE-PC-USR-01 a 03 | BUE-ASW-01 Fa0/1–3 | 10 | DHCP |
| BUE-PC-EMP-01 a 03 | BUE-ASW-01 Fa0/5–7 | 20 | DHCP |
| BUE-PC-FIN-01 a 03 | BUE-ASW-02 Fa0/1–3 | 30 | DHCP |
| BUE-PC-ING-01 / 02 | BUE-ASW-02 Fa0/5–6 | 99 | 10.10.99.100 / .101 |
| COR-PC-EMP-01 / 02 | COR-ASW-01 Fa0/1–2 | 10 | DHCP |
| COR-PC-ING-01 / 02 | COR-ASW-01 Fa0/5–6 | 99 | 10.20.99.100 / .90 |
| COR-PC-LEG-01 / 02 | COR-ASW-LEG Fa0/1–2 | Legacy | — |
| COR-NB-EMP-01 / 02 | Wi-Fi | 20 | — |
| COR-NB-INV-01 / 02 | Wi-Fi | 40 | — |

---

## Puntos resueltos

### Punto 1 – Enlace de core (24/11)

- **1.1 Dos enlaces entre sitios:** los cuatro routers de borde están en MAN-A y MAN-B.
- **1.2 Separación core / LAN:** los BUE-RTR rutean WAN e Internet; los BUE-DSW rutean la LAN y se unen a los routers por la VLAN 100.
- **1.3 OSPF:** proceso 1, área 0 entre los routers de borde (loopbacks y MAN), área 10 para Casa Central y área 20 para la Sucursal. Los cuatro routers de borde hacen `default-information originate`.
- **1.4 Dos salidas sin ECMP:** ruta por defecto a ISP-AURORA (AD 1) y flotante a ISP-CENIT (AD 250).

### Punto 2 – Servicios de Internet (29/11)

- Web pública `www.publico.com` y DNS público en 200.20.20.0/24.
- **DNS dividido:** BUE-SRV-DNS01 resuelve `intranet.vertice.lab` y `www.verticelogistica.com` → 10.10.50.10, `ftp.vertice.lab` → 192.168.100.10 y repite `www.publico.com` (el DNS de Packet Tracer no reenvía). Desde Internet, `www.verticelogistica.com` → 200.10.10.10.
- **NAT en Casa Central** (igual en ambos BUE-RTR): inside g0/0, g0/1, g0/2; outside los dos seriales. ACL `NAT-BUE` (10.10.0.0/16 y 10.20.0.0/16), PAT con el pool `PUB-BUE` (200.10.10.9) y NAT estático 10.10.50.10 ↔ 200.10.10.10. Las MAN son inside para que la Sucursal pueda salir por Casa Central si cae ISP-ZONDA.
- **NAT en la Sucursal:** PAT sobre s0/3/0 con la ACL `NAT-COR`. En COR-RTR-01 se excluye el tráfico 10.20.99.0/24 → 192.168.100.0/24, reservado para el túnel IPsec.
- INET-RTR, ISP-AURORA e ISP-CENIT rutean 200.10.10.8/29 hacia BUE-RTR-01 con flotante (AD 250) hacia BUE-RTR-02.

### Punto 3 – LAN (29/11)

**Casa Central**
- `vtp mode transparent`, Rapid-PVST con root repartido (prioridad 4096 / 8192).
- LACP `mode active`: Po1 entre los DSW, Po2 a BUE-ASW-01, Po3 a BUE-ASW-02, más dos troncales cruzados. Nativa VLAN 99.
- `ip routing`, SVIs y OSPF área 10 en los DSW (`passive-interface default`, solo VLAN 100 activa). Default estática hacia la VIP 10.10.100.1.
- **HSRP v2 por VLAN** alineado con el root STP (prioridad 110 + `preempt`).
- **HSRP en los routers (grupo 100):** BUE-RTR-01 prioridad 105 con `track Serial0/3/0`; si cae su enlace a ISP-AURORA baja a 95 y BUE-RTR-02 (100) pasa a activo.
- DHCP centralizado en BUE-SRV-DNS01 (pools VLAN 10, 20 y 30 desde .21) con `ip helper-address 10.10.60.10`.

**Sucursal**
- Un solo DSW, sin HSRP: el gateway de cada VLAN es el SVI.
- DHCP local en COR-DSW-01. Los invitados reciben el DNS público.
- ACL `INVITADOS` en la VLAN 40: solo DNS público e Internet, bloquea las redes privadas.
- Default estática a COR-RTR-01 y flotante (AD 5) a COR-RTR-02, para evitar que el balanceo de OSPF rompa el NAT.

### Punto 4 – Seguridad de capa 2 (archivo 4.2)

No está en los PDF; se tomó de la configuración del `.pkt` 4.2.

| Medida | Dónde |
|---|---|
| `switchport port-security` con MAC `sticky` y `violation restrict` | Todos los puertos de PCs y servidores de BUE-ASW-01/02 y COR-ASW-01 |
| Port-security con MAC fija | Puertos de los AP en COR-ASW-02 (Fa0/2–3) |
| `spanning-tree portfast` + `bpduguard enable` | Los mismos puertos de acceso, y Fa0/24 de los BUE-DSW (hacia los routers) |
| `spanning-tree guard root` | Port-channels y troncales cruzados de los DSW hacia los switches de acceso |
| DHCP snooping en VLAN 10, 20 y 30 | BUE-ASW-01, con `trust` en los uplinks Fa0/22–24 |

También se agregó `switchport mode access` en BUE-ASW-02 Fa0/5–6 (antes faltaba) y se quitaron los `no passive-interface Port-channel` de OSPF en los BUE-DSW.

---

### Punto 6 – Accesos (scripts en `configs/punto6/`)

Scripts listos para pegar en la CLI; el paso a paso, la configuración de BUE-SRV-RAD01 y las pruebas están en [`configs/punto6/LEEME.md`](configs/punto6/LEEME.md).

| Subpunto | Medida |
|---|---|
| 6.1 | Consola con usuario y contraseña (AAA), `enable secret`, `service password-encryption`, AUX deshabilitado en routers |
| 6.2 | Switches administrados por la VLAN 99 de cada sitio (10.10.99.0/24 y 10.20.99.0/24); VLAN 1 apagada |
| 6.3 | Routers administrados por su Loopback0 (10.255.0.1, .2, .11, .12) |
| 6.4 | SSH v2 con `aaa authentication login default group radius local`: BUE-SRV-RAD01 primero, usuario local `contingencia` si no responde |
| 6.5 | ACL 99 con `access-class` en las VTY: cada equipo solo acepta la VLAN 99 de su sitio; Telnet deshabilitado |
| 6.6 | `banner motd` de acceso restringido en todos los equipos |

Los equipos de Internet (INET-RTR e ISP) solo reciben banner, enable secret, consola con usuario local y VTY deshabilitadas.

## Pruebas

| Prueba | Comando / acción | Resultado |
|---|---|---|
| Vecinos OSPF | `show ip ospf neighbor` | BUE-RTR: 7 vecinos; COR-RTR: 6 (FULL y 2WAY) |
| Tablas de ruteo | `show ip route` | Rutas O, O IA y una sola S* |
| Entre sitios | ping extendido a 10.255.0.11 con origen 10.255.0.1 | OK por la MAN |
| Caída de MAN-A | `shutdown` en BUE-RTR-01 g0/1 | Sigue respondiendo por MAN-B |
| Caída de ISP-AURORA | `shutdown` en ISP-AURORA s0/3/0 | BUE-RTR-01 baja a 95 y BUE-RTR-02 pasa a activo; al volver, recupera el rol |
| Caída de ISP-ZONDA | `shutdown` en ISP-ZONDA s0/3/0 | COR-RTR-01 aprende O*E2 0.0.0.0 |
| EtherChannel | `show etherchannel summary` | Po1, Po2, Po3 en (SU), miembros (P) |
| Falla de un cable LACP | `shutdown` en Fa0/1 de BUE-DSW-01 | Po2 sigue en (SU) sin cortar el ping |
| Falla de gateway | `shutdown` en `interface vlan 10` de BUE-DSW-01 | BUE-DSW-02 pasa a Active |
| DHCP | BUE-PC-EMP-02 | 10.10.20.22/24, gw 10.10.20.1, DNS 10.10.60.10 |
| Navegación | PCs de ambas sedes → `www.publico.com` / `intranet.vertice.lab` | OK |
| Publicación | INET-PC-01 → `www.verticelogistica.com` | Intranet por 200.10.10.10 |

## Problemas encontrados

| Problema | Causa | Solución |
|---|---|---|
| Port-channel en (SD), miembros (s)/(I) | LACP suspendió puertos porque una punta se armó antes | Crear primero la interfaz Port-channel, configurar miembros apagados y encender ambas puntas al final |
| `standby track Serial0/3/0 20` rechazado | PT no acepta decremento (resta 10) | Prioridad 105 en BUE-RTR-01 |
| Un switch en STP "ieee" | `spanning-tree mode rapid-pvst` no quedó aplicado | Reaplicar |
| DHCP request failed / Request Timeout | Servicio DHCP apagado y servidores sin IP | Encender el servicio y cargar IP en Desktop → IP Configuration |
| "Server Reset Connection" en la Sucursal | Default OSPF por dos routers con igual costo: cada uno traducía con otra IP | Estática a COR-RTR-01 y flotante a COR-RTR-02 en COR-DSW-01 |

## Limitaciones de Packet Tracer

- No existe IP SLA en el 2911: la conmutación entre ISP solo detecta la caída del serial, no la pérdida de Internet del proveedor.
- `default-information originate` no acepta `metric` ni `metric-type`.
- El `ping` de una línea no acepta `source`; hay que usar el ping extendido.
- Si COR-RTR-01 pierde solo su serial con ISP-ZONDA, la Sucursal se queda sin Internet hasta que vuelva el enlace.

---

## Pendientes

| Tema | Estado |
|---|---|
| 2.2 / 2.5 | Wi-Fi de invitados con DNS público y ACL probados (depende del Wi-Fi) |
| 3.4 | Falta el diagrama de prioridades STP (80%) |
| Wi-Fi (punto 5) | COR-WLC-01 sin WLANs ni interfaces dinámicas; notebooks sin conectar |
| Red Legacy / EIGRP | COR-RTR-LEG sin configurar; falta EIGRP y la redistribución en COR-RTR-02 (ASBR); su s0/3/1 está apagado |
| Túnel IPsec (punto 7) | ROS-RTR-01 sin configurar; INET-RTR s0/3/1 apagado |
| Punto 6 | Aplicado en `TOPOLOGIA.pkt` y probado (ver `configs/punto6/LEEME.md`); `configs/` ya tiene las running-config nuevas |
| DHCP snooping | Solo está en BUE-ASW-01; falta en BUE-ASW-02 y en la Sucursal |

### Inconsistencias detectadas en el `.pkt` 4.2

- El *Display Name* de COR-RTR-01 figura como **`R-COR-RTR-01`** (el hostname sí es correcto).
- MAN-A, MAN-B, INET-SW y COR-ASW-LEG tienen hostname por defecto (`Switch`); COR-RTR-LEG y ROS-RTR-01 tienen `Router`.
- COR-DSW-01 no tiene `passive-interface default` en OSPF, aunque el documento del 29/11 lo indica.
