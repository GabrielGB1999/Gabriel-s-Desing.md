---
version: alpha
name: Bauhaus 1923 — Instagram
description: Sistema visual para publicaciones informativas de Instagram basado en la Bauhaus de 1923. Formas primarias, color puro, barras negras estructurales y retícula estricta sobre un fondo de papel crema.
canvas:
  width: 1080px
  height: 1350px
  ratio: "4:5"
colors:
  paper:  "#EDE3CB"
  ink:    "#141414"
  red:    "#C8352B"
  yellow: "#EDB51C"
  blue:   "#1F5FB0"
  white:  "#FFFFFF"
typography:
  display:
    fontFamily: Archivo Black
    fontSize: 96px
    fontWeight: 400
    lineHeight: 0.92
    letterSpacing: 0
    textTransform: uppercase
  display-number:
    fontFamily: Archivo Black
    fontSize: 320px
    fontWeight: 400
    lineHeight: 0.8
    letterSpacing: -0.02em
  heading:
    fontFamily: Archivo Black
    fontSize: 64px
    fontWeight: 400
    lineHeight: 0.98
    textTransform: uppercase
  subtitle:
    fontFamily: Jost
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
  quote:
    fontFamily: Jost
    fontSize: 84px
    fontWeight: 700
    lineHeight: 1.08
  body:
    fontFamily: Jost
    fontSize: 30px
    fontWeight: 400
    lineHeight: 1.4
  body-sm:
    fontFamily: Jost
    fontSize: 26px
    fontWeight: 400
    lineHeight: 1.35
  label:
    fontFamily: Jost
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.2em
    textTransform: uppercase
spacing:
  margin:      72px
  gutter:      24px
  columns:     6
  footer:      72px
  footer-bottom: 44px
  safe-bottom: 120px
  xs:   8px
  sm:  16px
  md:  32px
  lg:  56px
  xl: 120px
stroke:
  hairline:  2px
  bar-sm:   14px
  bar-md:   22px
  bar-lg:   28px
  ring:     14px
  hatch-line: 4px
  hatch-gap:  8px
rounded:
  none: 0px
  full: 50%
components:
  circle:
    backgroundColor: "{colors.red}"
    borderRadius: "{rounded.full}"
  square:
    backgroundColor: "{colors.red}"
  triangle:
    backgroundColor: "{colors.yellow}"
    clipPath: "polygon(50% 0, 100% 100%, 0 100%)"
  ring:
    borderColor: "{colors.blue}"
    borderWidth: "{stroke.ring}"
    borderRadius: "{rounded.full}"
  black-bar:
    backgroundColor: "{colors.ink}"
    thickness: "{stroke.bar-md}"
  hatch:
    background: "repeating-linear-gradient(#141414 0 4px, transparent 4px 12px)"
  diagonal-line:
    backgroundColor: "{colors.ink}"
    height: "{stroke.hairline}"
    rotate: -38deg
  arrow:
    strokeColor: "{colors.ink}"
    strokeWidth: 7px
  label-tag:
    textColor: "{colors.ink}"
    typography: "{typography.label}"
  footer:
    typography: "{typography.label}"
    position: "bottom {spacing.footer-bottom}, left/right {spacing.margin}"
---

# Bauhaus 1923 — Instagram

Referencia visual: canvas «Sistema Bauhaus 1923 para Instagram» (lámina del sistema + carrusel de 5 láminas).

## Overview

Este sistema traduce el lenguaje gráfico de la Bauhaus de 1923 (el año de su primera gran exposición en Weimar, bajo el lema «Arte y técnica, una nueva unidad») a carruseles informativos de Instagram. Las piezas parecen carteles de la época: planos de color puro, geometría elemental, barras negras que construyen la página y tipografía pesada en mayúsculas.

El tono es **didáctico y constructivo**. Cada lámina explica una sola idea y la geometría no decora: ordena la lectura, da peso y señala. Nada es redondeado salvo el círculo, nada tiene sombra, nada tiene degradado.

Úsalo para: carruseles educativos, datos, efemérides, listas de pasos, citas, explicaciones de conceptos. No lo uses para: fotografía de producto a sangre, estética suave/pastel, interfaces con tarjetas redondeadas.

## Colors

Cinco colores planos. Nunca se mezclan, ni se aclaran, ni llevan transparencia (excepto en guías técnicas internas).

- **Paper (#EDE3CB):** fondo base, papel envejecido. Ocupa la mayor parte del lienzo.
- **Ink (#141414):** texto, barras, rayado, flechas, líneas finas. Es la estructura.
- **Red (#C8352B):** énfasis máximo. Círculo principal, número de serie, fondo de la lámina de cita.
- **Yellow (#EDB51C):** planos de datos, triángulos, bandas grandes. Sobre amarillo, el texto **siempre** es negro.
- **Blue (#1F5FB0):** bloques, barras verticales, lámina de cierre, enlaces.
- **White (#FFFFFF):** solo para texto sobre rojo, azul o negro.

**Proporción por lámina:** 60 % papel · 25 % un primario dominante · 10 % negro · 5 % los otros dos primarios.

**Contraste permitido para texto:**

| Fondo  | Texto       |
|--------|-------------|
| Paper  | Ink         |
| Yellow | Ink         |
| Red    | White o Ink |
| Blue   | White       |
| Ink    | White, Paper o Yellow |

Nunca texto amarillo o blanco sobre papel. Nunca texto rojo largo sobre azul.

## Typography

Dos familias (Google Fonts), roles fijos:

- **Archivo Black** — títulos, números gigantes, palabras clave dentro de bloques de color. Siempre en MAYÚSCULAS. Los títulos terminan en guion «-» (rasgo heredado de los carteles: `GUARDÁ Y COMPARTÍ-`, `TÍTULO-`).
- **Jost** (400 / 500 / 700) — geométrica de raíz Futura. 700 para subtítulos y citas, 400 para cuerpo, 500 en mayúsculas espaciadas (+0.2em) para etiquetas, paginación y pie.

```html
<link href="https://fonts.googleapis.com/css2?family=Archivo+Black&family=Jost:wght@400;500;700&display=swap" rel="stylesheet">
```

Reglas:
- Máximo **40 palabras** de cuerpo por lámina.
- Alineado a la izquierda, nunca justificado ni centrado (salvo un número o palabra dentro de una forma).
- Cuerpo mínimo 26 px en el lienzo de 1080 px (se lee en el móvil).
- Sin itálicas, sin subrayados, sin tipografías adicionales.
- Un número o año puede ir rotado −38° dentro del círculo, alineado con la línea diagonal.

## Layout

- **Lienzo:** 1080 × 1350 px (4:5).
- **Margen:** 72 px en los cuatro lados para todo texto. Las formas sí pueden sangrar fuera del lienzo.
- **Retícula:** 6 columnas, medianil 24 px.
- **Pie:** a 44 px del borde inferior, de margen a margen: cuenta a la izquierda (`@[TU_CUENTA]`), «Deslizá →» a la derecha (en la última lámina, la marca `BAUHAUS—1923`).
- **Etiqueta superior:** a 72 px arriba: `NN / TT · TIPO DE LÁMINA` en `label`, a veces precedida de una barrita negra de 48 × 8 px.
- **Zona segura:** los 120 px inferiores sin texto clave (la vista de perfil recorta a 3:4).

**Composición:** asimétrica. La forma grande pesa en una esquina (suele sangrar) y el título equilibra en el lado opuesto. Una barra negra en L enmarca o divide. Alterná el color dominante entre láminas consecutivas para dar ritmo al carrusel: crema → amarillo → crema/azul → rojo → azul.

## Elevation & Depth

No hay profundidad. Cero `box-shadow`, cero `filter`, cero degradados, cero opacidades decorativas. La jerarquía se logra con **escala, color y superposición plana** (un círculo rojo encima de un triángulo amarillo, una banda negra que corta un plano de color).

## Shapes

`border-radius: 0` en todo, salvo el círculo y el anillo (50 %).

Formas elementales con su pareja de color del cuestionario de Kandinsky (1923):

| Forma      | Color    | Uso típico |
|------------|----------|------------|
| Triángulo  | Yellow   | Acento agudo, base de composición |
| Cuadrado   | Red      | Bloque de peso, viñeta de lista |
| Círculo    | Blue o Red | Foco principal; el rojo grande es el héroe de portada |

Elementos de apoyo:
- **Anillo:** círculo hueco, borde 10–14 px.
- **Barras negras:** 14 / 22 / 28 px de grosor; horizontales, verticales o en L.
- **Rayado:** líneas horizontales de 4 px cada 12 px, en bloques de ~90 × 130 px. Textura, nunca contenedor de texto.
- **Línea diagonal fina:** 2 px negro a −38°, atraviesa el círculo.
- **Flecha:** trazo de 7 px, punta abierta en ángulo recto; señala el título o el avance.

Construcción en CSS (ver el YAML): triángulo con `clip-path`, rayado con `repeating-linear-gradient`, flecha y los iconos como SVG de trazo (`stroke`, sin relleno, uniones en ángulo).

## Components (plantillas de lámina)

Un carrusel estándar tiene 5 láminas. Cada plantilla es fija en 1080 × 1350.

### 01 Portada
Fondo paper. Barra vertical azul pegada al margen izquierdo desde el borde superior; barra negra en L arriba; rayado arriba a la derecha. Etiqueta `SERIE · [NOMBRE]` + `01 / 05` en rojo. Flecha + título `display` (80–96 px) en la mitad derecha superior, como pregunta o afirmación provocadora. Abajo a la izquierda: triángulo amarillo + círculo rojo grande (Ø ~440 px) superpuestos, con año rotado y línea diagonal. Bajada de 1 frase (`body`) a la derecha del círculo y bloque azul abajo a la derecha.

### 02 Dato clave
Banda amarilla superior (~600 px de alto) cerrada por una barra negra de 24 px a todo el ancho. Número gigante (`display-number`) en negro dentro de la banda; círculo rojo Ø 180 px en la esquina superior derecha. Debajo: subtítulo (`subtitle`) + cuerpo a la izquierda (~640 px de ancho); a la derecha, cuadrado azul con etiqueta y palabra clave en blanco, y rayado debajo.

### 03 Lista / pasos
Fondo paper. Barra vertical azul en el margen izquierdo a todo el alto (hace de línea de tiempo); bloque azul en la esquina superior derecha. Etiqueta roja, `heading`, intro de 1–2 líneas. Tres filas separadas por reglas negras de 6 px: forma geométrica (~132 px) + título en Archivo Black 40 px + una línea de `body-sm`. Máximo 4 filas.

### 04 Cita
Bloque rojo superior (~880 px) + barra negra de 24 px. Comillas «» negras gigantes en Archivo Black. Cita en Jost 700 (`quote`) en blanco, 2–3 líneas; atribución en `label` blanca con barrita. Debajo, en papel: cuadrado amarillo, texto de contexto (`body-sm`) y anillo azul.

### 05 Cierre / CTA
Fondo azul completo, texto blanco. Círculo rojo grande que sangra por la esquina superior derecha; barra negra en L. Título `display` con llamada a la acción (`GUARDÁ Y COMPARTÍ-`), cuerpo con la cuenta y el próximo tema. Fila de 3 iconos de trazo blanco (guardar, compartir, comentar) con etiqueta. Abajo: rectángulo amarillo, rayado y triángulo papel.

### Pie (en todas)
`label` a 44 px del borde inferior, entre márgenes. Color ink sobre papel, white sobre azul o rojo.

## Do's and Don'ts

**Sí**
- Una idea por lámina; el título dice la idea.
- Un primario manda en cada lámina, los otros apenas aparecen.
- Formas grandes que sangran del borde; texto siempre dentro del margen de 72 px.
- Contenido real. Si falta un dato, placeholder visible entre corchetes: `[TU DATO]`, `@[TU_CUENTA]`.
- Paginación `NN / TT` en cada lámina.

**No**
- Degradados, sombras, desenfoques, esquinas redondeadas, emojis.
- Más de dos familias tipográficas, itálicas o texto centrado largo.
- Estadísticas o citas inventadas.
- Texto encima del rayado o cruzado por la línea diagonal (salvo el año dentro del círculo).
- Colores fuera de la paleta (ni tonos intermedios ni versiones claras).

## Checklist para agentes

Antes de entregar una lámina, verificá:
1. ¿Mide exactamente 1080 × 1350 y todo el texto respeta 72 px de margen?
2. ¿Usa solo los 6 colores del sistema y la tabla de contraste?
3. ¿Hay un único primario dominante y es distinto al de la lámina anterior?
4. ¿Título en Archivo Black mayúsculas terminado en «-»? ¿Cuerpo ≤ 40 palabras y ≥ 26 px?
5. ¿Tiene etiqueta superior `NN / TT` y pie con cuenta?
6. ¿Ninguna sombra, degradado ni radio salvo círculo/anillo?
7. ¿Los 120 px inferiores están libres de información clave?
