# Recursos para la ficha de Google Play

Play Console → **Crecimiento → Presencia en Play Store → Ficha de Play Store principal → Recursos visuales**.

| Campo de Play Console | Archivos | Tamaño |
|---|---|---|
| **Ícono de la app** * | `icono-512.png` | 512×512 |
| **Gráfico de funciones** * | `grafico-destacado.png` | 1024×500 |
| **Capturas de teléfono** * | `telefono-1` … `telefono-6` | 1080×1920 (9:16) |
| **Tablet de 7 pulgadas** * | `tablet7-1` … `tablet7-4` | 1080×1920 (9:16) |
| **Tablet de 10 pulgadas** * | `tablet10-1` … `tablet10-4` | 2560×1440 (16:9) |
| Dispositivos plegables (opcional) | `plegable-desplegado-1x1`, `plegable-desplegado-4x3`, `plegable-plegado-10x16` | 1800×1800, 2048×1536, 1200×1920 |
| Computadoras (opcional, 4 a 8) | `escritorio-1` … `escritorio-8` | 1920×1080 (16:9) |
| Video, Android XR | Déjalos vacíos | — |

Todos son PNG dentro de los límites de proporción y tamaño de Google.

Para regenerar las de tablet y plegable después de cambiar la app: `python3 -m http.server 8766` en la raíz del repo y, en otra terminal, `node tools/play-store-capturas.js store`.
