# Manual Bauhaus

Sistema de diseño para manuales de usuario: la **claridad modular de una revista** (rejilla, índice, pasos numerados, marginalia) vestida con **geometría Bauhaus** (rojo, azul, amarillo, negro sobre crema; círculo, cuadrado, triángulo; filetes gruesos).

## Qué tomamos de cada referencia

| Referencia | Se queda | Se transforma |
| --- | --- | --- |
| Revista azul/crema | Rejilla de 12 columnas, índice con banda vertical, pasos 01–06 en línea de tiempo, bloques icono + texto corto, datos destacados, fotos en blanco y negro | El azul único pasa a una paleta primaria con roles fijos |
| Plantilla Bauhaus (proyecto) | Crema `paper`, bloques de color planos, filetes negros gruesos, flechas, círculos, numerales enormes, asimetría | Se limita a **un gesto geométrico por página** para no competir con el texto |
| Web "Form / Color / Grid" | Paleta exacta (#D83A2E, #2F6DB5, #F2C230, #111111, #F7F2E8), cuadrícula de filetes, navegación 01 / 03 | Se adapta a papel y a PDF |

**Regla de oro:** la geometría decora los márgenes y las aperturas; el texto de instrucciones vive siempre en una columna limpia sobre `paper`.

**Regla de las señales:** en las páginas de contenido (pasos, figuras, tablas, marginalia) el rojo, el amarillo, el triángulo y el cuadrado relleno pertenecen SOLO a los avisos, para que el lector confíe en ellos. La portada y las aperturas de capítulo, que no llevan avisos, usan la paleta completa.

## Fundamentos de contenido

- **Voz:** directa, en imperativo y tuteo: "Conecta el cable", no "Se debe conectar el cable".
- **Un paso, una acción.** Máx. 20 palabras. Qué hacer, luego el resultado esperado.
- **Títulos de capítulo en MAYÚSCULAS** (`h1`); secciones con mayúscula inicial (`h2`).
- **Nombres de la interfaz** tal como están rotulados en el equipo, en `.bm-key` o `code`.
- **Números con unidad** y espacio: "65 W", "0 a 40 °C". Decimal con coma.
- **Ejemplo:** ✗ "Es recomendable que el usuario proceda a pulsar el botón de encendido." → ✓ "Mantén pulsado Power 3 segundos."

## Fundamentos visuales

**Color — roles, no decoración**

| Token | Rol |
| --- | --- |
| `paper` / `paper-2` | Ground de página / zonas secundarias |
| `ink` | Texto, filetes, formas negras |
| `red` | Aviso y acento mayor. Texto rojo: `red-text` |
| `blue` | Información, pasos numerados |
| `blue-deep` | Campos grandes editoriales y enlaces (portadas, banda de índice) |
| `yellow` | Advertencia y numeral de capítulo |

- Máx. **3 colores** de bloque por página doble. El amarillo nunca lleva texto que no sea `ink`.
- Texto de instrucciones siempre en `ink`; `ink-muted` solo para pies, marginalia, capítulo en el pie y números de página.
- En ilustraciones, una sola pieza resaltada en `blue`; el resto en `ink` y `paper`.
- Rojo y azul de relleno solo con `on-red` / `on-blue`. Contraste ≥ 4.5:1 en ambos temas; en impresión nunca dependas solo del color: usa la forma y la etiqueta.

**Tipografía:** Jost (geométrica, estilo Futura) para títulos y numerales; Inter para el texto; IBM Plex Mono para códigos y valores. Texto de instrucciones 16/26 (`body`), medida 60–72 caracteres.

**Rejilla:** base 8 pt. Página con 12 columnas, margen `space-6`, gutter `space-4`. Texto principal en 8 columnas; **marginalia en 3 columnas** (notas, figuras pequeñas, datos) como en la revista.

**Formas y líneas:** esquinas rectas (`radius-none`); círculos solo para numerales y marcadores (`radius-circle`). Sin sombras ni degradados: la jerarquía se dibuja con `stroke-hair`, `stroke-rule` y `stroke-bar`.

**Imágenes:** fotos en blanco y negro, recortadas a la rejilla, con un bloque plano de color detrás. Ilustraciones técnicas con la paleta primaria sobre `paper-2`.

## Señales y formas

Cada nivel de aviso tiene una forma (Kandinsky) y una etiqueta, así que no depende del color:

- **Triángulo amarillo** — Advertencia (riesgo de lesión; único con el símbolo de alerta)
- **Cuadrado rojo** — Aviso (datos, claves o daño material)
- **Círculo azul** — Nota / información

Flechas rectas negras (`.bm-next`, línea `stroke-rule` + punta) indican "continúa en…" y dirección de movimiento en figuras.

## Plantillas de página

1. **Portada:** gran bloque de color, título `display` en MAYÚSCULAS, una sola composición geométrica.
2. **Índice:** componente `Contents` en página izquierda, introducción en la derecha.
3. **Apertura de capítulo:** componente `Chapter`.
4. **Procedimiento:** componente `Spread`: `Steps` en 8 columnas, `Callout` y datos en las 3 de marginalia, `PageFooter` abajo.
5. **Referencia:** `SpecTable` + figura con marcadores.

## Componentes

`Cover` · `Chapter` · `Contents` · `Steps` · `Callout` · `SpecTable` · `Figure` · `PageFooter` · `Spread`. Cada uno tiene su guía y vista previa; las clases `.bm-*` están en `components/bundle.css` y usan solo los tokens.

## Hacer / No hacer

- ✓ Un gesto geométrico por página; ✗ formas detrás del texto de pasos.
- ✓ Avisos antes del paso afectado; ✗ avisos al final del capítulo.
- ✓ Fotos B/N + un bloque de color; ✗ fotos a todo color sobre bloques de color.
- ✓ Aviso = cuadrado + etiqueta; ✗ solo "texto rojo".
- ✓ Modo oscuro para pantalla (`dark`); papel e impresión siempre en `light`.
