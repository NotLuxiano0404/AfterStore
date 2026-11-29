# Recursos gráficos de Afterstore

Esta carpeta contiene las imágenes utilizadas por la interfaz del sitio.

## Archivos actuales

| Archivo | Uso |
| --- | --- |
| `afterstorelogo1.png` | Logotipo de Afterstore. Se utiliza en la identidad visual de la página, el encabezado y el pie de página. |
| `robuxlogo1.png` | Icono gráfico utilizado en las tarjetas y fichas demostrativas de la categoría Roblox. |

## Cómo utilizar las imágenes

Desde el archivo `index.html`, referencia los recursos con rutas relativas a la raíz del repositorio:

```html
<img src="assets/images/afterstorelogo1.png" alt="Logo de Afterstore">
<img src="assets/images/robuxlogo1.png" alt="">
```

Añade un texto alternativo descriptivo cuando la imagen aporte información. Para imágenes puramente decorativas, utiliza `alt=""`.

## Recomendaciones

- Conserva los nombres de archivo en minúsculas y sin espacios.
- Optimiza el peso de las imágenes para favorecer la carga en móviles.
- Utiliza PNG, WebP o JPG según las necesidades de transparencia y calidad.
- Mantén aquí los recursos gráficos del sitio y actualiza este documento cuando agregues, elimines o cambies imágenes.

Los archivos de esta carpeta son recursos visuales; la estructura y el comportamiento de la página se mantienen en `index.html`.
