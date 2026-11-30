# AfterStore

sitio web responsive de afterstore, desarrollado con html, css y javascript. presenta la identidad visual del proyecto, un catálogo demostrativo, información de plataformas y herramientas de navegación.

## publicación actual

- **versión de publicación:** v8.9
- **despliegues registrados:** 80, según el contador de Cloudflare Pages.
- **sitio:** https://afterstore.pages.dev/
- **repositorio:** https://github.com/NotLuxiano0404/AfterStore

la numeración v8.9 refleja el total de despliegues indicado por el contador. no significa que existan 80 funcionalidades distintas. consulta [VERSIONS](./VERSIONS) para el historial y las notas sobre despliegues sin cambios de código identificables.

## funcionalidades

- portada con identidad visual y navegación adaptable.
- menú con inicio, detalles, novedades, preguntas frecuentes, información oficial, favoritos y catálogo.
- catálogo organizado en tres páginas deslizables, compatible con gestos táctiles, flechas, indicadores y teclado.
- búsqueda y filtros de categorías.
- categoría demostrativa de roblox con 22 cantidades de referencia de robux y buscador de paquetes.
- fichas informativas que indican que los paquetes son ficticios, no tienen precio y no se pueden comprar desde este sitio.
- favoritos y elementos vistos recientemente, guardados localmente en el navegador.
- panel de información oficial con enlaces a recursos autorizados.
- sección de novedades y preguntas frecuentes.
- formulario de sugerencias integrado con EmailJS.
- reportes de errores que se preparan y copian localmente.
- ajustes de accesibilidad: tamaño de texto, alto contraste y reducción de movimiento.
- diseño adaptable a móviles y escritorio, con fondo estático para evitar el coste de una animación ambiental continua.

## alcance y demostración

afterstore es un proyecto informativo y demostrativo. las cantidades de robux son referencias visuales, no ofertas ni productos disponibles para la compra. el sitio no procesa pagos ni ofrece un sistema de checkout.

cualquier producto de terceros debe consultarse o adquirirse exclusivamente mediante los canales oficiales y autorizados de la plataforma correspondiente. la presencia de una categoría o cantidad no implica disponibilidad, patrocinio ni afiliación.

el formulario de sugerencias utiliza un servicio externo de envío de correo (EmailJS). no incluyas contraseñas, datos financieros, información personal ni contenido sensible en las sugerencias.

## tecnologías

- html
- css
- javascript vanilla
- EmailJS Browser SDK, cargado desde CDN para el formulario de sugerencias

no se utiliza un framework de interfaz ni un proceso de compilación. el comportamiento principal está implementado en `index.html`.

## estructura principal

```text
.
├── index.html
├── VERSIONS
├── README.md
└── assets/
    └── images/
        ├── README.md
        ├── afterstorelogo1.png
        ├── robloxlogo1.png
        ├── robuxlogo1.png
        ├── robloxbackground1.jpeg
        └──  afterstorebackground1.jpeg
```

## desarrollo y publicación

el archivo principal es `index.html`. los cambios del proyecto se integran en la rama `main`. cloudflare pages está configurado para publicar el sitio desde el repositorio.

al no existir un proceso de compilación, no se requiere un comando de build y la raíz del repositorio es la carpeta de publicación.

## estado del proyecto

afterstore continúa en construcción. las categorías, cantidades y fichas del catálogo conservan su carácter demostrativo. el historial de versiones se mantiene en [VERSIONS](./VERSIONS).
