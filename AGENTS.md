# Contexto del proyecto (cargar siempre)

## Proyecto
- **Proyecto 08:** Servicio de mensajería y notificación de presencia con **XMPP**.
- Curso: Redes de Computadoras 2 (IF554AIN), 2026-II, UNSAAC, Escuela Profesional de Ingeniería Informática y de Sistemas.
- Docente: Manuel Aurelio Peñaloza Figueroa.
- Requerimientos oficiales: `REQUERIMIENTOS/` (PDF).

## Usuario
- Choquenaira Quispe, Noe Franklin (código 133962), GitHub `frankich99`.
- Faltan 4 integrantes por registrar.
- Responder siempre en **español**.
- Si dice "no hagas nada todavía" o "solo analiza": entregar solo un reporte, sin editar archivos.

## Regla obligatoria
Antes de trabajar en el informe o en la implementación, **leer `docs/ANALISIS-REQUERIMIENTOS.md`**. Es la referencia principal (requerimientos uno por uno, riesgos, capturas, entregables).

## Resumen clave
- **Núcleo del proyecto (más puntos):** federación entre 2 servidores (6.5, 7.2, 7.3, 7.6) y cambio de puertos (7.5). La **presencia** (suscripción y estados) también debe demostrarse entre servidores.
- **Stack:** Openfire en los 2 servidores, Spark en PC, Conversations (F-Droid) o Monal en el celular.
- **Diseño tentativo:** dominios `chat1.redes.lan` y `chat2.redes.lan`, IPs fijas, 2 clientes por servidor.
- **Puertos por defecto:** 5222, 5223, 5269, 5270, 9090/9091, 7070/7443, 7777, 5262, 5275/5276.
- **Puertos nuevos propuestos:** 5322 (clientes) y 5369 (servidores). No usar 5223 ni otros ya ocupados. Al cambiar el puerto servidor-a-servidor, configurar el puerto remoto.
- **Riesgos:** aislamiento del Wi-Fi, firewall, `hosts` en los dos servidores, certificados autofirmados.
- El documento de apoyo (`DOCUMENTO DE APOYO/`) es de otro grupo y está incompleto: usarlo solo como referencia, no copiarlo.

## Repo y ramas
- `main` (principal) y `ramaFRANKI` (trabajo de Frank).
- Commits en `ramaFRANKI` e integración por Pull Request.
- No hacer merge a `main` ni `push --force` sin pedido explícito.

## Informe LaTeX (`latex/`)
- Datos en `config/datos.tex`; capítulos en `capitulos/`; capturas en `img/capturas/` con `\captura{archivo}{leyenda}{etiqueta}`.
- Salida única: `latex/main.pdf`. Compilar con `latexmk` dentro de `latex/`.
- Portada formal estilo UNSAAC; la etiqueta es "Presentado por:" en **negrita**, no cursiva.

## Entorno
- `latexmk` (MiKTeX) y los comandos git que escriben en `.git` (commit/push) fallan en el sandbox: ejecutarlos con BypassSandbox:true.
