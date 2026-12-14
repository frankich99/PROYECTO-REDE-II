# Informe LaTeX — Proyecto 08 (XMPP)

Compilar (dentro de `latex/`):

```
latexmk
```

Salida: `main.pdf` (auxiliares en `build/`). Limpiar: `latexmk -C`.

## Estructura

| Ruta | Uso |
|---|---|
| `main.tex` | Documento principal; activa índices/capítulos descomentando líneas |
| `config/datos.tex` | **Nombres, códigos, docente, título** (editar aquí) |
| `config/preambulo.tex` | Paquetes (tablas, figuras, código, idioma) |
| `config/comandos.tex` | Colores, `\captura{archivo}{leyenda}{etiqueta}`, estilos de código |
| `portada/` | Portada |
| `capitulos/` | Un `.tex` por capítulo/proceso |
| `img/capturas/` | Capturas de pantalla (se referencian solo por nombre) |
| `img/logos/` | Logo UNSAAC |
| `anexos/` | Archivos de configuración / anexos |

Ejemplos: `\captura{login}{Inicio de sesión}{fig:login}` · `\begin{lstlisting}[style=xml]...` (estilos: `bash`, `xml`, `config`).
