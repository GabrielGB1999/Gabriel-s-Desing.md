Señal de seguridad e información. La forma Kandinsky + la etiqueta llevan el significado; el color solo lo refuerza.

| Tipo | Forma | Color | Cuándo |
| --- | --- | --- | --- |
| Advertencia | triángulo | `yellow` | Riesgo de que una persona se lastime |
| Aviso | cuadrado | `red` | Daño material, pérdida de datos o exposición de claves, sin riesgo para personas |
| Nota | círculo | `blue` | Información útil, no crítica |

Palabras de señal según ISO 3864-2 / IEC/IEEE 82079-1: el triángulo de alerta (!) se reserva para riesgos de lesión, por eso solo lo lleva la Advertencia. Si alguna vez hiciera falta un riesgo de muerte o lesión grave muy probable, la palabra es "Peligro" con la misma forma de triángulo.

- Borde `stroke-rule` en `ink`, celda de icono de 64px. Sin esquinas redondeadas ni sombras.
- Etiqueta `label` en mayúsculas y en `ink` en los tres tipos: la celda de color ya dice cuál es. Nunca `red` sobre `paper`.
- Aviso: la propia celda roja es el cuadrado, con un "!" grande en `on-red`.
- En páginas de contenido, el color y la forma de una señal no se usan para nada más (pasos, figuras, tablas). Portada y aperturas sí pueden usar la paleta completa.
- Colócala ANTES del paso que afecta, nunca después. Advertencias y Avisos nunca van en la marginalia.
- Clase: `.bm-callout--caution` (Advertencia), `.bm-callout--danger` (Aviso), `.bm-callout--note` (Nota). Los nombres de clase se mantienen por compatibilidad.
