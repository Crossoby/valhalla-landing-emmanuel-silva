# Valhalla | Prueba técnica de frontend

Autor: Emmanuel Silva
Clan: Turing
Cohorte: Cohorte 8 Plus

Valhalla es una landing page para una empresa de Medellín que audita la calidad y la seguridad del software. En una sola página se pueden consultar sus servicios, abrir preguntas frecuentes, leer testimonios y comparar tres planes de auditoría.

## Enlaces

[Repositorio en GitHub](https://github.com/Crossoby/valhalla-landing-emmanuel-silva)

[Sitio publicado en GitHub Pages](https://crossoby.github.io/valhalla-landing-emmanuel-silva/)

## Decisiones técnicas

1. Menú y preguntas frecuentes. Usé `<details>` y `<summary>` porque el navegador ya permite abrir y cerrar el contenido con el ratón o el teclado. Así pude reutilizar la misma idea en el menú móvil y en las tres preguntas.

2. Testimonios. Cada indicador es un enlace al ID de una tarjeta. Por ejemplo, el tercer enlace apunta a `#testimonial-3`, que corresponde al testimonio de Mariana. El navegador puede ir directamente a esa tarjeta sin un evento de JavaScript.

3. Distribución de los precios. Puse Grid en el contenedor de los tres planes. Con grid-cols-1 se apilan en móvil, con md:grid-cols-2 pasan a dos columnas y con lg:grid-cols-3 quedan en una fila. Así se mantiene el orden Básico, Pro y Empresa en cualquier pantalla.

## Plus A · Precios con Tailwind CSS

Elegí Tailwind CSS 3.4.17 porque ya había practicado sus clases de espaciado y sus breakpoints. Lo cargué desde el CDN para la sección de precios. El resto de la página usa CSS propio en `css/styles.css`.

## Reto y solución

Quería que el verde de los precios coincidiera con el de los botones del resto de la página. Definí --color-acento en :root y lo vinculé con el nombre `accent` en la configuración de Tailwind. Así, `text-accent` y mi CSS propio toman el color del mismo lugar. También desactivé Preflight para conservar los estilos base al cargar el framework.

## Uso de IA

Usé ChatGPT para generar una maqueta de referencia y reutilicé partes de su HTML y CSS. También lo consulté para pasar la paleta a variables, configurar el CDN y revisar la estructura del HTML y las rutas de las imágenes. El detalle de las consultas y las decisiones corresponde al apartado de uso de IA en [PROMPTS.md](PROMPTS.md).

## Capturas y validación

Móvil (375 px): ![Imagen de vista en movil](image-1.png)

Escritorio (1440 px): ![imagen de vista en escritorio](image.png)

[Validación del HTML con W3C](https://validator.w3.org/nu/?doc=https%3A%2F%2Fcrossoby.github.io%2Fvalhalla-landing-emmanuel-silva%2F)
![imagen del check](validacion-w3c.png)

## Recursos visuales

La imagen de la persona programando y los tres retratos son recortes del anexo A del documento de la prueba, páginas 9 y 10. Los iconos SVG de los servicios se generaron con ayuda de IA.