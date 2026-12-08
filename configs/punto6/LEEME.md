# Punto 6 – Accesos

Scripts para asegurar el acceso a todos los equipos de la red: consola, enable, SSH con RADIUS y respaldo local, gestión por la VLAN 99 de cada sitio, ACL de administración y banner.

Cada `.txt` de esta carpeta se pega completo en la CLI del equipo con el mismo nombre (`enable` → `configure terminal` → pegar). El script termina con `end` y `write memory`.

Son solo los cambios del punto 6. La configuración completa de cada equipo, con este punto ya aplicado, está en la carpeta superior (`configs/`).

## Qué cubre cada subpunto

| Subpunto | Cómo se resolvió |
|---|---|
| **6.1** Consola y enable | `line con 0` pide usuario y contraseña (lista AAA `default`: RADIUS y, si no responde, base local). El modo privilegiado se protege con `enable secret`. `service password-encryption` cifra las contraseñas restantes. En los routers se deshabilita el puerto AUX (`no exec`). |
| **6.2** Switches por VLAN de MGMT | Casa Central: VLAN 99, red 10.10.99.0/24 (BUE-DSW .2/.3, BUE-ASW .11/.12). Sucursal: VLAN 99, red 10.20.99.0/24 (COR-DSW .1, COR-ASW .11/.12). En los switches de acceso la VLAN 1 queda sin IP y apagada. |
| **6.3** Loopback de gestión en routers | Se reutiliza la Loopback0 de cada router (10.255.0.1, .2, .11 y .12), que ya es el router-ID de OSPF y está publicada en el área 0. Se administra a esa IP porque no depende de ninguna interfaz física. |
| **6.4** SSH con RADIUS y contingencia local | `ip ssh version 2`, clave RSA de 1024 bits, VTY con `transport input ssh`. `aaa authentication login default group radius local`: primero BUE-SRV-RAD01 (10.10.60.20) y, si no responde, el usuario local `contingencia`. |
| **6.5** Solo la red MGMT administra | ACL estándar 99 aplicada con `access-class 99 in` en las VTY. Los equipos de Casa Central solo aceptan 10.10.99.0/24 y los de la Sucursal solo 10.20.99.0/24. Telnet queda deshabilitado. |
| **6.6** Banner | `banner motd` con la advertencia de acceso restringido, en todos los equipos. |

INET-RTR, ISP-AURORA, ISP-CENIT e ISP-ZONDA simulan a los proveedores. No usan el RADIUS ni la VLAN de MGMT de la empresa; reciben banner, `enable secret`, consola con usuario local y acceso remoto deshabilitado (`transport input none`).

## Credenciales de laboratorio

Son credenciales de laboratorio. En el informe entregado conviene no incluirlas en texto plano.

| Uso | Usuario | Contraseña / clave |
|---|---|---|
| Enable (todos los equipos) | — | `G6-Enable2026` |
| Usuario local de contingencia | `contingencia` | `G6-Local2026` |
| Administrador de Casa Central (RADIUS) | `admin.bue` | `AdminBUE2026` |
| Administrador de la Sucursal (RADIUS) | `admin.cor` | `AdminCOR2026` |
| Clave compartida RADIUS de los equipos | — | `G6-RadiusMGMT` |

## Paso 1 – BUE-SRV-RAD01 (Services → AAA)

El servicio AAA ya está On por el punto 5 (cliente COR-WLC-01). Se agregan los equipos de red como clientes y los dos administradores como usuarios.

Packet Tracer identifica al cliente por la IP con la que el paquete llega al servidor, que es la de la interfaz de salida del equipo, no la loopback. Los equipos de la Sucursal llegan a Casa Central por dos caminos de igual costo (MAN-A y MAN-B, o los dos COR-RTR), así que llevan dos entradas, una por cada IP posible.

**Network Configuration** (Server Type: Radius, Key: `G6-RadiusMGMT`):

| Client Name | Client IP | Por qué esa IP |
|---|---|---|
| BUE-RTR-01 | 10.10.100.2 | Sale por Gi0/0 (VLAN 100) |
| BUE-RTR-02 | 10.10.100.3 | Sale por Gi0/0 (VLAN 100) |
| BUE-DSW-01 | 10.10.60.2 | SVI de la VLAN 60, donde está el servidor |
| BUE-DSW-02 | 10.10.60.3 | SVI de la VLAN 60 |
| BUE-ASW-01 | 10.10.99.11 | SVI de gestión |
| BUE-ASW-02 | 10.10.99.12 | SVI de gestión |
| COR-RTR-01-A | 172.16.1.3 | Camino por MAN-A |
| COR-RTR-01-B | 172.16.2.3 | Camino por MAN-B |
| COR-RTR-02-A | 172.16.1.4 | Camino por MAN-A |
| COR-RTR-02-B | 172.16.2.4 | Camino por MAN-B |
| COR-DSW-01-A | 10.20.100.1 | Camino por COR-RTR-01 |
| COR-DSW-01-B | 10.20.100.5 | Camino por COR-RTR-02 |
| COR-ASW-01 | 10.20.99.11 | SVI de gestión |
| COR-ASW-02 | 10.20.99.12 | SVI de gestión |

La entrada de COR-WLC-01 (10.20.99.10, clave `RadiusCOR2026`) se deja como está.

**User Setup:** `admin.bue` / `AdminBUE2026` y `admin.cor` / `AdminCOR2026`.

## Paso 2 – Aplicar los scripts

1. Primero BUE-SRV-RAD01 (paso 1), para que el primer login ya pueda validarse contra RADIUS.
2. Después los equipos de la empresa, empezando por los de acceso y terminando por los routers: si algo falla en un router, el resto de la red sigue administrable.
3. Al final los cuatro equipos de Internet.
4. Si `crypto key generate rsa general-keys modulus 1024` pide el tamaño de la clave, escribir `1024`.
5. Mantener la consola abierta hasta probar el SSH desde la PC de Ingeniería. Si algo falla, el usuario `contingencia` sigue entrando por consola.

## Paso 3 – Pruebas

| # | Desde | Acción | Resultado esperado | Subpunto |
|---|---|---|---|---|
| 1 | Consola de cualquier equipo | Abrir la CLI | Banner y pedido de `Username:` | 6.1, 6.6 |
| 2 | Consola | Ingresar `admin.bue` y luego `enable` | Pide el enable secret para pasar a `#` | 6.1 |
| 3 | BUE-PC-ING-01 | `ssh -l admin.bue 10.255.0.1` | Banner, login por RADIUS y prompt `BUE-RTR-01>` | 6.3, 6.4 |
| 4 | BUE-PC-ING-01 | `ssh -l admin.bue 10.10.99.11` | Entra a BUE-ASW-01 por la VLAN de MGMT | 6.2 |
| 5 | COR-PC-ING-01 | `ssh -l admin.cor 10.255.0.11` | Entra a COR-RTR-01 | 6.3, 6.4 |
| 6 | BUE-PC-USR-01 | `ssh -l admin.bue 10.255.0.1` | Conexión rechazada (ACL 99) | 6.5 |
| 7 | BUE-PC-ING-01 | `telnet 10.255.0.1` | Conexión rechazada (solo SSH) | 6.4 |
| 8 | BUE-RTR-01 | `show access-lists 99` | Coincidencias en el `permit` y el `deny` | 6.5 |
| 9 | BUE-SRV-RAD01 | Apagar el servicio AAA y repetir la prueba 3 con `admin.bue` y con `contingencia` | `admin.bue` falla; `contingencia` entra (respaldo local) | 6.4 |
| 10 | Cualquier equipo | `show ip ssh` y `show running-config \| include aaa\|radius` | SSH 2.0 habilitado; lista AAA `group radius local` | 6.4 |

Después de la prueba 9, volver a encender el servicio AAA (lo usa también la Wi-Fi de empleados).

### Resultados (aplicado en TOPOLOGIA.pkt el 08/12/2026)

Los 15 scripts se pegaron sin errores y cada equipo terminó con `write memory` OK. BUE-SRV-RAD01 tiene los 14 clientes RADIUS nuevos y los usuarios `admin.bue` y `admin.cor`.

| # | Resultado |
|---|---|
| 3 | OK: `ssh -l admin.bue 10.255.0.1` desde BUE-PC-ING-01 entra a `BUE-RTR-01>` validando contra RADIUS. |
| 4 | OK: `ssh -l admin.bue 10.10.99.11` entra a `BUE-ASW-01>`. |
| 5 | OK: `ssh -l admin.cor 10.255.0.11` desde COR-PC-ING-01 entra a `COR-RTR-01>`; `enable` pide el secret y pasa a `#`. |
| 6 | OK: desde BUE-PC-USR-01, `% Connection refused by remote host`. |
| 7 | OK: Telnet abre el puerto pero el router corta la conexión sin pedir login. |
| 9 | OK: con el AAA apagado, `admin.bue` da `% Login invalid` y `contingencia` entra por la base local (tarda cerca de un minuto por los timeouts del RADIUS). El AAA quedó encendido de nuevo. |

Las pruebas 1, 2, 8 y 10 no se corrieron por separado.

**Orden de comandos:** Packet Tracer rechaza `radius-server host` si todavía no se ejecutó `aaa new-model`. Los scripts ya tienen `aaa new-model` primero.

## Decisiones y limitaciones

- **Cada sitio administra sus equipos.** Siguiendo el diseño de la topología ("VTY solo desde la VLAN 99 del sitio"), la PC de Ingeniería de Casa Central no puede administrar los equipos de la Sucursal y viceversa. Para permitir la administración cruzada alcanza con agregar `access-list 99 permit <red MGMT del otro sitio> 0.0.0.255` antes del `deny any` (hay que borrar y recrear la ACL, porque las líneas nuevas quedan después del `deny`).
- **Enable local.** Packet Tracer no soporta `aaa authentication enable` contra RADIUS. El enable se protege con `enable secret`, que es el mismo en todos los equipos.
- **Un solo servidor AAA para Wi-Fi y gestión.** En Packet Tracer el AAA no distingue a qué servicio pertenece cada usuario, así que `empleado01` también podría pasar el login de un equipo. No obtiene privilegios: sigue haciendo falta el enable secret. En una red real se separaría con autorización por grupo (atributo `Service-Type` o `priv-lvl`).
- **Sin `ip radius source-interface`.** Por eso hay dos clientes RADIUS por equipo en la Sucursal (ver paso 1).
- **COR-RTR-LEG y ROS-RTR-01** todavía no están configurados (puntos 8 y 7). Cuando se configuren: COR-RTR-LEG lleva el mismo bloque que COR-RTR-01 y se agrega al RADIUS con la IP con la que llegue a 10.10.60.20; ROS-RTR-01 pertenece al socio de Rosario y lleva el bloque de los equipos de Internet.
- **COR-WLC-01** se administra por su interfaz web (https://10.20.99.10) con su propio usuario; no forma parte de estos scripts.
