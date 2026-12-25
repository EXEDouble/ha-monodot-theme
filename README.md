# Monodot

**Tema oscuro para Home Assistant, con títulos en matriz de puntos. Usa negro, gris y blanco, y no necesita plugins.**

![Panel de Home Assistant con Monodot](docs/images/monodot.png)

<sub>Capturas reales de Home Assistant 2026.12.3 con entidades de demostración. Solo están instalados Monodot y sus fuentes, y todas las tarjetas son de serie.</sub>

Monodot es un solo archivo, `themes/monodot.yaml`. Contiene variables de estilo de Home Assistant y nada más, así que no necesita card-mod ni otros plugins. Cambia el aspecto de toda la interfaz: menú, ajustes, diálogos y todas las tarjetas que usan las variables estándar.

## Índice

1. [Antes y después](#antes-y-después)
2. [Más capturas](#más-capturas)
3. [Paleta](#paleta)
4. [Tipografía](#tipografía)
5. [Requisitos](#requisitos)
6. [Instalación](#instalación)
7. [Activar el tema](#activar-el-tema)
8. [Cargar las fuentes](#cargar-las-fuentes)
9. [Comprobar que funciona](#comprobar-que-funciona)
10. [Problemas frecuentes](#problemas-frecuentes)
11. [Actualizar y desinstalar](#actualizar-y-desinstalar)
12. [Límites](#límites)
13. [Extra: Monodot Cards](#extra-monodot-cards)
14. [Licencia](#licencia)

## Antes y después

Este es el mismo panel con las mismas tarjetas. Solo cambia el tema.

| Tema por defecto | Monodot |
| :---: | :---: |
| ![Tema por defecto](docs/images/default.png) | ![Monodot](docs/images/monodot.png) |

## Más capturas

| Diálogo de una luz | Configuración |
| :---: | :---: |
| ![Diálogo](docs/images/dialog.png) | ![Configuración](docs/images/settings.png) |

| Móvil · inicio | Móvil · clima | Móvil · luz |
| :---: | :---: | :---: |
| ![Inicio en el móvil](docs/images/mobile-inicio.png) | ![Clima y persianas en el móvil](docs/images/mobile-clima.png) | ![Diálogo de una luz en el móvil](docs/images/mobile-luz.png) |

## Paleta

![Paleta de Monodot](docs/images/palette.png)

| Uso | Color | Variable principal |
| --- | --- | --- |
| Fondo | `#000000` | `primary-background-color` |
| Tarjeta | `#111111` | `card-background-color` |
| Fondo secundario | `#0d0d0d` | `secondary-background-color` |
| Campos de formulario | `#161616` | `ha-color-form-background` |
| Bordes | `#262626` | `divider-color` |
| Texto | `#f2f2f2` | `primary-text-color` |
| Texto secundario | `#8c8c8c` | `secondary-text-color` |
| Texto desactivado | `#4d4d4d` | `disabled-text-color` |
| Acento y avisos | `#d71921` | `accent-color`, `error-color` |
| Luces encendidas | `#f5b82e` | `state-light-active-color` |
| Correcto | `#5fd16e` | `success-color` |

Formas: las tarjetas tienen esquinas de 20 px, un borde de 1 px y ninguna sombra. Los diálogos tienen esquinas de 24 px y los botones son píldoras.

Solo hay modo oscuro. Monodot aplica sus colores aunque el sistema esté en modo claro.

## Tipografía

| Fuente | Dónde se ve |
| --- | --- |
| [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) | Todo el texto: menú, tarjetas, diálogos y ajustes |
| [Doto](https://fonts.google.com/specimen/Doto) | Títulos de las tarjetas clásicas, los que se ponen con `title:` (por ejemplo, «Sensores» en la captura) |
| [Space Mono](https://fonts.google.com/specimen/Space+Mono) | Código y editores YAML |

> [!NOTE]
> Doto **no** aparece en las tarjetas de encabezado (`type: heading`) ni en los números grandes, como la hora o la temperatura. Esas partes no leen ninguna variable de fuente que un tema pueda cambiar.

## Requisitos

- Home Assistant **2026.11 o superior** para instalar desde la interfaz (Marketplace). Está probado en la **2026.12.3**.
- En versiones anteriores, usa la instalación manual.
- La carpeta `themes` tiene que estar activada en `configuration.yaml` (ver el [paso B.2](#b-manual)).

## Instalación

Elige **una** de las dos opciones.

### A. Desde la interfaz (Marketplace)

Desde la versión 2026.11, Home Assistant trae HACS integrado con el nombre de **Marketplace**. Para usarlo necesitas tener una cuenta de GitHub conectada.

1. Ve a **Configuración → Marketplace**.
2. Abre el menú **⋮** y elige **Añadir desde enlace**.
3. Pega `https://github.com/EXEDouble/ha-monodot-theme`, elige el tipo **Tema** y confirma.
4. Busca **Monodot** y pulsa **Descargar**.

Home Assistant recarga los temas solo cuando termina la descarga. Sigue en [Activar el tema](#activar-el-tema).

### B. Manual

**B.1. Copia el tema** en la carpeta `themes`, junto a `configuration.yaml`. Puedes hacerlo con `git`:

```bash
cd /config            # carpeta de configuración de Home Assistant
mkdir -p themes
git clone https://github.com/EXEDouble/ha-monodot-theme.git themes/monodot
```

Si no usas `git`, descarga el zip del repositorio y copia `themes/monodot.yaml` en `themes/monodot/monodot.yaml`. El nombre de la subcarpeta da igual.

**B.2. Comprueba que la carpeta `themes` está activada:**

```bash
grep -n -A1 "^frontend:" configuration.yaml
```

Tiene que aparecer esto:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

Si no aparece, añádelo a `configuration.yaml`. Si ya existe un bloque `frontend:`, añade solo la línea `themes:` dentro de él. Después reinicia Home Assistant (**Configuración → Sistema → Reiniciar**).

Si la línea ya estaba, no hace falta reiniciar. Basta con ir a **Herramientas para desarrolladores → Acciones** y ejecutar `frontend.reload_themes`.

## Activar el tema

Puedes activarlo **solo para tu usuario**:

1. Pulsa tu nombre, abajo a la izquierda.
2. En **Tema**, elige **Monodot**.

O puedes activarlo **para todos los usuarios**, como tema por defecto, con esta acción:

```yaml
action: frontend.set_theme
data:
  name: Monodot
```

## Cargar las fuentes

Un tema no puede cargar fuentes por su cuenta. Sin este paso, Monodot funciona igual, pero se ve con la fuente del sistema.

1. Ve a **Configuración → Paneles de control**, abre el menú **⋮** (arriba a la derecha) y elige **Recursos**. También puedes ir directo a `/config/lovelace/resources`.
2. Pulsa **Añadir recurso** y rellena:
   - **URL:**
     ```
     https://fonts.googleapis.com/css2?family=Doto:wght@700;900&family=Space+Grotesk:wght@400;500;700&family=Space+Mono&display=swap
     ```
   - **Tipo:** Hoja de estilo
3. Recarga el navegador ignorando la caché: **Ctrl + Mayús + R** (o **Cmd + Mayús + R** en macOS). En la app del móvil, ve a **Configuración de la app → Depuración → Recargar** o cierra la app y vuelve a abrirla.

> [!TIP]
> Si no quieres depender de Google, descarga las fuentes en `www/fonts/` y crea en `www/` un archivo CSS con tus `@font-face`. Después añade ese archivo como recurso con la ruta `/local/…`.

## Comprobar que funciona

- El fondo es negro puro y las tarjetas son gris muy oscuro con un borde fino.
- El texto del menú lateral sale en Space Grotesk.
- Una tarjeta de entidades con `title:` muestra el título en puntos (Doto).

Si el color está bien pero las fuentes no, revisa [Cargar las fuentes](#cargar-las-fuentes).

## Problemas frecuentes

**Monodot no aparece en la lista de temas.**
Revisa el paso B.2 y comprueba que el archivo está en `themes/<carpeta>/monodot.yaml`. Después ejecuta `frontend.reload_themes`. Si sigue sin salir, busca errores de YAML en **Configuración → Sistema → Registros**.

**Las fuentes no cambian.**
Comprueba que el recurso es de tipo **Hoja de estilo** y no **Módulo JavaScript**. Después recarga ignorando la caché.

**Algunos títulos no salen en puntos.**
Es lo normal. Lee la nota de [Tipografía](#tipografía).

**Una tarjeta de reproducción sale con fondo de color.**
Ese color sale de la carátula de lo que suena. Lo pone Home Assistant y el tema no puede cambiarlo.

**Una tarjeta de otro autor no cambia de color.**
Esa tarjeta usa colores fijos en vez de las variables estándar. Monodot no la modifica a propósito, porque eso necesitaría card-mod.

## Actualizar y desinstalar

**Actualizar.** Si lo instalaste con Marketplace, Home Assistant te avisa cuando hay una versión nueva. Si lo instalaste a mano, ejecuta `git -C themes/monodot pull` y luego `frontend.reload_themes`.

**Desinstalar.** Primero elige otro tema en tu perfil. Si lo pusiste para todos, ejecuta `frontend.set_theme` con `name: default`. Después:

- Si lo instalaste con Marketplace, bórralo desde **Marketplace**.
- Si lo instalaste a mano, borra la carpeta `themes/monodot`.

Por último, quita el recurso de las fuentes en **Configuración → Paneles de control → ⋮ → Recursos**.

## Límites

- Solo funciona en modo oscuro.
- Las fuentes se cargan con un recurso aparte (ver arriba).
- El tema no puede cambiar el diseño de las tarjetas: sus formas, sus tamaños o qué muestran. Solo cambia colores, fuentes, bordes y esquinas.

## Extra: Monodot Cards

> [!IMPORTANT]
> Esto **no** forma parte del tema. Es un repositorio aparte con tarjetas propias. Las capturas de arriba no usan ninguna de ellas.

[**Monodot Cards**](https://github.com/EXEDouble/ha-monodot-cards) es un pack de tarjetas hechas para Monodot: la hora con el tiempo y un calendario, de momento.

![Monodot Cards](docs/images/cards.png)

## Licencia

[GPL-3.0-or-later](LICENSE). Copyright © 2026 Ahmed Allouch Beghiel (@itsmedd).

Puedes usarlo, modificarlo y compartirlo. Si distribuyes una versión modificada, tiene que seguir bajo la misma licencia, mantener el aviso de autoría e indicar qué cambiaste.
