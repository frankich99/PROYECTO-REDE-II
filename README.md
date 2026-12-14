# Proyecto 08 – Servicio de Mensajería y Notificación de Presencia (XMPP)

**Curso:** Redes de Computadoras 2 (IF554AIN) · **Semestre:** 2026-II
**Universidad:** Universidad Nacional de San Antonio Abad del Cusco (UNSAAC)
**Escuela:** Ingeniería Informática y de Sistemas
**Docente:** Manuel Aurelio Peñaloza Figueroa
**Equipo:** GRUPO 5

## Descripción

Configuración y administración de un servicio de mensajería instantánea y notificación de presencia con el protocolo **XMPP** (*Extensible Messaging and Presence Protocol*): servidores y clientes XMPP.

## Requerimientos (resumen)

Detalle completo en [`REQUERIMIENTOS/`](REQUERIMIENTOS/Proyecto%2008-Servicio%20de%20Mensajer%C3%ADa%20y%20notificaci%C3%B3n%20de%20Presencia_unlocked.pdf).

- Dos servidores XMPP, cada uno instalado en una PC/laptop.
- Mínimo 4 clientes (2 smartphones + 2 PC/laptops, o 4 smartphones), con al menos 2 registrados en cada servidor.
- Indicar los puertos por defecto de los servidores.
- Configurar la comunicación entre los servidores (federación).
- Atender múltiples conexiones concurrentes de clientes.
- Cambiar los puertos de escucha de los servidores manteniendo la operatividad.
- Operatividad entre clientes de un servidor y clientes del otro.

**RFC:** 6120 (Core), 6121 (IM y Presencia), 7590 (TLS en XMPP), 7622 (Formato de dirección).

## Entregables

- Informe en PDF (sitio de descarga, instalación, configuración de servidores y clientes, cambio de puertos).
- Imágenes de la operatividad del proyecto.
- Instaladores.
- Archivos de configuración.

## Integrantes

| N.° | Código | Apellidos y Nombres |
|:---:|:------:|---------------------|
| 1 | 133962 | Choquenaira Quispe, Noe Franklin |
| 2 | 120893 | Porroa Sivana, Yeni Ruth |
| 3 | 164257 | Quispe Rimachi, Romario |
| 4 | 103179 | Yaranga Achahui, Aldo |

## Estructura del repositorio

```
PROYECTO-REDES-II/
├─ README.md
├─ REQUERIMIENTOS/        PDF con los requerimientos del proyecto
└─ latex/                 Informe en LaTeX
   ├─ main.tex            documento principal
   ├─ config/             datos.tex (nombres/códigos), preambulo.tex, comandos.tex
   ├─ portada/            portada
   ├─ capitulos/          un .tex por capítulo/proceso
   ├─ img/capturas/       capturas de pantalla
   ├─ img/logos/          logo UNSAAC
   ├─ anexos/             archivos de configuración / anexos
   └─ main.pdf            informe compilado
```

## Compilar el informe

```
cd latex
latexmk
```

Genera `latex/main.pdf` (auxiliares en `latex/build/`). Los nombres y códigos se editan en `latex/config/datos.tex`.

## Ramas

| Rama | Uso |
|------|-----|
| `main` | Rama principal (versión integrada) |
| `ramaFRANKI` | Rama de trabajo de Frank |

Flujo: cada integrante trabaja en su rama y se integra a `main` mediante Pull Request.
