Señal de seguridad e información. La forma Kandinsky + la etiqueta llevan el significado; el color solo lo refuerza.

| Tipo | Forma | Color | Cuándo |
| --- | --- | --- | --- |
| Peligro | cuadrado | `red` | Riesgo de lesión o daño irreversible |
| Atención | triángulo | `yellow` | Puede dañar el equipo o perder datos |
| Nota | círculo | `blue` | Información útil, no crítica |

- Borde `stroke-rule` en `ink`, celda de icono de 64px. Sin esquinas redondeadas ni sombras.
- Etiqueta `label` en mayúsculas y en `ink` en los tres tipos: la celda de color ya dice cuál es. Nunca `red` sobre `paper`.
- Peligro: la propia celda roja es el cuadrado, con un "!" grande en `on-red`.
- En páginas de contenido, el color y la forma de una señal no se usan para nada más (pasos, figuras, tablas). Portada y aperturas sí pueden usar la paleta completa.
- Colócala ANTES del paso que afecta, nunca después. Máx. 1 Peligro por página.
- Clase: `.bm-callout--danger|caution|note`.
