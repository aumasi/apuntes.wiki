# HTML Basico

##  Conceptos Básicos de HTML

**Rol de HTML:** HTML representa el contenido y la estructura de la página web.

**Elementos HTML:** Los elementos son los bloques de construcción de un documento HTML. Representan títulos, párrafos, enlaces, imágenes y más. La mayoría de los elementos HTML consisten en una etiqueta de apertura (`<elementName>`) y una etiqueta de cierre (`</elementName>`).

Esta es la sintáxis básica:

`<elementName>Content goes here</elementName>`

**Elementos Vacíos:** Los elementos vacíos no pueden tener contenido y solo tienen una etiqueta de inicio. Los ejemplos incluyen elementos img y meta.

`<img>`
`<meta>`

Es común ver bases de código que incluyen una barra inclinada / dentro del elemento vacío. Ambos son aceptables:

`<img>`
`<img/>`

**Atributos:** Un atributo es un valor ubicado dentro de la etiqueta de apertura de un elemento HTML. Los atributos proporcionan información adicional sobre el elemento o especifican cómo debe comportarse el elemento. Aquí está la sintaxis básica de un atributo:

`<element attribute="value"></element>`

Un atributo booleano es un atributo que puede estar presente o ausente en una etiqueta HTML. Si está presente, el valor es true, de lo contrario es false. Ejemplos de atributos booleanos incluyen disabled, readonly y required.

**Comentarios:** Los comentarios se utilizan en la programación para dejar notas para sí mismos y otros desarrolladores en su código. Aquí está la sintaxis para un comentario en HTML:

`<!--This is an HTML comment.-->`

## Elementos comunes de HTML

**Elementos de Encabezado:** Hay seis elementos de encabezado en HTML. Los elementos de encabezado h1 a h6 se utilizan para indicar la importancia del contenido por debajo de ellos. Entre menor sea el número, el contenido será más importante, por lo tanto, el elemento h2 es menos importante que el elemento h1.

`<h1>most important heading element</h1>`
`<h2>second most important heading element</h2>`
`<h3>third most important heading element</h3>`
`<h4>fourth most important heading element</h4>`
`<h5>fifth most important heading element</h5>`
`<h6>least important heading element</h6>`

**Elementos de Párrafo:** Se utiliza para párrafos en una página web.

`<p>This is a paragraph element.</p>`

`Elementos img:` El elemento img se utiliza para agregar imágenes a la página web. El atributo src se utiliza para especificar la ubicación de esa imagen. Para los elementos de imagen, es una buena práctica incluir otro atributo llamado el atributo alt. Aquí hay un ejemplo de un elemento img con los atributos src y alt:

`<img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/lasagna.jpg" alt="A slice of lasagna on a plate.">`

**Elemento body:** Este elemento se utiliza para representar el contenido del documento HTML.

`<body>`
  `<h1>CatPhotoApp</h1>`
  `<p>This is a paragraph element.</p>`
`</body>`

**Elementos section:** Este elemento se utiliza para dividir el contenido en secciones más pequeñas.

`<section>`
  `<h2>About Me</h2>`
  `<p>Hi, I am Jane Doe and I am a web developer.</p>`
`</section>`

**Elementos div:** Este elemento es un elemento HTML genérico que no tiene significado semántico. Se utiliza como un contenedor genérico para contener otros elementos HTML.

`<div>`
  `<h1>I am a heading</h1>`
  `<p>I am a paragraph</p>`
`</div>`

**Elementos de Anclaje (a):** Estos elementos se utilizan para aplicar enlaces a una página web. El atributo href se utiliza para especificar a dónde debe ir el enlace cuando el usuario hace clic en él.

`<a href="https://cdn.freecodecamp.org/curriculum/cat-photo-app/running-cats.jpg">cute cats</a>`

Elementos de Lista Desordenada (ul) y Ordenada (ol): Para crear una lista con viñetas de elementos, debe usar el elemento ul con uno o más elementos li anidados en su interior como este:

`<ul>`
  `<li>catnip</li>`
  `<li>laser pointers</li>`
  `<li>lasagna</li>`
`</ul>`

Para crear una lista ordenada de elementos, debe usar el elemento ol:

`<ol>`
  `<li>flea treatment</li>`
  `<li>thunder</li>`
  `<li>other cats</li>`
`</ol>`

**Elemento de Énfasis (em):** Se utiliza para poner énfasis en un pedazo de texto.

`<p>Cats <em>love</em> lasagna.</p>`

**Elemento de Fuerte Importancia (strong):** Este elemento se utiliza para poner énfasis fuerte en el texto para indicar un sentido de urgencia y seriedad.

`<p>`
  `<strong>Important:</strong> Before proceeding, make sure to wear your safety goggles.`
`</p>`

**Elementos figure y figcaption:** El elemento figure se utiliza para agrupar contenido como imágenes y diagramas. El elemento figcaption se utiliza para representar una leyenda para ese contenido dentro del elemento figure.

`<figure>`
  `<img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg" alt="Two tabby kittens sleeping together on a couch.">`
  `<figcaption>Cats <strong>hate</strong> other cats.</figcaption>`
`</figure>`

**Elemento main:** Este elemento se utiliza para representar el contenido principal de una página web.

**Elemento footer:** Este elemento se coloca en la parte inferior del documento HTML y generalmente contiene información de derechos de autor y otros enlaces importantes de la página.

`<footer>`
  `<p>`
    `No Copyright - <a href="https://www.freecodecamp.org">freeCodeCamp.org</a>`
  `</p>`
`</footer>`

**Elemento button:** Este elemento se usa para crear un botón clicable.

`<button>Click me</button>`

## Identificadores y Agrupación

**IDs:** Identificadores únicos de elementos para elementos HTML. Los nombres de id deben usarse solo una vez por documento HTML.

`<h1 id="title">Movie Review Page</h1>`

Los nombres de id no pueden tener espacios. Si tu nombre de id contiene varias palabras, puedes usar guiones o guiones bajos entre las palabras así:

`<div id="red-box"></div>`

**Clases:** Las clases se utilizan para agrupar elementos para estilo y comportamiento.`

`<div class="box"></div>`

A diferencia de los IDs, puede reutilizar el mismo nombre de clase a lo largo del documento HTML. El valor para class también puede tener espacios como este:

`<div class="box red-box"></div>`
`<div class="box blue-box"></div>`

## Caracteres Especiales y Enlaces

**Entidades HTML:** Una entidad HTML, o referencia de carácter, es un conjunto de caracteres usados para representar un carácter reservado en HTML. Los ejemplos incluyen el símbolo ampersand (&amp;) y el símbolo menor que (&lt;).

`<p>This is an &lt;img /&gt; element</p>`

**Elemento link:** Este elemento se utiliza para enlazar a recursos externos como hojas de estilo e iconos del sitio. Aquí está la sintaxis básica para usar el elemento link para un archivo CSS externo:

`<link rel="stylesheet" href="./styles.css" />`

El atributo rel se usa para especificar la relación entre el recurso enlazado y el documento HTML. El atributo href se usa para especificar la ubicación del URL para el recurso externo.

**Elemento script:** Este elemento se utiliza para incrustar código ejecutable.

`<body>`
  `<script>`
    `alert("Welcome to freeCodeCamp");`
  `</script>`
`</body>`

Aunque técnicamente puedes escribir todo tu código JavaScript dentro de las etiquetas script, se considera una mejor práctica enlazar a un archivo JavaScript externo. Aquí hay un ejemplo de cómo usar el elemento script para enlazar a un archivo JavaScript externo:

`<script src="path-to-javascript-file.js"></script>`

El atributo src se usa aquí para especificar la ubicación de ese archivo JavaScript externo.

## Plantilla y Codificación

**Plantilla de HTML:** Esta es una plantilla que incluye la estructura básica y los elementos esenciales que todo documento HTML necesita.

`<!DOCTYPE html>`
`<html lang="en">`
  `<head>`
    `<meta charset="utf-8" />`
    `<title>freeCodeCamp</title>`
    `<link rel="stylesheet" href="./styles.css" />`
  `</head>`
  `<body>`
    `<!--Headings, paragraphs, images, etc. go inside here-->`
  `</body>`
`</html>`

**DOCTYPE:** Esto se usa para indicar a los navegadores qué versión de HTML estás usando.

**Elemento html:** Representa el elemento de nivel superior o la raíz de un documento HTML. Para especificar el idioma del documento, debes usar el atributo lang.

**Elemento head:** La sección head contiene metadatos importantes que son información detrás de escena necesaria para navegadores y motores de búsqueda.

**Elementos meta:** Estos elementos representan los metadatos de tu sitio. Contienen detalles sobre cosas como la codificación de caracteres y cómo sitios como Twitter deben previsualizar el enlace de tu página, entre otros.

**Elemento title:** Este elemento se usa para establecer el texto que aparece en la pestaña o ventana del navegador.

**Codificación de caracteres UTF-8:** UTF-8, o UCS Transformation Format 8, es una codificación de caracteres estandarizada y ampliamente usada en la web. La codificación de caracteres es el método que usan las computadoras para almacenar caracteres como datos. El atributo charset se usa dentro de un elemento meta para establecer la codificación de caracteres a UTF-8.

## SEO y Compartición Social

**SEO:** La optimización para motores de búsqueda es una práctica que optimiza las páginas web para que sean más visibles y tengan mejor posicionamiento en los motores de búsqueda.

**Elemento Meta (description):** Se usa para proporcionar una descripción corta de la página web y mejorar el SEO.

`<meta`
  `name="description"`
  `content="Discover expert tips and techniques for gardening in small spaces, choosing the right plants, and maintaining a thriving garden."`
`/>`

**Etiquetas Open Graph:** El protocolo open graph te permite controlar cómo aparece el contenido de tu sitio web en varias plataformas de redes sociales, como Facebook, LinkedIn y muchas más. Al establecer estas propiedades open graph, puedes atraer a los usuarios para que quieran hacer clic e interactuar con tu contenido. Puedes establecer estas propiedades mediante una colección de elementos meta dentro de la sección head de tu HTML.

**Propiedad og:title:** Se usa para establecer el título que se muestra en las publicaciones de redes sociales.

`<meta content="freeCodeCamp.org" property="og:title" />`

**Propiedad og:type:** La propiedad type se utiliza para representar el tipo de contenido que se comparte en redes sociales. Ejemplos de este contenido incluyen artículos, sitios web, videos o música.

`<meta property="og:type" content="website" />`

**Propiedad og:image:** Se utiliza para establecer la imagen que se muestra para las publicaciones en redes sociales.

`<meta`
  `content="https://cdn.freecodecamp.org/platform/universal/fcc_meta_1920X1080-indigo.png"`
  `property="og:image"`
`/>`

**Propiedad og:url:** Se utiliza para establecer la URL a la que los usuarios harán clic para las publicaciones en redes sociales.

`<meta property="og:url" content="https://www.freecodecamp.org" />`

## Elementos Multimedios y Optimización

**Elementos reemplazados:** Un elemento reemplazado es un elemento cuyo contenido está determinado por un recurso externo en lugar de por el propio CSS. Un ejemplo sería un elemento iframe. iframe significa marco en línea. Es un elemento en línea usado para incrustar otro contenido HTML directamente dentro de la página HTML.

`<iframe src="https://www.example.com" title="Example Site"></iframe>`

Puede incluir el atributo allowfullscreen que permite al usuario mostrar el iframe en modo de pantalla completa.

`<iframe`
  `src="video-url"`
  `width="width-value"`
  `height="height-value"`
  `allowfullscreen`
`></iframe>`

Para incrustar un video dentro de un iframe puede copiarlo directamente desde servicios de video populares como YouTube y Vimeo, o definirlo usted mismo con el atributo src apuntando a la URL de ese video. Aquí hay un ejemplo de incrustado de un curso popular de freeCodeCamp desde YouTube:

`<h1>A freeCodeCamp YouTube Video Embedded with the iframe Element</h1>`

`<iframe`
  `width="560"`
  `height="315"`
  `src="https://www.youtube.com/embed/PkZNo7MFNFg?si=-UBVIUNM3csdeiWF"`
  `title="YouTube video player"`
  `allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"`
  `referrerpolicy="strict-origin-when-cross-origin"`
  `allowfullscreen`
`></iframe>`

Hay otros elementos reemplazados, como video y embed. Y algunos elementos se comportan como elementos reemplazados bajo circunstancias específicas. Aquí tienes un ejemplo de un elemento input con el atributo type establecido en image:

`<input type="image" alt="Descriptive text goes here" src="example-img-url">`

**Optimización de medios:** Hay tres herramientas a considerar al usar medios, como imágenes, en tus páginas web: el tamaño, el formato y la compresión. Un algoritmo de compresión se usa para reducir el tamaño de archivos o datos.

**Formatos de imagen:** Dos de los formatos de archivo más comunes son PNG y JPG, pero ya no son los formatos más ideales para servir imágenes. A menos que necesites soporte para navegadores antiguos, deberías considerar usar un formato más optimizado, como WEBP o AVIF.

**Licencias de imágenes:** Una imagen en dominio público no tiene derechos de autor y es libre para usarse sin restricciones. Las imágenes licenciadas específicamente bajo la licencia Creative Commons 0 se consideran dominio público. Algunas imágenes pueden estar bajo una licencia permisiva, como una licencia Creative Commons o la licencia BSD que usa freeCodeCamp.

**SVGs:** Los gráficos vectoriales escalables (SVG) rastrean datos basados en rutas y ecuaciones para trazar puntos, líneas y curvas. Esto significa que un gráfico vectorial, como un SVG, puede escalarse a cualquier tamaño sin afectar la calidad.

## Integración Multimedia

**Elementos audio y video:** Los elementos audio y video permiten añadir contenido de sonido y video a sus documentos HTML. El elemento audio soporta formatos de audio populares como mp3, wav y ogg. El elemento video soporta formatos mp4, ogg y webm.

`<audio src="CrystalizeThatInnerChild.mp3"></audio>`

Si deseas ver el reproductor de audio en la página, puedes agregar el elemento audio con el atributo controls:

`<audio src="CrystalizeThatInnerChild.mp3" controls></audio>`

El atributo controls permite a los usuarios gestionar la reproducción de audio, incluyendo ajustar el volumen, pausar, o reanudar la reproducción. El atributo controls es un atributo booleano que puede añadirse a un elemento para habilitar controles de reproducción integrados. Si se omite, no se mostrarán controles.

**Atributo autoplay:** El atributo autoplay es un atributo booleano que hace que el audio o video empiece a reproducirse automáticamente tan pronto como pueda hacerlo sin detenerse.

**Atributo loop:** El atributo loop es un atributo booleano que hace que el audio se reproduzca continuamente.

`<audio`
  `src="https://cdn.freecodecamp.org/curriculum/js-music-player/can't-stay-down.mp3"`
  `loop`
  `controls`
`></audio>`

**Atributo muted:** Cuando está presente en el elemento audio, el atributo booleano muted iniciará el audio en estado silenciado.

`<audio`
  `src="https://cdn.freecodecamp.org/curriculum/js-music-player/can't-stay-down.mp3"`
  `loop`
  `controls`
  `muted`
`></audio>`

**Elemento source:** Cuando se trata de tipos de archivos de audio, existen diferencias en qué navegadores soportan qué tipo. Para acomodar esto, puedes usar elementos source dentro del elemento audio, y el navegador seleccionará la primera fuente que comprenda. Aquí tienes un ejemplo de uso de múltiples elementos source para un elemento audio:

`<audio controls>`
  `<source src="audio.ogg" type="audio/ogg" />`
  `<source src="audio.wav" type="audio/wav" />`
  `<source src="audio.mp3" type="audio/mpeg" />`
`</audio>`

Todos los atributos que hemos aprendido hasta ahora también son compatibles en el elemento video. Aquí tienes un ejemplo de uso de un elemento video con los atributos loop, controls y muted:

`<video`
  `src="https://archive.org/download/BigBuckBunny_124/Content/big_buck_bunny_720p_surround.mp4"`
  `loop`
  `controls`
  `muted`
`></video>`

**Atributo poster:** Si desea mostrar una imagen mientras el video se está descargando, puede usar el atributo poster. Este atributo no está disponible para elementos audio y es único para el elemento video.

`<video`
  `src="https://archive.org/download/BigBuckBunny_124/Content/big_buck_bunny_720p_surround.mp4"`
  `loop`
  `controls`
  `muted`
  `poster="https://peach.blender.org/wp-content/uploads/title_anouncement.jpg?x11217"`
  `width="620"`
`></video>`

## Tipos de atributo target

**Atributo target:** Este atributo indica al navegador dónde abrir la URL para el elemento ancla. Hay cuatro valores importantes posibles para este atributo: _self, _blank, _parent y _top. Hay un quinto valor, llamado _unfencedTop, que actualmente se usa para la API experimental FencedFrame. Probablemente aún no tengas razón para usar este.

**Valor _self:** Este es el valor predeterminado para el atributo target. Abre el enlace en el contexto de navegación actual. En la mayoría de los casos, será la pestaña o ventana actual.

`<a href="https://freecodecamp.org" target="_self">Visit freeCodeCamp</a>`

**Valor _blank:** Este abre el enlace en un nuevo contexto de navegación. Normalmente, esto se abre en una nueva pestaña. Pero algunos usuarios pueden configurar sus navegadores para abrir en una nueva ventana en su lugar.

`<a href="https://freecodecamp.org" target="_blank">Visit freeCodeCamp</a>`

**Valor _parent:** Este abre el enlace en el padre del contexto actual. Por ejemplo, si su sitio web tiene un iframe, un valor _parent en ese iframe se abriría en la pestaña/ventana de su sitio web, no en el marco incrustado.

`<a href="https://freecodecamp.org" target="_parent">Visit freeCodeCamp</a>`

**Valor _top:** Abre el enlace en el contexto de navegación más alto, piensa en "el padre del padre". Es similar a _parent, pero el enlace siempre se abrirá en la pestaña o ventana completa del navegador, incluso para marcos anidados incrustados.

`<a href="https://freecodecamp.org" target="_top">Visit freeCodeCamp</a>`

## Rutas Absolutas vs. Relativas

**Definición de ruta:** Una ruta es una cadena que especifica la ubicación de un archivo o directorio en un sistema de archivos. En el desarrollo web, los caminos permiten a los desarrolladores enlazar a recursos como imágenes, hojas de estilo, scripts y otras páginas web.

**Sintaxis de Ruta:** Hay tres sintaxis clave que conocer. Primero es la barra, que puede ser una barra invertida (\) o una barra diagonal (/) dependiendo de tu sistema operativo. La segunda es el punto único (.). Y finalmente, tenemos el doble punto (..). La barra es conocida como el "separador de rutas". Se utiliza para indicar una separación en el texto entre nombres de carpetas o archivos. Un solo punto señala el directorio actual, y dos puntos señalan el directorio padre.

> public/index.html

> ./favicon.ico

> ../src/index.css

**Ruta absoluta:** Una ruta absoluta es una ruta completa a un recurso dentro de un sistema de archivos. Comienza desde el directorio raíz, incluye todos los demás directorios y finalmente el nombre y la extensión del archivo. El "directorio raíz" se refiere al directorio o carpeta de nivel superior en una jerarquía.

**URL absoluta:** Una URL absoluta se basa en la ruta absoluta para recursos en la web. Además de la ruta, incluye el protocolo, que puede ser http, https o file, y el nombre de dominio. Aquí tienes un ejemplo de una URL absoluta que enlaza al logo de freeCodeCamp:

`<a href="https://design-style-guide.freecodecamp.org/img/fcc_secondary_small.svg">`
  `View fCC Logo`
`</a>`

**Ruta Relativa:** Una ruta relativa especifica la ubicación de un archivo en relación con el directorio del archivo actual. No incluye el protocolo ni el nombre de dominio, haciéndolo más corto y más flexible para enlaces internos dentro del mismo sitio web. Aquí tienes un ejemplo de cómo enlazar a la página about.html desde la página contact.html, ambas en la misma carpeta:

`<p>`
  `Read more on the`
  `<a href="about.html">About Page</a>`
`</p>`

## Estados de enlace

**:link:** Este es el estado predeterminado. Representa un enlace que el usuario no ha visitado, clicado o con el que no ha interactuado aún. Puedes pensar en este estado como el que proporciona los estilos base para todos los enlaces en tu página. Los otros estados se construyen sobre este.

**:visited:** Se aplica cuando un usuario ya ha visitado la página enlazada. Por defecto, esto cambia el enlace a color púrpura, pero puedes aprovechar CSS para dar una indicación visual diferente al usuario.

**:hover:** Este estado se aplica cuando un usuario pasa el cursor sobre un enlace. Es útil para llamar la atención extra sobre un enlace, para asegurar que el usuario realmente quiere hacer clic.

**:focus:** Este estado se aplica cuando enfocamos un enlace.

**:active:** Este estado se aplica a enlaces que están siendo activados por el usuario. Esto normalmente significa hacer clic en el enlace con el botón principal del ratón, generalmente el clic izquierdo.



# Revisión de HTML semántico

## Importancia del HTML semántico

**Jerarquía estructural para elementos de título:** Es importante usar el elemento de título correcto para mantener la jerarquía estructural del contenido. El elemento h1 es el nivel más alto de título y el elemento h6 es el nivel más bajo. Saltarse niveles de título interrumpe la jerarquía lógica para los lectores de pantalla y dificulta la accesibilidad.

**Elementos HTML presentacionales:** Elementos que definen la apariencia del contenido. Ej. los elementos obsoletos center, big y font.

**Elementos HTML semánticos:** Elementos que contienen significado y estructura. Ej. header, nav, figure.

## Elementos HTML semánticos

**Elemento de encabezado:** se utiliza para definir el encabezado de un documento o sección.

`<header>`
  `<h1>CatPhotoApp</h1>`
  `<p>Welcome to our cat gallery.</p>`
`</header>`

**Elemento principal:** se usa para contener el contenido principal de la página web.

`<main>`
  `<section>`
    `<h2>Cat Photos</h2>`
    `<p>Browse adorable cat pictures.</p>`
  `</section>`
`</main>`

**Elemento de sección:** se utiliza para dividir el contenido en secciones más pequeñas.

`<section>`
  `<h2>About Me</h2>`
  `<p>Hi, I am Jane Doe and I am a web developer.</p>`
`</section>`

**Elemento de sección de navegación (nav):** representa una sección con enlaces de navegación.

`<nav>`
  `<ul>`
    `<li><a href="#photos">Photos</a></li>`
    `<li><a href="#videos">Videos</a></li>`
  `</ul>`
`</nav>`

**Elemento artículo (article):** se usa para representar contenido independiente y autónomo que puede existir por sí solo, como una entrada de blog o un artículo de noticias.

`<article>`
  `<h2>My First Blog Post</h2>`
  `<p>This is the content of my first blog post.</p>`
`</article>`

**Elemento figura:** se utiliza para contener ilustraciones y diagramas.

`<figure>`
  `<img`
    `src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg"`
    `alt="Two tabby kittens sleeping together on a couch."`
  `/>`
  `<figcaption>Cats <strong>hate</strong> other cats.</figcaption>`
`</figure>`

**Elemento de énfasis (em):** marca texto que tiene énfasis de estrés.

`<p>`
  `Never give up on <em>your</em> dreams.`
`</p>`

**Elemento de texto idiomático (i):** se usa para resaltar voces o estados de ánimo alternativos, términos idiomáticos de otro idioma, términos técnicos y pensamientos.

`<p>`
  `There is a certain <i lang="fr">je ne sais quoi</i> in the air.`
`</p>`

El atributo lang dentro de la etiqueta de apertura i se utiliza para especificar el idioma del contenido. En este caso, el idioma sería francés. El elemento i no indica si el texto es importante o no, solo muestra que de alguna manera es diferente del texto circundante.

**Elegir CSS en lugar de i/em:** dado que i y em tienen significado, el texto que solo necesita verse en cursiva por razones de presentación debe ser estilizado con CSS en lugar de usarlos.

**Elemento de importancia fuerte (strong):** marca texto que tiene gran importancia.

`<p>`
  `<strong>Warning:</strong> This product may cause allergic reactions.`
`</p>`

**Elemento de atraer atención (b):** se usa para llamar la atención sobre texto que no es importante para el significado del contenido. Se utiliza comúnmente para resaltar palabras clave en resúmenes o nombres de productos en reseñas.

`<p>`
  `We tested several products, including the <b>SuperSound 3000</b> for audio quality, the <b>QuickCharge Pro</b> for fast charging, and the <b>Ecoclean Vacuum</b> for cleaning. The first two performed well, but the <b>Ecoclean Vacuum</b> did not meet expectations.`
`</p>`

**Elemento de lista de descripciones (dl):** se usa para representar una lista de agrupaciones término-descripción.

**Elemento de término de descripción (dt):** se usa para representar el término que se está definiendo.

**Elemento de detalles de descripción (dd):** se usa para representar la descripción del término.

`<dl>`
  `<dt>HTML</dt>`
  `<dd>HyperText Markup Language</dd>`
  `<dt>CSS</dt>`
  `<dd>Cascading Style Sheets</dd>`
`</dl>`

**Elemento de cita en bloque (blockquote):** se usa para representar una sección que se cita de otra fuente. Este elemento tiene un atributo cite. El valor del atributo cite es la URL de la fuente.

`<blockquote cite="https://www.freecodecamp.org/news/learn-to-code-book/">`
  `"Can you imagine what it would be like to be a successful developer? To have built software systems that people rely upon?"`
`</blockquote>`

**Elemento de citación (cite):** se usa para atribuir la fuente del trabajo referenciado visualmente. Marca el título de la referencia.

`<div>`
  `<blockquote cite="https://www.freecodecamp.org/news/learn-to-code-book/">`
    `"Can you imagine what it would be like to be a successful developer? To have built software systems that people rely upon?"`
  `</blockquote>`
  `<p>`
    `-Quincy Larson, <cite>How to learn to Code and Get a Developer Job [Full Book].</cite>`
  `</p>`
`</div>`

**Elemento de cita en línea (q):** se usa para representar una cita en línea breve.

`<p>`
  `As Quincy Larson said,`
  `<q cite="https://www.freecodecamp.org/news/learn-to-code-book/">`
    `Momentum is everything.`
  `</q>`
`</p>`

**Elemento abreviatura (abbr):** se usa para representar una abreviatura. Para ayudar a los usuarios a entender qué significa la abreviatura, puedes mostrar su forma completa, una descripción legible, con el atributo title.

`<p>`
  `<abbr title="HyperText Markup Language">HTML</abbr> is the foundation of the web.`
`</p>`

**Elemento dirección de contacto (address):** se usa para representar la información de contacto.

**Elemento salto de línea (br):** se usa para crear un salto de línea dentro del texto, como dividir las líneas de una dirección física.

`<address>`
  `123 Main Street<br>`
  `Springfield, IL 62701`
`</address>`

**Elemento (fecha) hora (time):** se usa para representar una fecha y/o hora. El atributo datetime se usa para traducir fechas y horas a un formato legible por máquina.

`<p>`
  `The reservations are for the <time datetime="20:00">20:00 </time>`
`</p>`

**Atributo de fecha ISO 8601 (datetime):** se usa para representar fechas y horas en un formato legible por máquina. El formato estándar es YYYY-MM-DDThh:mm:ss, con la T mayúscula como separador entre la fecha y la hora.

**Elemento de superíndice (sup):** se usa para representar texto en superíndice. Los casos de uso comunes para el elemento sup incluirían exponentes, letras superiores y números ordinales.

`<p>`
  `2<sup>2</sup> (2 squared) is 4.`
`</p>`

**Elemento de subíndice (sub):** se usa para representar texto en subíndice. Los casos de uso comunes para el elemento subíndice incluyen fórmulas químicas, notas al pie y subíndices de variables.

`<p>`
  `CO<sub>2</sub>`
`</p>`

**Elemento de código en línea (code):** se usa para representar un fragmento de código de computadora.

**Elemento de texto preformateado (pre):** representa texto preformateado.

`<pre>`
  `<code>`
    `body {`
      `color: red;`
    `}`
  `</code>`
`</pre>`

**Elemento de anotación no articulada (u):** se usa para representar un fragmento de texto en línea que debe renderizarse de manera que indique que tiene una anotación no textual.

`<p>`
  `You can use the unarticulated annotation element to highlight`
  `<u>inccccort</u> <u>spling</u> <u>issses</u>.`
`</p>`

**Elemento de anotación en ruby (ruby):** se usa para anotar texto con pronunciaciones o explicaciones de significado. Un uso de ejemplo es para tipografía de Asia oriental.

**Elemento de paréntesis de caída de ruby (rp):** se usa como sustituto para navegadores que no tienen soporte para mostrar anotaciones de ruby.

**Elemento de texto ruby (rt):** se usa para indicar texto para la anotación ruby. Normalmente se utiliza para pronunciación, o detalles de traducción en la tipografía de Asia oriental.

`<ruby>`
  `明日 <rp>(</rp><rt>Ashita</rt><rp>)</rp>`
`</ruby>`

**Elemento de tachado (s):** se usa para representar contenido que ya no es preciso o relevante.

`<p>`
  `<s>Tomorrow's hike will be meeting at noon.</s>`
`</p>`
`<p>`
  `Due to unforeseen weather conditions, the hike has been canceled.`
`</p>`

**Esquemas href tel: y mailto::** se usan para crear enlaces clicables que abren una llamada telefónica o componen un correo electrónico al hacer clic.

`<a href="tel:+11234567890">Call us</a>`
`<a href="mailto:example@email.com">Email us</a>`

**Enlaces internos:** se usan para enlazar a otra sección de la página usando href="#id" en un elemento a y asignando al elemento de destino el mismo id. Esto se usa comúnmente para enlaces de salto, tablas de contenido o páginas largas con múltiples secciones.

`<a href="#about-section">Go to About Section</a>`

`<section id="about-section">`
  `<h2>About</h2>`
  `<p>This is the about section of the page.</p>`
`</section>`



# Revisión de Tablas y Formularios HTML

## Elementos y Atributos de Formularios HTML

**form elemento:** se utiliza para crear un formulario HTML para entrada del usuario.

**action atributo:** se utiliza para especificar la URL a donde se deben enviar los datos del formulario.

**method atributo:** se utiliza para especificar el método HTTP a utilizar al enviar los datos del formulario. Los métodos más comunes son GET y POST.

`<form method="value-goes-here" action="url-goes-here">`
  `<!-- inputs go inside here -->`
`</form>`

**input elemento:** se utiliza para crear un campo de entrada para la entrada del usuario.

**Atributo type:** se usa para especificar el tipo de campo de entrada. Ej. text, email, number, radio, checkbox, etc.

**placeholder atributo:** se utiliza para mostrar una pista al usuario de qué ingresar en el campo de entrada.

**value atributo:** se utiliza para especificar el valor de la entrada. Si la entrada tiene un tipo button, el atributo value se puede utilizar para establecer el texto del botón.

**name attribute:** usado para asignar un nombre a un campo de entrada, que sirve como clave cuando los datos del formulario se envían. Para los botones de opción, asignarles el mismo name los agrupa, de modo que solo una opción en el grupo puede ser seleccionada a la vez.

**Atributo size:** usado para definir el número de caracteres que deben ser visibles mientras el usuario escribe en el input.

**min attribute:** se puede usar con tipos de entrada como number para especificar el valor mínimo permitido en el campo de entrada.

**max attribute:** se puede usar con tipos de entrada como number para especificar el valor máximo permitido en el campo de entrada.

**Atributo minlength:** usado para especificar el número mínimo de caracteres requeridos en un campo de input.

**Atributo maxlength:** usado para especificar el número máximo de caracteres permitidos en un campo de input.

**required atributo:** se utiliza para especificar que un campo de entrada debe completarse antes de enviar el formulario.

**disabled atributo:** se utiliza para especificar que un campo de entrada debe estar desactivado.

**readonly atributo:** se utiliza para especificar que un campo de entrada es de sólo lectura.

`<!-- Text input -->`
`<input `
  `type="text"`
  `id="name"`
  `name="name"`
  `placeholder="e.g. Quincy Larson" `
  `size="20"`
  `minlength="5"`
  `maxlength="30"`
  `required`
`/>`

`<!-- Number input -->`
`<input `
  `type="number"`
  `id="quantity"`
  `name="quantity"`
  `min="2"`
  `max="10"`
  `disabled`
`/>`

`<!-- Button -->`
`<input type="button" value="Show Alert" />`

**label elemento:** se utiliza para crear una etiqueta para un campo de entrada.

**for atributo:** se utiliza para especificar para qué campo de entrada es la etiqueta.

**Asociación implícita de formularios:** las entradas pueden asociarse con etiquetas envolviendo el campo de entrada dentro del elemento label.

`<form action="">`
  `<label>`
    `Full Name:`
    `<input type="text" />`
  `</label>`
`</form>`

**Asociación explícita de formularios:** las entradas pueden asociarse con etiquetas usando el atributo for en el elemento label.

`<form action="">`
  `<label for="email">Email Address: </label>`
  `<input type="email" id="email" />`
`</form>`

**button elemento:** se utiliza para crear un botón clickeable. Un botón también puede tener un atributo type, que se utiliza para controlar el comportamiento del botón cuando se activa. Ex. submit, reset, button.

`<button type="button">Show Form</button>`
`<button type="submit">Submit Form</button>`
`<button type="reset">Reset Form</button>`

**fieldset elemento:** se utiliza para agrupar entradas relacionadas.

**legend element:** se utiliza para agregar un pie de foto para describir el grupo de entradas.

`<!-- Radio group -->`
`<fieldset>`
  `<legend>Was this your first time at our hotel?</legend>`

  `<label for="yes-option">Yes</label>`
  `<input id="yes-option" type="radio" name="hotel-stay" value="yes" />`

  `<label for="no-option">No</label>`
  `<input id="no-option" type="radio" name="hotel-stay" value="no" />`
`</fieldset>`

`<!-- Checkbox group -->`
`<fieldset>`
  `<legend>`
    `Why did you choose to stay at our hotel? (Check all that apply)`
  `</legend>`

  `<label for="location">Location</label>`
  `<input type="checkbox" id="location" name="location" value="location" />`

  `<label for="price">Price</label>`
  `<input type="checkbox" id="price" name="price" value="price" />`
`</fieldset>`

**Estado enfocado:** este es el estado de un campo de entrada cuando es seleccionado por el usuario.

## Trabajando con Elementos y Atributos de Tabla HTML

**Elemento de tabla:** se utiliza para crear una tabla HTML.

**Elemento de encabezado de tabla (thead):** se utiliza para agrupar el contenido del encabezado en una tabla HTML.

**Elemento de fila de tabla (tr):** se utiliza para crear una fila en una tabla HTML.

**Elemento de encabezado de celda de tabla (th):** se utiliza para crear una celda de encabezado en una tabla HTML.

**Elemento del cuerpo de la tabla (tbody):** se utiliza para agrupar el contenido del cuerpo en una tabla HTML.

**Elemento de celda de datos de tabla (td):** se utiliza para crear una celda de datos en una tabla HTML.

**Elemento del pie de página de la tabla (tfoot):** se utiliza para agrupar el contenido del pie de página en una tabla HTML.

**caption element:** utilizado para agregar un título a una tabla HTML.

**colspan attribute:** utilizado para especificar el número de columnas que debe abarcar una celda de tabla.

`<table>`
  `<caption>Exam Grades</caption>`

  `<thead>`
    `<tr>`
      `<th>Last Name</th>`
      `<th>First Name</th>`
      `<th>Grade</th>`
    `</tr>`
  `</thead>`

  `<tbody>`
    `<tr>`
      `<td>Davis</td>`
      `<td>Alex</td>`
      `<td>54</td>`
    `</tr>`

    `<tr>`
      `<td>Doe</td>`
      `<td>Samantha</td>`
      `<td>92</td>`
    `</tr>`

    `<tr>`
      `<td>Rodriguez</td>`
      `<td>Marcus</td>`
      `<td>88</td>`
    `</tr>`
  `</tbody>`

  `<tfoot>`
    `<tr>`
      `<td colspan="2">Average Grade</td>`
      `<td>78</td>`
    `</tr>`
  `</tfoot>`
`</table>`

## Trabajando con herramientas HTML

**Validador HTML:** una herramienta que verifica la sintaxis del código HTML para asegurar su validez.

**Inspector DOM:** una herramienta que permite inspeccionar y modificar la estructura HTML de una página web.

**Devtools:** un conjunto de herramientas de desarrollo web incorporadas directamente en el navegador que ayudan a depurar, perfilar y analizar páginas web.



# Revisión de Accesibilidad de HTML

## Introducción a la Accesibilidad

**Guías de Accesibilidad para Contenidos Web:** Las Guías de Accesibilidad para Contenidos Web (WCAG) son un conjunto de guías para hacer el contenido web más accesible para personas con discapacidades. Los cuatro principios de WCAG son POUR que significa Perceptible, Operable, Comprensible, y Robusto.
Tecnología de Asistencia para la Accesibilidad

**Lectores de pantalla:** Programas de software que leen el contenido de una pantalla de computadora en voz alta. Son utilizadas por personas que son ciegas o tienen deficiencia visual para acceder a la web.

**Teclados de texto grande o braille:** Se utilizan por personas con discapacidades visuales para acceder a la web.
Magnificadores de pantalla: Programas de software que amplían el contenido de una pantalla de computadora. Son utilizadas por personas con visión baja para acceder a la web.

**Dispositivos de puntero alternativos:** Se utilizan por personas con discapacidades de movilidad para acceder a la web. Esto incluye dispositivos como joysticks, trackballs, y touchpads.

**Reconocimiento de voz:** Se utiliza por personas con discapacidades de movilidad para acceder a la web. Permite a los usuarios controlar un ordenador usando su voz.

## Herramientas de Auditoría de Accesibilidad

**Herramientas Comunes de Accesibilidad:** Google Lighthouse, Wave, IBM Equal Accessibility Checker, y axe DevTools son algunas de las herramientas de accesibilidad comunes utilizadas para auditar la accesibilidad de un sitio web.

## Mejores Prácticas de Accesibilidad

**Estructura adecuada de niveles de título:** Debes usar niveles de título adecuados para crear una estructura lógica para tu contenido. Esto ayuda a las personas que usan tecnologías asistivas a entender el contenido de tu sitio web.

**Accesibilidad y tablas:** Al usar tablas, debes usar el elemento th para definir las celdas de encabezado y el elemento td para definir las celdas de datos. Esto ayuda a las personas que usan tecnologías asistivas a entender la estructura de la tabla. Con el elemento caption, puedes escribir la descripción (o título) de una tabla, para que los usuarios, especialmente quienes usan tecnologías asistivas, puedan entender rápidamente el propósito y contenido de la tabla. Debes colocar el elemento caption inmediatamente después de la etiqueta de apertura del elemento table. De esta forma, los lectores de pantalla y otras tecnologías asistivas pueden proporcionar más contexto anunciando la descripción antes de leer el contenido.

**Importancia de que las entradas tengan una etiqueta asociada:** Debes usar el elemento label para asociar etiquetas con las entradas de formulario. Esto ayuda a las personas que usan tecnologías asistivas a entender el propósito de la entrada.

**Elemento span para accesibilidad:** Un elemento span es un contenedor genérico en línea para contenido. Se usa comúnmente para estilizar un fragmento de texto de forma diferente al texto circundante, o para envolver texto y darle un id que otros elementos (como atributos ARIA) puedan referenciar.

**Importancia de un buen texto alt:** Debes usar el atributo alt para proporcionar una alternativa textual para las imágenes. Esto ayuda a las personas que usan tecnologías asistivas a entender el contenido de la imagen.

**Importancia de un buen texto de enlace:** Debes usar texto descriptivo en los enlaces para ayudar a los usuarios a entender el propósito del enlace. Esto ayuda a las personas que usan tecnologías asistivas a entender el propósito del enlace.

**Buenas prácticas para hacer accesibles los contenidos de audio y video:** Debes proporcionar descripciones y transcripciones para los contenidos de audio y video para hacerlos accesibles a personas con discapacidades auditivas. También debes proporcionar descripciones de audio para los contenidos de video para hacerlos accesibles a personas con discapacidad visual.

**Atributo tabindex:** Se usa para hacer que los elementos sean enfocables y definir el orden relativo en que deben ser navegados usando el teclado. Es importante nunca usar el atributo tabindex con un valor mayor que 0. En lugar de eso, debes usar un valor de 0 o -1.

`<p tabindex="-1">Sorry, there was an error with your submission.</p>`

**accesskey atributo:** Se utiliza para definir un atajo de teclado para un elemento. Esto puede ayudar a los usuarios con discapacidades motrices a navegar más fácilmente por el sitio web.

`<button accesskey="s">Save</button>`
`<button accesskey="c">Cancel</button>`
`<a href="index.html" accesskey="h">Home</a>`

## WAI-ARIA, Roles y Atributos

**WAI-ARIA:** Significa Iniciativa de Accesibilidad Web - Aplicaciones de Internet Ricas Accesibles. Es un conjunto de atributos que se pueden añadir a los elementos HTML para mejorar la accesibilidad. Proporciona información adicional a las tecnologías de asistencia sobre el propósito y la estructura del contenido.

**Roles ARIA:** Un conjunto de roles predefinidos que se pueden añadir a los elementos HTML para definir su propósito. Esto ayuda a las personas que utilizan tecnologías asistivas a comprender el contenido del sitio web. Ejemplos incluyen role="tab", role="menu", y role="alert".

> Hay seis categorías principales de roles ARIA:

* **Roles de estructura de documentos:** Estos roles definen la estructura general de la página web. Con estos roles, las tecnologías de asistencia pueden entender las relaciones entre las diferentes secciones y ayudar a los usuarios a navegar por el contenido.

* **Roles de widgets:** Estos roles definen el propósito y la funcionalidad de elementos interactivos, como barras de desplazamiento.

* **Roles de punto de referencia:** Estos roles clasifican y etiquetan las secciones principales de una página web. Los lectores de pantalla los utilizan para proporcionar una navegación conveniente a secciones importantes de una página.

* **Roles de región viva:** Estos roles definen elementos con contenido que cambiará dinámicamente. De esta manera, los lectores de pantalla y otras tecnologías de asistencia pueden anunciar cambios a usuarios con discapacidades visuales.

* **Roles de ventana:** Estos roles definen sub-ventanas, como diálogos modales emergentes. Estos roles incluyen alertdialog y dialog.

* **Roles abstractos:** Estos roles ayudan a organizar el documento. Solo están destinados a ser utilizados internamente por el navegador, no por los desarrolladores, por lo que debe saber que existen, pero no debe usarlos en sus sitios web o aplicaciones web.

**Atributos aria-label y aria-labelledby:** Estos atributos se usan para darle a un elemento un nombre programático (o accesible), lo que ayuda a las personas que usan tecnología asistiva (como lectores de pantalla) a entender el propósito del elemento. A menudo se usan cuando la etiqueta visual de un elemento es una imagen o símbolo en lugar de texto. aria-label te permite definir el nombre directamente en el atributo, mientras que aria-labelledby te permite hacer referencia a texto existente en la página.

`<button aria-label="Search">`
    `_<i class="fas fa-search"></i>`
`</button>_`
`<input type="text" aria-labelledby="search-btn">`
`<button type="button" id="search-btn">Search</button>`

**Atributo aria-hidden:** Usado para ocultar un elemento de tecnologías de asistencia como los lectores de pantalla. Por ejemplo, esto puede utilizarse para ocultar imágenes decorativas que no proporcionan ningún contenido significativo.

`<button>`
    `<i class="fa-solid fa-gear" aria-hidden="true"></i>`
    `<span class="label">Settings</span>`
`</button>`

**aria-describedby atributo:** Se utiliza para proporcionar información adicional sobre un elemento asociándolo con otro elemento que contiene la información. Esto da a las personas que utilizan lectores de pantalla acceso inmediato a la información adicional cuando navegan al elemento. El uso común incluiría asociar instrucciones de formato a una entrada de texto o un mensaje de error a una entrada después de una presentación de formulario no válida.

`<form>`
    `<label for="password">Password:</label>`
    `<input type="password" id="password" aria-describedby="password-help" />`
    `<p id="password-help">Your password must be at least 8 characters long.</p>`
`</form>`






# Revisión de HTML

## Conceptos Básicos de HTML

**Rol del HTML:** HTML (Lenguaje de Marcado de Hipertexto) es la base de la estructura web, definiendo los elementos de una página web.
Elementos HTML: Se usan para representar contenido en la página. La mayoría están formados por una etiqueta de apertura y una de cierre (por ejemplo, `<h1></h1>`, `<p></p>`).

**Estructura de HTML:** HTML consiste en un head y un body, donde se estructuran los metadatos, estilos y contenido.

**Elementos HTML comunes:** encabezados (`<h1>` - `<h6>`), párrafos (`<p>`) y contenedores div (`<div>`).

**div elementos:** El elemento div es un elemento HTML genérico que no tiene significado semántico. Se utiliza como un contenedor genérico para contener otros elementos HTML.

**Elementos Vacíos:** No tienen una etiqueta de cierre (por ejemplo, `<img>`).

**Atributos:** Agregando metadatos y comportamiento a los elementos.

## Identificadores y Agrupación

**IDs:** Identificadores de elementos únicos.

**Clases:** Agrupación de elementos para estilo y comportamiento.

## Caracteres Especiales y Enlaces

**Entidades HTML:** Usar caracteres especiales como &amp; y &lt;.

**Elemento link:** Enlazando con hojas de estilo externas.

**Elemento script:** Integrando archivos JavaScript externos.

## Plantilla y Codificación

**HTML boilerplate:** Estructura básica de una página web, que incluye los elementos DOCTYPE, html, head, y body. Debe usarse como punto de partida para un documento HTML.

**Codificación de caracteres UTF-8:** Asegurar la visualización universal de caracteres.

## SEO y Compartición Social

**Etiquetas metadatos (description):** Proporcionando una corta descripción para la página web y afectando el SEO.

**Etiquetas Open Graph:** Mejorando compartición en redes sociales.

## Elementos Multimedios y Optimización

**Elementos reemplazados:** Contenido embebido (por ejemplo, imágenes, iframes).

**Optimizando medios:** Técnicas para mejorar el rendimiento de los medios.

**Formatos de imagen y licencias:** Entendiendo derechos de uso y tipos.

**SVGs:** Gráficos vectoriales escalables para visuales nítidos.

## Integración Multimedia

**Elementos de audio y video HTML:** Incorporando multimedia.

**Incrustación con <iframe>**: Integrando contenido de video externo.

## Rutas y Comportamiento de Enlaces

**Tipos de atributo de destino:** Controlando el comportamiento de los enlaces.

**Rutas absolutas vs. relativas:** Navegación por directorios.

**Sintaxis de ruta:** Comprendiendo /, ./, ../ para la navegación de archivos.

**Estados de enlace:** Gestionando diferentes interacciones de enlace (hover, activo).

**Enlaces internos:** Enlaza a otra sección de la página usando href="#id" en un elemento a y asignando al elemento de destino el mismo id.

## Importancia del HTML semántico

**Jerarquía estructural para elementos de encabezado:** Es importante usar el elemento de encabezado correcto para mantener la jerarquía estructural del contenido. El elemento h1 es el nivel más alto de encabezado y el elemento h6 es el nivel más bajo de encabezado.

**Elementos HTML presentacionales:** Elementos que definen la apariencia del contenido, por ejemplo, los elementos obsoletos center, big y font.

**Elementos Semánticos de HTML:** Estos elementos proporcionan significado a la estructura del contenido. Ejemplos incluyen:

**<header>:** Representa contenido introductorio.

**<nav>:** Contiene enlaces de navegación.

**<article>:** Representa contenido autónomo.

**<aside>:** Usado para barras laterales o contenido relacionado.

**<section>:** Agrupa contenido relacionado dentro de un documento

**<footer>:** Define el pie de página para una sección o documento.

**Elementos HTML semánticos**

**Elemento de Énfasis (em):** Marca texto que tiene énfasis de presión.

**Elemento de Texto Idiomático (i):** Usado para resaltar voz o estado de ánimo alternativo, términos idiomáticos de otro idioma, términos técnicos y pensamientos.

**Elemento de Importancia Fuerte (strong):** Marca texto que tiene importancia fuerte.

**Elemento para Llamar la Atención (b):** Usado para llamar la atención sobre el texto que no es importante para el significado del contenido.

**Elemento de Lista de Descripción (dl):** Usado para representar una lista de agrupaciones de término-descripción.

**Elemento de Término de Descripción (dt):** Usado para representar el término que se está definiendo.

**Elemento de Detalles de Descripción (dd):** Usado para representar la descripción del término.

**Elemento de Bloque de Cita (blockquote):** Usado para representar una sección que es citada de otra fuente.

**Elemento de Cita en Línea (q):** Usado para representar una cita corta en línea.

**Elemento de Abreviación (abbr):** Usado para representar una abreviatura o acrónimo.

**Elemento de Dirección de Contacto (address):** Usado para representar la información de contacto.

**Elemento (Fecha) Hora (time):** Usado para representar una fecha y/o hora.

**Elemento de Superíndice (sup):** Usado para representar texto en superíndice.

**Elemento de Subíndice (sub):** Usado para representar texto en subíndice.

**Elemento de Código en Línea (code):** Usado para representar un fragmento de código informático.

**Elemento de Anotación No Articulada (u):** Usado para representar un segmento de texto en línea que debe ser renderizado de una manera que indique que tiene una anotación no textual.

**Elemento de Anotación Ruby (ruby):** Usado para representar el texto de una anotación ruby.

**Elemento de Tachado (s):** Usado para representar contenido que ya no es preciso o relevante.

## Elementos y Atributos de Formularios HTML

### Formularios

**form element:** Usado para crear un formulario HTML para la entrada del usuario.

**Tipos de Entrada Comunes:**

text, email, password, radio, checkbox, number, date.

**action atributo:** se utiliza para especificar la URL a donde se deben enviar los datos del formulario.

**method atributo:**se utiliza para especificar el método HTTP a utilizar al enviar los datos del formulario. Los métodos más comunes son GET y POST.

`<form method="value-goes-here" action="url-goes-here">`
  `<!-- inputs go inside here -->`
`</form>`

**input elemento:** se utiliza para crear un campo de entrada para la entrada del usuario.

**Atributo type:** se usa para especificar el tipo de campo de entrada, por ejemplo, text, email, number, radio, checkbox.

**placeholder atributo:** se utiliza para mostrar una pista al usuario de qué ingresar en el campo de entrada.

**value atributo:** se utiliza para especificar el valor de la entrada. Si la entrada tiene un tipo button, el atributo value se puede utilizar para establecer el texto del botón.

**name attribute:** usado para asignar un nombre a un campo de entrada, que sirve como clave cuando los datos del formulario se envían. Para los botones de opción, asignarles el mismo name los agrupa, de modo que solo una opción en el grupo puede ser seleccionada a la vez.

**Atributo size:** usado para definir el número de caracteres que deben ser visibles mientras el usuario escribe en el input.

**min attribute:** se puede usar con tipos de entrada como number para especificar el valor mínimo permitido en el campo de entrada.

**max attribute:** se puede usar con tipos de entrada como number para especificar el valor máximo permitido en el campo de entrada.

**Atributo minlength:** usado para especificar el número mínimo de caracteres requeridos en un campo de input.

**Atributo maxlength:** usado para especificar el número máximo de caracteres permitidos en un campo de input.

**required atributo:** se utiliza para especificar que un campo de entrada debe completarse antes de enviar el formulario.

**disabled atributo:** se utiliza para especificar que un campo de entrada debe estar desactivado.

**readonly atributo:** se utiliza para especificar que un campo de entrada es de sólo lectura.

`<!-- Text input -->`
`<input `
  `type="text"`
  `id="name"`
  `name="name"`
  `placeholder="e.g. Quincy Larson"`
  `size="20"`
  `minlength="5"`
  `maxlength="30"`
  `required`
`/>`

`<!-- Number input -->`
`<input `
  `type="number"`
  `id="quantity"`
  `name="quantity"`
  `min="2"`
  `max="10"`
  `disabled`
`/>`

`<!-- Button -->`
`<input type="button" value="Show Alert" />`

**label elemento:** se utiliza para crear una etiqueta para un campo de entrada.

**for atributo:** se utiliza para especificar para qué campo de entrada es la etiqueta.

**Asociación implícita de formularios:** las entradas pueden asociarse con etiquetas envolviendo el campo de entrada dentro del elemento label.

`<form action="">`
  `<label>`
    `Full Name:`
    `<input type="text" />`
  `</label>`
`</form>`

**Asociación explícita de formularios:** las entradas pueden asociarse con etiquetas usando el atributo for en el elemento label.

`<form action="">`
  `<label for="email">Email Address: </label>`
  `<input type="email" id="email" />`
`</form>`

**Elemento button:** se usa para crear un botón clickeable. Un botón también puede tener un atributo type, que controla el comportamiento del botón cuando se activa, por ejemplo, submit, reset, button.

`<button type="button">Show Form</button>`
`<button type="submit">Submit Form</button>`
`<button type="reset">Reset Form</button>`

**fieldset elemento:** se utiliza para agrupar entradas relacionadas.

**legend element:** se utiliza para agregar un pie de foto para describir el grupo de entradas.

`<!-- Radio group -->`
`<fieldset>`
  `<legend>Was this your first time at our hotel?</legend>`

  `<input id="yes-option" type="radio" name="hotel-stay" value="yes" />`
  `<label for="yes-option">Yes</label>`

  `<input id="no-option" type="radio" name="hotel-stay" value="no" />`
  `<label for="no-option">No</label>`
`</fieldset>`

`<!-- Checkbox group -->`
`<fieldset>`
  `<legend>`
    `Why did you choose to stay at our hotel? (Check all that apply)`
  `</legend>`

  `<input type="checkbox" id="location" name="location" value="location" />`
  `<label for="location">Location</label>`

  `<input type="checkbox" id="price" name="price" value="price" />`
  `<label for="price">Price</label>`
`</fieldset>`

**Estado enfocado:** este es el estado de un campo de entrada cuando es seleccionado por el usuario.

## Trabajando con Elementos y Atributos de Tabla HTML

**Elemento de tabla:** se utiliza para crear una tabla HTML.

**Elemento de encabezado de tabla (thead):** se utiliza para agrupar el contenido del encabezado en una tabla HTML.

**Elemento de fila de tabla (tr):** se utiliza para crear una fila en una tabla HTML.

**Elemento de encabezado de celda de tabla (th):** se utiliza para crear una celda de encabezado en una tabla HTML.

**Elemento del cuerpo de la tabla (tbody):** se utiliza para agrupar el contenido del cuerpo en una tabla HTML.

**Elemento de celda de datos de tabla (td):** se utiliza para crear una celda de datos en una tabla HTML.

**Elemento del pie de página de la tabla (tfoot):** se utiliza para agrupar el contenido del pie de página en una tabla HTML.

**caption element:** utilizado para agregar un título a una tabla HTML.

**colspan attribute:** utilizado para especificar el número de columnas que debe abarcar una celda de tabla.

`<table>`
  `<caption>Exam Grades</caption>`

  `<thead>`
    `<tr>`
      `<th>Last Name</th>`
      `<th>First Name</th>`
      `<th>Grade</th>`
    `</tr>`
  `</thead>`

  `<tbody>`
    `<tr>`
      `<td>Davis</td>`
      `<td>Alex</td>`
      `<td>54</td>`
    `</tr>`

    `<tr>`
      `<td>Doe</td>`
      `<td>Samantha</td>`
      `<td>92</td>`
    `</tr>`

    `<tr>`
      `<td>Rodriguez</td>`
      `<td>Marcus</td>`
      `<td>88</td>`
    `</tr>`
  `</tbody>`

  `<tfoot>`
    `<tr>`
      `<td colspan="2">Average Grade</td>`
      `<td>78</td>`
    `</tr>`
  `</tfoot>`
`</table>`

## Herramientas HTML

**Validador HTML:** Una herramienta que revisa la sintaxis del código HTML para asegurar que es válido.

**Inspector DOM:** Una herramienta que te permite inspeccionar y modificar la estructura HTML de una página web.

**Herramientas para Desarrolladores (Devtools):** Un conjunto de herramientas para desarrolladores web integradas directamente en el navegador que te ayudan a depurar, perfilar y analizar páginas web.

## Introducción a la Accesibilidad

**Guías de Accesibilidad para Contenidos Web:** Las Guías de Accesibilidad para Contenidos Web (WCAG) son un conjunto de guías para hacer el contenido web más accesible para personas con discapacidades. Los cuatro principios de WCAG son POUR que significa Perceptible, Operable, Comprensible, y Robusto.

## Tecnología de Asistencia para la Accesibilidad

**Lectores de pantalla:** Programas de software que leen el contenido de una pantalla de computadora en voz alta. Son utilizadas por personas que son ciegas o tienen deficiencia visual para acceder a la web.

**Teclados de texto grande o braille:** Se utilizan por personas con discapacidades visuales para acceder a la web.

**Magnificadores de pantalla:** Programas de software que amplían el contenido de una pantalla de computadora. Son utilizadas por personas con visión baja para acceder a la web.

**Dispositivos de puntero alternativos:** Se utilizan por personas con discapacidades de movilidad para acceder a la web. Esto incluye dispositivos como joysticks, trackballs, y touchpads.

**Reconocimiento de voz:** Se utiliza por personas con discapacidades de movilidad para acceder a la web. Permite a los usuarios controlar un ordenador usando su voz.

## Herramientas de Auditoría de Accesibilidad

**Herramientas Comunes de Accesibilidad:** Google Lighthouse, Wave, IBM Equal Accessibility Checker, y axe DevTools son algunas de las herramientas de accesibilidad comunes utilizadas para auditar la accesibilidad de un sitio web.

## Mejores Prácticas de Accesibilidad

**Estructura de nivel de encabezado adecuado:** Debe utilizar niveles de encabezado adecuados para crear una estructura lógica para su contenido. Esto ayuda a las tecnologías de asistencia a entender el contenido de tu sitio web.

**Accesibilidad y Tablas:** Al utilizar tablas, debes usar el elemento th para definir celdas de encabezado y el elemento td para definir celdas de datos. Esto ayuda a las tecnologías de asistencia a entender la estructura de la tabla.

**Importancia de que las entradas tengan una etiqueta asociada:** Debes usar el elemento label para asociar etiquetas con inputs de formulario. Esto ayuda a las tecnologías de asistencia a entender el propósito del input.

**Importancia de un buen texto alt:** Debe utilizar el atributo alt para proporcionar una alternativa de texto para imágenes. Esto ayuda a las tecnologías de asistencia a entender el contenido de la imagen.

**Importancia de un buen texto de enlace:** Debe utilizar texto descriptivo para los enlaces para ayudar a los usuarios a comprender el propósito del enlace.

**Mejores prácticas para hacer el contenido de audio y video accesible:** Debe proporcionar subtítulos y transcripciones para el contenido de audio y video para hacerlo accesible a las personas con discapacidades auditivas. También debe proporcionar descripciones de audio para el contenido de video para hacerlo accesible a las personas con discapacidades visuales.

**tabindex atributo:** Se utiliza para hacer que los elementos sean enfocables y definir el orden relativo en el que deben ser navegados utilizando el teclado. Es importante no utilizar nunca el atributo tabindex con un valor mayor que 0. En su lugar, debes utilizar un valor de 0 o -1.

**accesskey atributo:** Se utiliza para definir un atajo de teclado para un elemento. Esto puede ayudar a los usuarios con discapacidades motrices a navegar más fácilmente por el sitio web.

## WAI-ARIA, Roles y Atributos

**WAI-ARIA:** Significa Iniciativa de Accesibilidad Web - Aplicaciones de Internet Ricas Accesibles. Es un conjunto de atributos que se pueden añadir a los elementos HTML para mejorar la accesibilidad. Proporciona información adicional a las tecnologías de asistencia sobre el propósito y la estructura del contenido.

**Roles ARIA:** Un conjunto de roles predefinidos que se pueden añadir a los elementos HTML para definir su propósito. Esto ayuda a las tecnologías de asistencia a entender el contenido del sitio web. Ejemplos incluyen role="tab", role="menu", y role="alert".

**Atributos aria-label y aria-labelledby:** Estos atributos se usan para darle a un elemento un nombre programático (o accesible), lo que ayuda a la tecnología asistiva (como los lectores de pantalla) a entender el propósito del elemento. Se usan frecuentemente cuando la etiqueta visual de un elemento es una imagen o símbolo en lugar de texto. aria-label te permite definir el nombre directamente en el atributo, mientras que aria-labelledby te permite hacer referencia a texto existente en la página.

**Atributo aria-hidden:** Usado para ocultar un elemento de tecnologías de asistencia como los lectores de pantalla. Por ejemplo, esto puede utilizarse para ocultar imágenes decorativas que no proporcionan ningún contenido significativo.

**aria-describedby atributo:** Se utiliza para proporcionar información adicional sobre un elemento asociándolo con otro elemento que contiene la información. Esto ayuda a las tecnologías de asistencia a entender el propósito del elemento.




# Revisión de conceptos básicos de computación

## Comprender los conceptos básicos de computación, internet y herramientas para desarrolladores

**Placa base:** contiene toda la memoria, conectores y discos duros necesarios para que funcione la computadora. Sirve como la placa de circuito principal del equipo.

**Unidad central de procesamiento (CPU):** un procesador responsable de ejecutar instrucciones y realizar cálculos.

**Memoria de acceso aleatorio (RAM):** un lugar de almacenamiento temporal para la CPU de la computadora.

**Disco duro (HDD):** un lugar de almacenamiento permanente que se usa para guardar datos incluso cuando la computadora está apagada.

**Unidad de estado sólido (SSD):** memoria flash no volátil que puede usarse en lugar de un disco duro.

**Unidad de fuente de poder (PSU):** responsable de convertir la electricidad del enchufe en una forma que la computadora pueda usar.

**Unidad de procesamiento gráfico (GPU):** responsable de renderizar los elementos visuales en la pantalla de la computadora.

**Diferentes tipos de proveedores de servicios de internet:** un proveedor de servicios de internet (ISP) es una empresa que ofrece acceso a internet. Hay diferentes tipos de ISP, incluyendo dial-up, DSL, cable, fibra óptica y satélite.

**Formas seguras de iniciar sesión en tu computadora:** ejemplos de formas seguras para iniciar sesión incluyen usar una contraseña fuerte, habilitar la autenticación de dos factores y usar un administrador de contraseñas.

**Entorno de desarrollo integrado (IDE):** una herramienta que ayuda a los desarrolladores a escribir, probar y depurar código de manera eficiente.

**Editor de código:** una herramienta que los desarrolladores usan para escribir y depurar código.

**Git:** un sistema de control de versiones popular que permite a los desarrolladores rastrear cambios en su código y colaborar con otros.

**Servicios de hosting en la nube para repositorios:** un repositorio es un lugar de almacenamiento para archivos de proyectos e historial de versiones. Los servicios de hosting en la nube populares para repositorios incluyen GitHub, GitLab y Bitbucket.

**Gestores de paquetes:** herramientas que ayudan a los desarrolladores a simplificar el proceso de agregar, actualizar y eliminar bibliotecas y dependencias de proyectos. Ejemplos incluyen npm, pip y Maven.

**Bibliotecas y frameworks de pruebas:** las pruebas se realizan en el software para asegurar que el código funcione como se espera. Ejemplos de bibliotecas y frameworks de pruebas incluyen Jest, PHPUnit y JUnit.

## Trabajar con archivos, sistemas de archivos y formatos de medios

**Buenas prácticas para nombrar archivos:** querrás nombrar tus archivos de una manera que sea fácil de entender y mantener. Por ejemplo, about-us.html es un nombre más descriptivo que page1.html.

**Directorio raíz:** directorio de nivel superior en un sistema de archivos. Directorio es otro nombre para carpeta.

**Markdown:** un lenguaje de marcado comúnmente usado para documentación y archivos README. Un archivo README es un archivo que contiene información sobre un proyecto, como cómo instalarlo y usarlo.

**index.html:** representa la página predeterminada que se muestra cuando un usuario visita un sitio web.

**Crear, mover y eliminar archivos y carpetas usando Explorer/Finder:** Explorer es el administrador de archivos en Windows, y Finder es el administrador de archivos en macOS. Puedes usar estas herramientas para crear, mover y eliminar archivos y carpetas.

**Buscar archivos y carpetas:** puedes usar la función de búsqueda en Explorer o Finder para encontrar archivos y carpetas en tu computadora.

**Tipos de archivos HTML, CSS y JS:** la extensión .html se usa para archivos HTML, .css para archivos CSS y .js para archivos JavaScript.

**Formatos comunes de imágenes y gráficos:** JPEG y PNG son formatos comunes de archivos de imagen. GIF es otro formato común de imagen que soporta animación. SVG es un formato de archivo para gráficos vectoriales.

**Formatos comunes de audio y video:** el formato MP3 se usa comúnmente para archivos de audio. El formato MP4 se usa comúnmente para archivos de video. El formato MOV fue desarrollado por Apple y se usa comúnmente para archivos de video.

**Formatos comunes de fuentes:** el formato TTF se usa comúnmente para fuentes TrueType. El formato WOFF se usa comúnmente para fuentes web. El sucesor de WOFF es WOFF2, que ofrece mejor compresión.

**ZIP:** un formato de archivo que se usa para comprimir archivos y carpetas.

## Navegar por la web de manera efectiva

**¿Qué es un navegador web?:** una aplicación de software que permite a los usuarios acceder y ver sitios web en internet.

**¿Qué es un motor de búsqueda?:** una herramienta que permite a los usuarios buscar información en internet. Ejemplos incluyen Google, Bing y Yahoo.

**Navegadores web comunes:** algunos ejemplos de navegadores web comunes incluyen Google Chrome, Mozilla Firefox y Microsoft Edge.

**Estrategias comunes de búsqueda:** puedes usar _site:_ seguido de la URL de un sitio web para buscar contenido en ese sitio. Puedes usar _filetype:_ seguido de una extensión de archivo para buscar archivos de ese tipo. Puedes anteponer un signo menos a un término de búsqueda para excluir resultados que contengan ese término. Puedes anteponer un signo más a un término de búsqueda para incluir resultados que contengan ese término.