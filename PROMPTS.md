# Uso de IA en Valhalla

Usé ChatGPT como apoyo durante el desarrollo de Valhalla. Le pedí una maqueta de referencia. También lo consulté para organizar los colores, entender cómo cargar Tailwind por CDN y revisar mi avance.

## 1. Definir la paleta de colores

> por ejemplo si quiero agregar la paleta de colores como lo podria hacer?

**Objetivo y técnica:** Hice una pregunta directa sobre cómo reutilizar la paleta del enunciado en el proyecto.

**Respuesta y decisión:** ChatGPT me explicó cómo guardar los colores en variables dentro de `:root`. Usé esa idea en mi CSS y conecté las variables con la configuración de Tailwind. Así, si cambio el verde en `--color-acento`, se actualiza tanto en los botones de la página como en los precios.

## 2. Entender cómo conectar Tailwind por CDN

> una pregunta, aunque ya agregue el tailwind con el cdn en el index igual en la carpeta de css debo agregar un tailwind.css?

**Objetivo y técnica:** Di el contexto de mi proyecto para resolver una duda concreta. En mis ejercicios anteriores usaba npm y estaba acostumbrado a enlazar un archivo `tailwind.css`.

**Respuesta y decisión:** ChatGPT me explicó que el CDN carga Tailwind desde el HTML. Dejé el CDN con la versión `3.4.17` en el `<head>` y conservé una hoja CSS para mis estilos propios. No necesité generar otro archivo con npm.

## 3. Simplificar la maqueta

> okey, ahora a la pagina que ya hiciste, es decir la de vallhala la de la prueba tecnica podrias hacerle una version mucho mas sencilla, es decir simplemente quitarle clases que la hagan muy complicada, por ejemplo la del degradado que le pusiste y eso, se que son cosas que pedian el enunciado pero hazlo para dejar como una maqueta mas trabajable, con clases mas basicas quita las animaciones, simplemente deja visible de manera ordenada las tarjetas, que sea lo mas basico posible sin perder colores y organizacion en el espacio

**Objetivo y técnica:** Pedí una segunda versión y puse restricciones concretas. Quería conservar los colores y la distribución de las tarjetas, pero trabajar con estilos que pudiera entender y explicar.

**Respuesta y decisión:** ChatGPT me dio una maqueta más sencilla. Reutilicé parte de su estructura y sus estilos. Para la entrega dejé las secciones principales con CSS propio y usé las clases de Tailwind en los tres planes de precios.

## 4. Revisar el HTML antes del commit

> okey, entonces puedo subir esto del html y copie la carpeta de recursos en la carpeta de prueba tecnica

**Objetivo y técnica:** Compartí el estado de mi avance para revisar el HTML y la carpeta de recursos antes de hacer el commit.

**Respuesta y decisión:** En la revisión salió que faltaba cerrar el `<head>` antes de abrir el `<body>`. Corregí ese detalle y revisé que las rutas de las imágenes coincidieran con los archivos que iba a subir.

## Reflexión

La primera maqueta cargaba Tailwind desde un archivo local y lo usaba en varias secciones. Me di cuenta de la diferencia al comparar la ruta del `<script>` y las clases del HTML con lo que pedía el Plus A. La página podía verse bien y aun así incumplir ese requisito. Por eso dejé la versión 3.4.17 desde el CDN y limité Tailwind a Precios.
