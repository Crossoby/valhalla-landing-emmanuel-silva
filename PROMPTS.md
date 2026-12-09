## Uso de IA

Usé ChatGPT para pasar la paleta del enunciado a variables de CSS, entender cómo conectar Tailwind 3 por CDN y revisar el HTML antes de subirlo. También me generó una maqueta de Valhalla de la que reutilicé partes del HTML y del CSS.

### Prompts que utilicé

**1. Configurar la paleta de colores**

> por ejemplo si quiero agregar la paleta de colores como lo podria hacer?

Quería definir los colores una sola vez. ChatGPT me mostró cómo guardarlos en `:root` y usar esas mismas variables en `tailwind.config`. Así puedo usar `var(--color-acento)` en mi CSS y `bg-acento` en la sección de precios.

**2. Aclarar qué archivos necesitaba para usar Tailwind**

> una pregunta, aunque ya agregue el tailwind con el cdn en el index igual en la carpeta de css debo agregar un tailwind.css?

Tenía esa duda porque en mis ejercicios anteriores usaba npm y enlazaba un `tailwind.css` generado. Entendí que con el CDN basta con cargar Tailwind desde el `<head>`. Por eso dejé `css/estilos.css` para los estilos propios de la página.

**3. Revisar el HTML antes de subir los recursos**

> okey, entonces puedo subir esto del html y copie la carpeta de recursos en la carpeta de prueba tecnica

Le pasé mi avance para revisar la estructura y las rutas de las imágenes. Me señaló que faltaba escribir `</head>` antes de `<body>` y me indicó cómo comprobar que Git incluyera la carpeta `recursos/` junto con el HTML.

### Qué cambié después de la revisión

En la primera maqueta, Tailwind se cargaba desde un archivo local y se usaba en toda la página. Detecté la diferencia al comparar la ruta del `<script>` y las clases del HTML con el enunciado. En la versión de la prueba dejé el CDN de Tailwind 3.4.17 para Precios y el CSS propio para las demás secciones.