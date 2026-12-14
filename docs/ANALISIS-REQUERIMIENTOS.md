# Reporte: Proyecto 08, mensajería y presencia con XMPP

Fuente: `REQUERIMIENTOS/Proyecto 08-Servicio de Mensajería y notificación de Presencia_unlocked.pdf`

## 1. Qué pide el docente, en una frase

Montar **dos servidores XMPP federados** (que se hablen entre sí), cada uno con **al menos 2 clientes**, de modo que un usuario de un servidor **chatee y vea el estado en línea** de un usuario del otro. Además hay que **cambiar los puertos** de los servidores y demostrar que todo sigue funcionando. Todo se documenta en un informe PDF con capturas, instaladores y archivos de configuración.

## 2. Requerimientos uno por uno

| Req. | Qué pide | Qué significa en la práctica | Cómo se demuestra |
|---|---|---|---|
| **6.1** | Servidor 1 en una PC/laptop | Instalar Openfire en la laptop A con el dominio `chat1` | Captura de la consola de administración en línea |
| **6.2** | Servidor 2 en otra PC/laptop | Instalar Openfire en la laptop B con un dominio **distinto**, `chat2` | Captura de la consola del servidor 2 |
| **6.3** | Al menos 4 clientes (2 celulares y 2 PC, o 4 celulares), 2 por servidor | Usuarios creados en cada servidor y clientes conectados con la IP real del servidor | Capturas de los clientes con sesión iniciada y de "Sesiones de cliente" en cada servidor |
| **6.4** | Indicar los puertos por defecto | Tabla de puertos de Openfire | Tabla en el informe, captura de la sección de puertos y `netstat -ano` |
| **6.5** | Configurar la comunicación entre servidores | Federación servidor-a-servidor por el puerto 5269 | Captura de "Sesiones de servidor" mostrando el otro dominio |
| **6.6** | Atender múltiples conexiones simultáneas | Varios clientes conectados al mismo tiempo, y si se puede un chat grupal | Captura de "Sesiones de cliente" con 2 o más conexiones activas |
| **7.2** ⭐ | Uso de los 2 servidores | Los dos operativos y federados | Lo mismo que 6.2 y 6.5 |
| **7.3** ⭐ | Unos clientes en un servidor y otros en el otro | `pc1` y `movil1` en chat1; `pc2` y `movil2` en chat2 | Lista de usuarios de cada servidor |
| **7.4** | Que todo funcione | Mensajes y presencia en tiempo real | Capturas de los chats y prueba en vivo |
| **7.5** ⭐ | Cambiar los puertos y que siga funcionando | Pasar de 5222 a otro puerto para clientes y de 5269 a otro para servidores | Tabla de puertos antes/después, `netstat` y chat funcionando después del cambio |
| **7.6** ⭐ | Clientes de un servidor hablando con clientes del otro | Chat cruzado entre dominios, por ejemplo `pc1@chat1` ↔ `movil2@chat2` | Captura del chat y de la presencia cruzada |

⭐ = da más puntos. **El núcleo del proyecto es la federación (6.5, 7.2, 7.3 y 7.6) más el cambio de puertos (7.5).** Eso es justo lo que el grupo anterior no logró.

> **Ojo con la palabra "Presencia":** el título del proyecto incluye "notificación de presencia". No basta con chatear. Hay que mostrar la **solicitud de suscripción** (agregar un contacto y que el otro acepte) y que los **cambios de estado** (En línea, Ausente, No molestar, Desconectado) se ven en el otro cliente, **también entre servidores**. Eso es lo que define el RFC 6121.

## 3. Qué debemos tener

### 3.1 Equipos

| Equipo | Cantidad | Uso |
|---|---|---|
| Laptop o PC servidor | **2** | Servidor 1 y servidor 2, con Windows 10/11 o Linux |
| PC o laptop cliente | 2 | Un cliente en cada servidor. Si se puede, que no sean las mismas laptops servidor |
| Celular | 2 o más | Un cliente en cada servidor |
| Router propio o hotspot | 1 | Red local común para todos |

> ⚠️ **Riesgo n.º 1, la red:** el Wi-Fi de la universidad suele tener **aislamiento de clientes**, es decir, los dispositivos no pueden verse entre sí. Usen un **router propio o el hotspot de un celular**. Además, cada servidor necesita una **IP fija**, ya sea por reserva en el router o configurada a mano.

### 3.2 Software (todo gratis)

| Rol | Opción recomendada | Alternativas | Plataforma | Costo |
|---|---|---|---|---|
| Servidor XMPP | **Openfire 5.x** (trae su propio Java) | ejabberd, Prosody | Windows / Linux | Gratis |
| Cliente PC | **Spark** | Gajim, Pidgin, Psi+ | Windows | Gratis |
| Cliente Android | **Conversations** (gratis en F-Droid) | Xabber, blabber.im, Monocles | Android | Gratis en F-Droid; pagado en Play Store |
| Cliente iPhone | **Monal** | Siskin IM | iOS | Gratis |
| Evidencia (opcional) | Wireshark, `netstat`, `Test-NetConnection` | — | Windows | Gratis |

Sitios de descarga para el informe: `igniterealtime.org` (Openfire y Spark), `f-droid.org` (Conversations), `xmpp.org/software`.

### 3.3 Diseño propuesto (a confirmar)

| Elemento | Servidor 1 | Servidor 2 |
|---|---|---|
| Dominio XMPP | `chat1.redes.lan` | `chat2.redes.lan` |
| IP fija (ejemplo) | 192.168.1.10 | 192.168.1.20 |
| Usuarios | `pc1`, `movil1` (y más) | `pc2`, `movil2` (y más) |
| Ejemplo de dirección (JID) | `pc1@chat1.redes.lan` | `movil2@chat2.redes.lan` |

- **Evitar el sufijo `.local`**: choca con mDNS.
- **Los dos dominios deben ser distintos.**
- El formato de las direcciones lo define el RFC 7622: `usuario@dominio/recurso`.

## 4. Lo que hay que tener en cuenta para que funcione

| # | Tema | Qué hacer | Si no se hace… |
|---|---|---|---|
| 1 | **Resolución de nombres** | En **ambos servidores**, editar `hosts` para que cada uno resuelva el dominio del otro (por ejemplo `192.168.1.20 chat2.redes.lan`) | La federación falla porque el servidor no encuentra al otro |
| 2 | **Celulares sin `hosts`** | En la app, poner la IP como servidor de conexión y el puerto (opción avanzada "hostname/port"), manteniendo el JID con el dominio | El celular no conecta |
| 3 | **Firewall de Windows** | Abrir TCP **5222 y 5269 de entrada**, y luego los puertos nuevos. La red debe estar en perfil **Privado** | Nadie conecta desde fuera de la laptop |
| 4 | **Certificados TLS autofirmados** | Aceptar el certificado en los clientes. En la configuración servidor-a-servidor de Openfire, **aceptar certificados autofirmados** o usar *dialback* | Se rechaza la federación o el login de los clientes |
| 5 | **Federación** | Activar la conexión servidor-a-servidor en los dos servidores, con lista blanca o "cualquiera" | Los dominios no se ven entre sí |
| 6 | **Cambio de puertos** | No usar puertos que Openfire ya ocupa: 5223, 5262, 5270, 5275, 5276, 7070, 7443, 7777, 9090, 9091. Ejemplo: clientes 5222→**5322**, servidores 5269→**5369** | Choques de puertos (el grupo anterior eligió 5223) |
| 7 | **Federación con puertos cambiados** | Si se cambia el puerto servidor-a-servidor, el otro servidor sigue buscando 5269. Hay que indicarle el puerto remoto, sea con la propiedad de sistema de Openfire para el puerto remoto o con un registro DNS SRV | La federación se cae después del cambio, y se pierden puntos del 7.5 |
| 8 | **Clientes con puerto cambiado** | Poner el puerto nuevo a mano en Spark y en la app del celular | Los clientes dejan de conectar |
| 9 | **Hora de los equipos** | Hora sincronizada en todos | Problemas con TLS y con el orden de los mensajes |
| 10 | **Batería del celular** | Quitar la optimización de batería a la app | Aparece desconectado o no llega la presencia |

## 5. Tabla de puertos de Openfire (para el req. 6.4)

| Puerto | Protocolo | Uso |
|---|---|---|
| **5222** | TCP | Clientes (C2S) con STARTTLS |
| 5223 | TCP | Clientes con TLS directo |
| **5269** | TCP | Servidor a servidor (S2S, federación) |
| 5270 | TCP | Servidor a servidor con TLS directo |
| 5262 / 5263 | TCP | Connection manager |
| 5275 / 5276 | TCP | Componentes externos |
| 7070 / 7443 | TCP | HTTP-BOSH y WebSocket (clientes web) |
| 7777 | TCP | Proxy de transferencia de archivos |
| **9090 / 9091** | TCP | Consola de administración (HTTP / HTTPS) |

## 6. Secuencia de trabajo, en orden

1. **Planificar:** dominios, IPs, usuarios, puertos y responsable de cada parte.
2. **Red:** router propio, IPs fijas y prueba de `ping` entre todos los equipos.
3. **Servidor 1:** instalación y asistente (dominio, base de datos interna, admin), usuarios `pc1` y `movil1`.
4. **Servidor 2:** lo mismo con `chat2` y los usuarios `pc2` y `movil2`.
5. **Firewall y `hosts`** en los dos servidores, y probar los puertos con `Test-NetConnection IP -Port 5222/5269`.
6. **Clientes en un solo servidor:** Spark y celular en cada servidor, chat y presencia dentro del mismo dominio (6.3 y 6.6).
7. **Federación:** activar servidor-a-servidor y comprobar las sesiones de servidor (6.5 y 7.2).
8. **Chat cruzado:** agregar el contacto del otro dominio, aceptar la suscripción, chatear y cambiar estados (7.3 y 7.6).
9. **Cambio de puertos:** modificar, reiniciar, reconfigurar clientes y el puerto remoto, y repetir el paso 8 (7.5).
10. **Recolectar** instaladores, archivos de configuración y capturas.
11. **Informe** en LaTeX.

## 7. Capturas obligatorias

| # | Captura | Requerimiento |
|---|---|---|
| 1 | Página de descarga de Openfire, Spark y la app móvil | Entregable |
| 2 | Pasos del asistente de instalación (servidor 1 y servidor 2) | 6.1, 6.2 |
| 3 | Consola de cada servidor en línea | 6.1, 6.2 |
| 4 | Usuarios creados en cada servidor | 6.3, 7.3 |
| 5 | Archivo `hosts` y reglas del firewall | Configuración |
| 6 | Tabla de puertos por defecto y `netstat -ano` | 6.4 |
| 7 | Configuración de Spark y del celular (servidor, puerto, JID) | 6.3 |
| 8 | Sesiones de cliente con varias conexiones a la vez | 6.6 |
| 9 | Configuración servidor-a-servidor y sesiones de servidor con el otro dominio | 6.5, 7.2 |
| 10 | Solicitud de suscripción entre dominios y aceptación | 7.6 (presencia) |
| 11 | Chat cruzado `@chat1` ↔ `@chat2`, en PC y en celular | 7.6 |
| 12 | Cambios de estado vistos desde el otro servidor | Presencia |
| 13 | Puertos antes y después, `netstat` después y chat funcionando con los puertos nuevos | 7.5 |
| 14 | (Extra) Wireshark mostrando el stream XMPP en el puerto | Valor añadido |

## 8. Entregables finales

| Entregable | Contenido |
|---|---|
| **PDF del informe** (`main.pdf`) | Sitios de descarga, instalación, configuración de servidores y clientes, puertos por defecto, federación, cambio de puertos, pruebas y conclusiones |
| **Imágenes** | Las capturas de la sección 7, en `latex/img/capturas/` |
| **Instaladores** | Openfire (.exe), Spark (.exe) y el APK del cliente. Ojo: pesan mucho para GitHub (límite de 100 MB por archivo), así que mejor en Drive con el enlace en el informe |
| **Archivos de configuración** | `conf/openfire.xml` de cada servidor, `hosts`, comandos del firewall y la lista de propiedades del sistema modificadas. Ojo: Openfire guarda la mayoría de su configuración **en la base de datos**, no en `openfire.xml`, así que también hay que exportar o capturar las propiedades del sistema |

## 9. Estructura sugerida del informe

1. Introducción y objetivos
2. Marco teórico: XMPP, arquitectura, formato de direcciones y stanzas; RFC 6120, 6121, 7590 y 7622
3. Diseño de la solución: topología, dominios, IPs, usuarios y tabla de puertos
4. Instalación de los servidores (descarga y pasos)
5. Configuración de los servidores: usuarios, firewall, `hosts` y TLS
6. Configuración de los clientes (PC y celular)
7. Federación servidor-a-servidor
8. Cambio de puertos de escucha
9. Pruebas de funcionamiento: concurrencia, presencia y chat cruzado
10. Conclusiones y recomendaciones
11. Anexos: archivos de configuración y enlaces a los instaladores

## 10. Riesgos principales

| Riesgo | Probabilidad | Mitigación |
|---|---|---|
| Wi-Fi con aislamiento de clientes | Alta | Router propio o hotspot |
| Firewall bloqueando puertos | Alta | Reglas de entrada y perfil Privado |
| La federación no levanta | Media | `hosts` en los dos servidores, aceptar certificados autofirmados, revisar los logs de Openfire |
| La federación se rompe al cambiar el puerto servidor-a-servidor | Media | Configurar el puerto remoto, o cambiar primero solo el de clientes y luego el de servidores |
| La IP de un servidor cambia | Media | Reserva en el router o IP estática |
| No hay celular iPhone o Android a mano | Baja | Se aceptan 2 celulares + 2 PC, o 4 celulares |

## Pendientes por confirmar

- Fecha de entrega: el PDF dice `dd/mm/aaaa`.
- Datos de los otros 4 integrantes y reparto de roles (sugerencia: servidor 1, servidor 2, clientes, red/firewall, informe).
- Sistema operativo de las 2 laptops servidor (Windows o Linux).
- Si se usará Openfire en los dos servidores (recomendado).

---

## Anexo: lecciones del documento de apoyo (grupo 2025)

Fuente: `DOCUMENTO DE APOYO/Documento sin título (1).pdf` (informe de otro grupo, del mismo curso y docente).

- Es un **borrador incompleto**: usa Openfire 5.0.3, Java 17, Spark, HSQLDB y Windows 11.
- Tenía **un solo servidor** y **no hizo federación**.
- Cambió el puerto de clientes a **5223**, que **choca con el TLS directo** que Openfire ya usa.
- Usó **127.0.0.1** en Spark, que solo sirve en el mismo PC del servidor.
- No tiene capturas del celular, repite capturas y deja marcadores "FALTA TU FOTO".
- Cumplió cerca del **40 %** de los requerimientos. **No hay que copiarlo.**
