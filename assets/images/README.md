# recursos gráficos de afterstore

esta carpeta contiene las imágenes utilizadas por la interfaz del sitio.

## archivos actuales

| archivo | uso |
| --- | --- |
| `afterstorelogo1.png` | logotipo de afterstore; aparece en la identidad visual, la cabecera, la portada, la pantalla de carga y el pie de página. |
| `robloxlogo1.png` | logotipo de roblox utilizado en la categoría y en la sección de artículos. |
| `robuxlogo1.png` | icono gráfico de las tarjetas y fichas demostrativas de cantidades de robux. |
| `robloxbackground1.jpeg` | imagen de fondo utilizada en la tarjeta de la categoría roblox. |
| `fortnitelogo.png` | logotipo de Fortnite utilizado en la tarjeta de V-Bucks y en su página de categoría. |
| `fortnitebanner.jpeg` | imagen de fondo de la tarjeta de V-Bucks. |
| `minecraftlogo.png` | logotipo de Minecraft utilizado en la tarjeta de Minecoins y en su página de categoría. |
| `minecraftbanner.jpeg` | imagen de fondo de la tarjeta de Minecoins. |
| `genshinlogo.png` | logotipo de Genshin Impact utilizado en la tarjeta de Genesis Crystals y en su página de categoría. |
| `genshinlogo.jpg` | variante adicional del logotipo de Genshin Impact, conservada como recurso alternativo. |
| `genshinbanner.jpeg` | imagen de fondo de la tarjeta de Genesis Crystals. |
| `images (3).png` | logotipo asignado a la categoría FC Points (EA Sports FC). |

| ` afterstorebackground1.jpeg` | fondo fotográfico de la portada y del catálogo. el nombre del archivo contiene un espacio inicial; las rutas css lo representan como `%20afterstorebackground1.jpeg`. |

## cómo utilizar las imágenes

desde `index.html`, utiliza rutas relativas a la raíz del repositorio. por ejemplo:

```html
<img src="assets/images/afterstorelogo1.png" alt="Logo de Afterstore">
<img src="assets/images/robloxlogo1.png" alt="Roblox">
<img src="assets/images/robuxlogo1.png" alt="">
```

añade texto alternativo descriptivo cuando la imagen aporte información. para imágenes decorativas, utiliza `alt=""`.

## recomendaciones

- conserva los nombres existentes para no romper las rutas utilizadas por el sitio.
- si renombras el archivo de fondo que comienza con un espacio, actualiza también todas sus referencias en `index.html`.
- optimiza el peso de las imágenes para favorecer la carga en móviles.
- utiliza png, webp o jpg según las necesidades de transparencia y calidad.
- actualiza este documento cuando agregues, elimines o reemplaces recursos.

los archivos de esta carpeta son recursos visuales. la estructura y el comportamiento de la página se mantienen principalmente en `index.html`.
