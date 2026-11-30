# ¿Qué es HTML?

HTML, que significa _HyperText Markup Language_, es un lenguaje de marcado para crear páginas web. Cuando visitas un sitio web y ves contenido como párrafos, títulos, enlaces, imágenes y videos, eso es HTML.

Aquí tienes un pequeño ejemplo usando elementos HTML. Prueba a editar parte del texto en el editor y verás los cambios actualizarse en la ventana de vista previa.

`<h1>Main heading element</h1>`

`<p>I am a paragraph element.</p>`

HTML representa el contenido y la estructura de una página web mediante el uso de elementos. La mayoría de los elementos tendrán una etiqueta de apertura y una de cierre. A veces, esas etiquetas se denominan etiquetas de inicio y de fin. Entre esas dos etiquetas, tendrás el contenido. Este contenido puede ser texto o otros elementos HTML.

Aquí tienes otro ejemplo de un elemento de párrafo.

`<p>I am a paragraph element.</p>`

## Etiquetas de apertura y cierre

Tanto las etiquetas de apertura como las de cierre comienzan con un corchete angular izquierdo (<) y terminan con un corchete angular derecho (>), con el nombre de la etiqueta colocado entre estos corchetes angulares. Aunque los nombres de las etiquetas HTML no distinguen entre mayúsculas y minúsculas, es una convención ampliamente aceptada y una buena práctica escribirlas en minúsculas.

Aquí hay un vistazo más de cerca solo a las etiquetas de apertura y cierre del párrafo:

`<p>`
`</p>`

Lo que distingue una etiqueta de apertura de una de cierre es la barra diagonal (/) colocada inmediatamente después del corchete angular izquierdo en una etiqueta de cierre. Algunos elementos HTML no tienen etiqueta de cierre. Estos se conocen como elementos vacíos.

## Elementos vacíos

Aquí hay un ejemplo de un elemento de imagen que es un elemento vacío:

`<img>`

Observa que este elemento de imagen no tiene etiqueta de cierre y no tiene contenido. Los elementos vacíos no pueden tener contenido y solo tienen una etiqueta de inicio.

A veces verás elementos void que usan un / antes del > así:

`<img />`

Aunque muchos formateadores de código como Prettier eligen incluir el / en elementos void, la especificación de HTML indica que la presencia del / "no marca la etiqueta de inicio como autocerrada sino que es innecesaria y no tiene ningún efecto".

En el desarrollo real, verás ambas formas, por lo que es importante estar familiarizado con las dos.

## Atributos de HTML
Si quieres mostrar una imagen, necesitarás incluir un par de atributos dentro de tu elemento de imagen. Un atributo es un valor especial que se usa para ajustar el comportamiento de un elemento HTML.

Aquí tienes un ejemplo de un elemento de imagen con un atributo _src_. Actualiza el valor del atributo _src_ a (https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg) y verás que la imagen cambia a dos gatos durmiendo pacíficamente.

`<img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/running-cats.jpg" />`

El atributo src se utiliza para especificar la ubicación de esa imagen. Para los elementos de imagen, es una buena práctica incluir otro atributo llamado el atributo alt. El atributo alt se utiliza para proporcionar un texto descriptivo breve para las imágenes.

Aquí tienes un ejemplo de un elemento de imagen con los atributos _src_ y_alt._ Intenta romper la imagen actualizando el valor de src a "https://.freecodecamp.org/curriculum/cat-photo-app/cats.jpg". Verás que la imagen desaparece y solo se muestra el texto de _alt_.

`<img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg" alt="Two tabby kittens sleeping together on a couch." />`
## El rol de HTML junto con CSS y JavaScript

Entonces, te podrías preguntar si HTML por sí solo es suficiente para construir un sitio web. Bueno, la respuesta es: depende. Si estás construyendo un pequeño proyecto de práctica que solo muestra texto e imágenes, HTML por sí solo podría ser suficiente. Sin embargo, si estás creando un sitio web profesional moderno, necesitarás tener HTML, CSS y JavaScript.

HTML es para el contenido y la estructura. CSS es para el estilo. JavaScript es para agregar interactividad a tus páginas web. Una buena analogía para esto es comparar HTML, CSS y JavaScript con un edificio completo.

HTML representa los bloques, el concreto y el hierro que forman las paredes. Es la base que hace que el edificio sea fuerte. CSS representa el diseño interior y exterior que hace que el edificio se vea hermoso. JavaScript representa el sistema eléctrico y de agua que asegura el acceso ininterrumpido a agua y electricidad.



# ¿Qué es un atributo?

Un atributo es un valor colocado dentro de la etiqueta de apertura de un elemento HTML. Los atributos proporcionan información adicional sobre el elemento o especifican cómo debe comportarse el elemento. Aquí está la sintaxis básica de un atributo:

`<element attribute="value"></element>`

El nombre del atributo es seguido por un signo igual (=) y un valor entre comillas. El valor puede ser una cadena o un número, dependiendo del atributo.

## Los atributos href y target

Este primer ejemplo usa los atributos href y target. El atributo href especifica la URL de un enlace y el atributo target especifica dónde abrir el enlace.

**Nota:** El elemento a, también conocido como elemento ancla, se usa para crear hipervínculos. El texto entre las etiquetas a de apertura y cierre es la parte clickeable que los usuarios seleccionan para navegar.

Activa el editor interactivo y cambia el href="https://www.freecodecamp.org/news/" a href="https://www.freecodecamp.org". Ahora, cuando hagas clic en el enlace del editor interactivo, verás la página principal de freeCodeCamp en una nueva pestaña del navegador.

`<a href="https://www.freecodecamp.org/news/" target="_blank">Visit freeCodeCamp</a>`

Sin el atributo href, el enlace no funcionaría porque no habría una URL de destino. Por eso debes incluir este atributo href para que el enlace sea funcional. El target="_blank" permite que el enlace se abra en una nueva pestaña del navegador. Aprenderás más sobre el atributo target en lecciones futuras.

## Los atributos src y alt

Otros atributos comunes son los atributos src y alt, o alternativos, que se usan para especificar la fuente de una imagen y proporcionar un texto descriptivo alternativo para la imagen, respectivamente.

Activa el editor interactivo y cambia el src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg" a src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/running-cats.jpg". Luego cambia el alt="Two tabby kittens sleeping together on a couch." a alt="Two cats running in the dirt.".

`<img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg" alt="Two tabby kittens sleeping together on a couch." />`

Al igual que el atributo href, el atributo src es obligatorio porque especifica el archivo de imagen que se mostrará. El atributo alt no es obligatorio, pero se recomienda por motivos de accesibilidad. La accesibilidad significa asegurarse de que todos, incluidas las personas con discapacidades, puedan usar y entender cosas como sitios web, apps y espacios físicos. Aprenderás más sobre accesibilidad en las próximas lecciones.

## El atributo checked

Algunos atributos son un poco únicos con su sintaxis, como el atributo checked.

Activa el editor interactivo y prueba hacer clic en la casilla de verificación en la ventana de vista previa para ver cómo alterna entre un estado marcado y desmarcado.

`<input type="checkbox" checked />`

En el siguiente ejemplo, tenemos un elemento input con el atributo type establecido en checkbox. Los inputs se usan para recopilar datos de los usuarios, y el atributo type especifica el tipo de entrada. En este caso, esta entrada es una casilla de verificación. Aprenderás más sobre cómo funcionan los inputs en las próximas lecciones.

El atributo checked se utiliza para especificar que la casilla de verificación debe estar marcada por defecto. El atributo checked no requiere un valor. Si está presente, la casilla estará marcada por defecto. Si el atributo no está presente, la casilla de verificación estará desmarcada. Esto se conoce como un atributo booleano. Aprenderás más sobre los booleanos en general cuando llegues a la sección de JavaScript.

Activa el editor interactivo e intenta eliminar el atributo checked del input. Verás que la casilla ya no está marcada por defecto.

`<input type="checkbox" checked />`

## Otros atributos booleanos

Hay varios atributos booleanos comunes que encontrarás en HTML, como disabled, readonly, y required. Estos atributos se utilizan para especificar el estado de un elemento, como si está deshabilitado, es de solo lectura, o es requerido.

Aquí tienes un ejemplo de un elemento de texto input que está deshabilitado por defecto. Activa el editor interactivo y prueba hacer clic en el elemento input en la ventana de vista previa. Ahora elimina el atributo disabled del elemento input y verás que el input ya no está deshabilitado por defecto. Ahora deberías poder hacer clic en él y escribir dentro del campo.

`<input type="text" disabled>`

HTML tiene muchos atributos que se pueden usar para personalizar el comportamiento y la apariencia de los elementos en una página web. Entender cómo usar los atributos es esencial para crear contenido web interactivo y accesible. En las próximas lecciones, aprenderás sobre más atributos de HTML y cómo usarlos eficazmente en tus proyectos de desarrollo web.



# ¿Cuál es el papel del elemento de enlace en HTML y cómo se puede usar para enlazar a hojas de estilo externas?

Aprendamos sobre el elemento link y cómo usarlo para enlazar a hojas de estilo externas.

El elemento link se usa para enlazar a recursos externos como hojas de estilo e íconos del sitio. Aquí está la sintaxis básica para usar el elemento link para un archivo CSS externo:

`<link rel="stylesheet" href="./styles.css" />`

El atributo rel se usa para especificar la relación entre el recurso enlazado y el documento HTML. En esta situación, necesitamos especificar que este recurso enlazado es una stylesheet.

Se considera una buena práctica separar el HTML y CSS en diferentes archivos. Los desarrolladores usarán el elemento link para sus archivos CSS externos en lugar de escribir todo en el documento HTML.

El atributo href se usa para especificar la ubicación del URL para el recurso externo.

El . seguido de una barra diagonal en el ejemplo indica a la computadora que busque en la carpeta o directorio actual el archivo styles.css.

El elemento link debe colocarse dentro del elemento head como se ve en el siguiente ejemplo:

`<head>`
  `<meta charset="UTF-8" />`

  `<meta name="viewport" content="width=device-width, initial-scale=1.0" />`

  `<title>Examples of the link element</title>`

  `<link rel="stylesheet" href="./styles.css" />`

`</head>`

A menudo verás múltiples elementos link dentro de un código profesional que enlazan a diferentes hojas de estilo, fuentes e íconos. Aquí tienes un ejemplo de cómo usar el elemento link para enlazar a una fuente externa de Google llamada Playwrite Cuba:

`<link rel="preconnect" href="https://fonts.googleapis.com" />`

`<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />`

`<link`

  `href="https://fonts.googleapis.com/css2?family=Playwrite+CU:wght@100..400&display=swap"`

  `rel="stylesheet"`
`/>`

Google Fonts son un conjunto de fuentes personalizables gratuitas y de código abierto que puedes usar dentro de cualquier proyecto. Puedes elegir qué fuentes te gustaría usar y Google te proporcionará el código HTML y CSS necesario. En este ejemplo, el valor preconnect para el atributo rel le dice al navegador que cree una conexión anticipada con el valor especificado en el atributo href. Esto se hace para acelerar los tiempos de carga de estos recursos externos.

Otro caso de uso común para el elemento link es enlazar a íconos. Aquí hay un ejemplo de enlace a un favicon:

`<link rel="icon" href="favicon.ico" />`

Un favicon, que es la abreviatura de favorite icon, es un ícono pequeño que normalmente se muestra en la pestaña del navegador junto al título del sitio. Muchos sitios web usan un favicon para mostrar el ícono de su marca.



# ¿Qué es un boilerplate HTML y por qué es importante?

Aprendamos sobre el boilerplate HTML.

¿Qué es el código repetitivo de HTML, preguntas? Es como una plantilla lista para tus páginas web. Piénsalo como los cimientos de una casa. Un código repetitivo incluye la estructura básica y los elementos esenciales que todo documento HTML necesita. Te ahorra tiempo y ayuda a que tus páginas estén configuradas correctamente. Aquí tienes un ejemplo:

`<!DOCTYPE html>`

`<html lang="en">`

  `<head>`

    `<meta charset="UTF-8" />`

    `<meta`

       `name="viewport"`

       `content="width=device-width, initial-scale=1.0" />`

    `<title>freeCodeCamp</title>`

    `<link rel="stylesheet" href="./styles.css" />`

  `</head>`

  `<body>`

  `</body>`

`</html>`

Analicemos las partes clave de este boilerplate. Primero, está la declaración DOCTYPE:

`<!DOCTYPE html>`

Le dice a los navegadores qué versión de HTML estás utilizando. A continuación, viene la etiqueta html:

`<!DOCTYPE html>`

`<html lang="en">`

  `<!--All other elements go inside here-->`

`</html>`

Esto envuelve todo tu contenido y puede especificar el idioma de tu página. Dentro de la etiqueta html, encontrarás dos secciones principales, un head y un body:

`<!DOCTYPE html>`

`<html lang="en">`

  `<head>`

    `<!--Important metadata goes here-->`

  `</head>`

  `<body>`

    `<!--Headings, paragraphs, images, etc. go inside here-->`

  `</body>`

`</html>`

La sección head contiene información importante tras bambalinas:

`<head>`
  `<meta charset="UTF-8" />`

  `<meta name="viewport" content="width=device-width, initial-scale=1.0" />`

  `<title>Document Title Goes Here</title>`

  `<link rel="stylesheet" href="./styles.css" />`

`</head>`

Los metadatos de tu sitio, contenidos en elementos meta, tienen detalles sobre cosas como la codificación de caracteres y cómo sitios como Twitter deberían mostrar la vista previa del enlace de tu página. El título de tu sitio, encontrado en el elemento title, determina el texto que aparece en la pestaña o ventana del navegador. Finalmente, generalmente se vinculan las hojas de estilo externas de tu página en la sección head usando elementos link.

La sección body es donde va todo tu contenido:

`<body>`

  `<h1>I am a main title</h1>`

  `<p>Example paragraph text</p>`

`</body>`

Ahora, ¿por qué es importante un boilerplate? Asegura que tus páginas estén estructuradas correctamente y funcionen bien en diferentes navegadores. Usar un boilerplate te ayuda a evitar errores comunes y seguir las mejores prácticas. Es un gran punto de partida para cualquier proyecto web. Recuerda, puedes personalizar tu propio boilerplate para adecuarse a tus necesidades. A medida que ganes experiencia, podrías añadir tus propios elementos preferidos o etiquetas meta. Al continuar mejorando tu boilerplate personal, descubrirás que te ahorra tiempo al comenzar nuevos proyectos.

La próxima vez que inicies un nuevo archivo HTML, considera usar un boilerplate. Definitivamente te dará una base sólida sobre la cual construir.





# ¿Qué es la codificación de caracteres UTF-8, y por qué es necesaria?

UTF-8, o UCS Transformation Format 8, es una codificación de caracteres estandarizada ampliamente usada en la web. La codificación de caracteres es el método que usan las computadoras para almacenar caracteres como datos. Esencialmente, todo el texto en una página web es una secuencia de caracteres almacenados como uno o más bytes. En informática, un byte es una unidad de datos que consiste en 8 bits, o dígitos binarios. UTF-8 soporta todos los caracteres del conjunto de caracteres Unicode, e incluye caracteres y símbolos de todos los sistemas de escritura, idiomas y símbolos técnicos. Aquí tienes un ejemplo de cómo usar el elemento meta con el atributo charset para establecer la codificación de caracteres a UTF-8:

`<meta charset="UTF-8" />`

Al establecer la codificación de caracteres en UTF-8, se asegurará de que el carácter acentuado "e" (é) se muestre correctamente en la página. Aquí hay un ejemplo de código extendido utilizando la codificación de caracteres UTF-8:

`<!DOCTYPE html>`

`<html lang="en">`

  `<head>`

    `<meta charset="UTF-8" />`

    `<meta name="viewport" content="width=device-width, initial-scale=1.0" />`

    `<title>Examples of the UTF-8 encoding</title>`

  `</head>`

  `<body>`

    `<p>Café</p>`

  `</body>`

`</html>`

Para cada nuevo proyecto que crees, debes incluir este elemento meta con el atributo charset configurado en UTF-8.






# Qué son los elementos div y cuándo deberías usarlos

El elemento div se usa como contenedor para agrupar otros elementos.

Aquí tienes un ejemplo de un elemento div. Agrega otro elemento párrafo dentro del elemento div y observa los cambios en la ventana de vista previa. Para ver las vistas previas, necesitarás activar el editor interactivo.

`<div>`

  `<p>Example paragraph element.</p>`

`</div>`

Principalmente usarás el elemento div cuando quieras agrupar elementos HTML que compartirán un conjunto de estilos CSS. Aprenderás más sobre CSS en futuras lecciones y talleres.

Aunque el elemento div se usa comúnmente en bases de código del mundo real, debes tener cuidado de no usarlo en exceso. Hay ocasiones en las que otro elemento sería más apropiado.

Por ejemplo, si quieres dividir tu contenido en secciones, entonces el elemento section sería más apropiado que un elemento div.

Agrega otro elemento section debajo del primero. Luego, dentro del elemento section, agrega elementos h2 y p. Puedes usar el texto que quieras y verás los cambios en la ventana de vista previa. Para interactuar con el ejemplo, necesitarás habilitar el editor interactivo.

`<section>`

  `<h2>Mammals</h2>`

  `<p>`

    `Mammals are warm-blooded animals with fur or hair. Most give birth to live`

    `young.`

  `</p>`

  `<ul>`

    `<li>Lion</li>`

    `<li>Elephant</li>`

    `<li>Dolphin</li>`

  `</ul>`

`</section>`


El elemento section tiene significado semántico sobre el elemento div, que no es semántico. La semántica es el significado de palabras o frases en un idioma. En HTML, que es un idioma, los elementos también tienen su propio significado semántico. Esto significa que si usas un elemento section, el navegador captará su significado semántico y sabrá tratarlo como una sección, ya sea en escritorios, móviles o donde sea.




# ¿Qué son los IDs y las clases, y cuándo debes usarlos?

El atributo id añade un identificador único a un elemento HTML.

Aquí tienes un ejemplo de un elemento h1 con un id de title.

Debajo del elemento h1, agrega un elemento h2 con un id establecido en "subtitle". Puedes escribir el texto que quieras para el h2 y verás los cambios en la ventana de vista previa. Para interactuar con el ejemplo, necesitarás habilitar el editor interactivo.

`<h1 id="title">Movie Review Page</h1>`

Puedes hacer referencia al nombre id de title dentro de tu JavaScript o CSS. Aquí tienes un ejemplo de CSS que hace referencia al id de title para cambiar el color del texto a red.

NOTA: Se ha proporcionado algo de CSS para ti en este ejemplo interactivo. No te preocupes por tratar de entender el código CSS porque aprenderás más sobre eso en lecciones futuras. Pero si quieres ver el cambio del color del texto a azul, activa el editor interactivo, haz clic en la pestaña styles.css y cambia color: red; a color: blue;.

`<!DOCTYPE html>`

`<html lang="en">`

  `<head>`

    `<meta charset="utf-8" />`

    `<meta`

       `name="viewport"`

       `content="width=device-width, initial-scale=1.0" />`

    `<title>Review page Example</title>`

    `<link rel="stylesheet" href="./styles.css" />`

  `</head>`

  `<body>`

    `<h1 id="title">Movie Review Page</h1>`

  `</body>`

`</html>`

`#title {`

  `color: red;`

`}`

El símbolo de almohadilla (#) delante de title indica a la computadora que quieres seleccionar un id con ese valor. Los nombres de id no deben usarse más de una vez y siempre deben ser únicos. Otra cosa a tener en cuenta sobre los valores de id es que no pueden contener espacios. Aquí tienes un ejemplo de cómo aplicar las palabras main y heading a un valor del atributo id:

`<h1 id="main heading">Main heading</h1>`

Los navegadores verán este espacio como parte del id, lo que causará problemas no deseados al momento de aplicar estilos y scripts. Los valores del atributo id solo deben contener letras, dígitos, guiones bajos y guiones.

En contraste con el atributo id, el valor del atributo class no necesita ser único y puede contener espacios.

Aquí tienes un ejemplo de cómo aplicar una clase llamada box a un elemento div.

`<div class="box"></div>`

Si quieres agregar múltiples nombres de clase a un elemento, puedes hacerlo separando los nombres con un espacio. Aquí tienes un ejemplo actualizado aplicando múltiples clases a un elemento div.

`<div class="box red-box"></div>`

Aquí tienes otro ejemplo de cómo aplicar múltiples clases a varios elementos div.

**NOTA:** Se ha proporcionado algo de CSS para ti en este ejemplo interactivo. No te preocupes por tratar de entender el código CSS porque aprenderás más sobre eso en lecciones futuras. Pero si quieres cambiar el color de las cajas primera y tercera, activa el editor interactivo y haz clic en la pestaña styles.css y cambia background-color: red; por background-color: black;.

`<!DOCTYPE html>`

`<html lang="en">`

  `<head>`

    `<meta charset="utf-8" />`

    `<meta`

       `name="viewport"`

       `content="width=device-width, initial-scale=1.0" />`

    `<title>Colored boxes example</title>`

    `<link rel="stylesheet" href="./styles.css" />`

  `</head>`

  `<body>`

    `<div class="box red-box"></div>`

    `<div class="box blue-box"></div>`

    `<div class="box red-box"></div>`

    `<div class="box blue-box"></div>`

  `</body>`

`</html>`

`.box {`

  `width: 100px;`

  `height: 100px;`

`}`

`.red-box {`

  `background-color: red;`

`}`

`.blue-box {`

  `background-color: blue;`

`}`

Entonces, para recapitular, ¿cuándo debes usar un id en lugar de una class? Las clases son mejores para usar cuando quieres aplicar un conjunto de estilos a muchos elementos. Si quieres apuntar a un elemento específico, es mejor usar un id porque esos valores deben ser únicos.




# ¿Cuál es el papel del elemento de script en HTML, y cómo se puede usar para enlazar archivos JavaScript externos?

El elemento script se usa para incrustar código ejecutable. La mayoría de los desarrolladores utilizarán esto para ejecutar código JavaScript. Se utiliza JavaScript para añadir interactividad a sus páginas web. Ejemplos comunes de uso de JavaScript incluyen juegos interactivos, carruseles de imágenes y formularios dinámicos que validan la entrada del usuario en tiempo real.

Aquí tienes un ejemplo de cómo usar el elemento script en un documento HTML. Quita el // que está delante de alert("Welcome to freeCodeCamp"); y deberías ver que aparece una alerta. Para ver las vistas previas, necesitarás activar el editor interactivo.

`<body>`

  `<script>`

    `// alert("Welcome to freeCodeCamp");`

  `</script>`

`</body>`

Aunque técnicamente puedes escribir todo tu código JavaScript dentro de las etiquetas script, se considera una buena práctica enlazar a un archivo JavaScript externo. Aquí hay un ejemplo de cómo usar el elemento script para enlazar a un archivo JavaScript externo:

`<script src="path-to-javascript-file.js"></script>`

El atributo src se usa aquí para especificar la ubicación de ese archivo JavaScript externo. src significa "source" (fuente). La razón por la que no se recomienda colocar todo tu JavaScript dentro del documento HTML es por la separación de preocupaciones. La separación de preocupaciones es un principio de diseño donde separas tus programas en secciones distintas y cada sección aborda una preocupación distinta. En este caso, queremos separar nuestro código JavaScript de nuestro código HTML.





# ¿Cuál es el papel de la Meta Descripción y cómo afecta al SEO?

SEO, o optimización para motores de búsqueda, es una práctica que optimiza las páginas web para que sean más visibles y tengan un mejor posicionamiento en los motores de búsqueda. Una forma de mejorar el SEO de tu sitio es proporcionar una descripción corta para la página web usando el elemento meta. Aquí tienes un ejemplo de cómo usar el elemento meta para establecer una descripción de página para un sitio de jardinería:

`<meta`
  `name="description"`
  `content="Discover expert tips and techniques for gardening in small spaces, choosing the right plants, and maintaining a thriving garden."`
`/>`

Establecer el atributo name como description asegura que los navegadores, motores de búsqueda y otras herramientas web interpreten correctamente estos metadatos. El atributo content es donde colocarás tu descripción. Se recomienda que mantengas tus descripciones cortas y concisas. Esto se debe a que los motores de búsqueda a menudo truncarán la descripción según el diseño de la página de resultados.

Similar a otros tipos de elementos meta, la descripción meta no será visible directamente en la página web. Un lugar donde se puede encontrar la descripción de la página es en el fragmento de resultados de motores de búsqueda. Aquí hay algunos ejemplos de fragmentos de resultados de páginas para el subreddit de FreeCodeCamp y los repositorios de GitHub:

> r/freeCodeCamp: This is the official subreddit for the freeCodeCamp.org community. Learn to
> code for free together with millions of other people...
> Our full-stack web development and machine learning curriculum is completely free and self-
> paced. We have thousands of interactive coding challenges to help you...

En los ejemplos, cada una de las descripciones de página se encuentra justo debajo de los enlaces del sitio. En un par de segundos, los usuarios pueden tener una idea general de qué trata la página y decidir hacer clic en los enlaces para obtener más información.

Aunque las descripciones meta no afectan directamente el posicionamiento de un sitio en los motores de búsqueda, tener una descripción sólida podría resultar en más tráfico hacia tu sitio web.





# ¿Cuál es el papel de las etiquetas Open Graph y cómo afectan al SEO?

El protocolo Open Graph le permite controlar cómo aparece el contenido de su sitio web en varias plataformas de redes sociales, como Facebook, LinkedIn y muchas más. Al establecer estas propiedades de Open Graph, puede atraer a los usuarios a querer hacer clic e interactuar con su contenido. Puede establecer estas propiedades a través de una colección de elementos meta dentro de su sección head en HTML.

La primera propiedad de OG importante para incluir sería el title. Aquí hay un ejemplo de cómo establecer el OG title para la página de inicio de freeCodeCamp:

`<meta content="freeCodeCamp.org" property="og:title" />`

Para el atributo property, necesitará especificar que es og:title. El atributo content es donde escribirá el título que desea que aparezca en los sitios de redes sociales.

La siguiente propiedad de OG importante sería el type. Aquí hay un ejemplo de cómo usar el OG type para la página de inicio de freeCodeCamp:

`<meta property="og:type" content="website" />`

La propiedad type se utiliza para representar el tipo de contenido que se comparte en redes sociales. Ejemplos de este contenido incluyen artículos, sitios web, videos o música.

La tercera propiedad de OG importante sería el image. Aquí hay un ejemplo de cómo establecer el OG image para la página de inicio de freeCodeCamp:

`<meta`
  `content="https://cdn.freecodecamp.org/platform/universal/fcc_meta_1920X1080-indigo.png"`
  `property="og:image"`
`/>`

En este ejemplo, la imagen de Open Graph apunta al logotipo de freeCodeCamp. Todas estas imágenes deben tener buena calidad con dimensiones y proporciones adecuadas. La mayoría de las plataformas de redes sociales incluirán criterios para los requisitos de imágenes para ayudarlo a garantizar que su contenido se muestre bien en su sitio. Por ejemplo, la página de documentación de developers.facebook.com indica:

"use imágenes de al menos 1200 por 630 píxeles para la mejor presentación en dispositivos de alta resolución. Al mínimo, debe usar imágenes de 600 por 315 píxeles para mostrar publicaciones de páginas de enlace con imágenes más grandes."

La cuarta propiedad de OG importante sería el url. Aquí hay un ejemplo de cómo establecer el OG url para la página de inicio de freeCodeCamp:

`<meta property="og:url" content="https://www.freecodecamp.org" />`

Hay muchas más propiedades de OG que puede establecer, como description, audio, video y locale. Sin embargo, el Open Graph url, image, type y title son las más importantes para incluir.

¿Entonces, cómo afectan estas propiedades de open graph al posicionamiento en buscadores? Cuando tu contenido se comparte en redes sociales, unas propiedades OG bien diseñadas pueden mejorar la apariencia de tu contenido en los feeds de los usuarios. Esto puede generar tasas de clics más altas, lo que podría indicar a los motores de búsqueda que tu contenido es relevante y atractivo.





# ¿Cuáles son los roles de los elementos HTML Audio y Video y cómo funcionan?

Los elementos audio y video te permiten añadir contenido de sonido y video a tus documentos HTML. El elemento audio soporta formatos de audio populares como mp3, wav y ogg. El elemento video soporta formatos mp4, ogg y webm.

## Agregar audio con el atributo src

Para incluir contenido de audio en tu página web, puedes usar el elemento audio con el atributo src que apunta a la ubicación de tu archivo de audio.

Como puedes ver en la ventana de vista previa, no aparece nada en la página. Para ver las vistas previas, necesitarás habilitar el editor interactivo.

`<audio src="https://cdn.freecodecamp.org/curriculum/js-music-player/cruising-for-a-musing.mp3"></audio>`

## Agregar controles de reproducción con el atributo controls

Si quieres ver el reproductor de audio en la página, entonces puedes agregar el elemento audio con el atributo controls.

Presiona play en la ventana de vista previa para escuchar una de las canciones de Quincy Larson. Para escuchar una canción diferente, cambia el valor de src a "https://cdn.freecodecamp.org/curriculum/js-music-player/never-not-favored.mp3". Para ver las vistas previas, necesitarás habilitar el editor interactivo.

`<audio src="https://cdn.freecodecamp.org/curriculum/js-music-player/cruising-for-a-musing.mp3" controls></audio>`

El atributo controls habilita a los usuarios para gestionar la reproducción de audio, incluyendo pausar o reanudar la reproducción. El atributo controls es un atributo booleano que se puede agregar a un elemento para habilitar controles de reproducción integrados. Si se omite, no se mostrarán controles.

**Nota:** Algunos navegadores, como Safari, pueden no mostrar un control de volumen por defecto incluso cuando el atributo controls está presente.

## Repetir audio con el atributo loop

Además de los atributos src y controls, hay varios otros atributos que mejoran la funcionalidad del elemento audio. El atributo loop es un atributo booleano que hace que el audio se reproduzca continuamente.

Aquí tienes un ejemplo de cómo usar el atributo loop para reproducir una de las canciones de Quincy Larson titulada "Can't stay down". Para ver el ciclo en acción, habilita el editor interactivo, mueve el cabezal de reproducción cerca del final de la canción y esta se reiniciará una vez que termine.

`<audio`

  `src="https://cdn.freecodecamp.org/curriculum/js-music-player/can't-stay-down.mp3"`

  `loop`

  `controls`

`></audio>`

## Silenciar audio con el atributo muted

Otro atributo que puedes usar es el atributo muted. Cuando está presente en el elemento audio, este atributo booleano inicia el audio en un estado silenciado. Aquí tienes un ejemplo de cómo usar el atributo muted.

Para escuchar la música, activa el editor interactivo y haz clic en el ícono de volumen en el reproductor de audio.

`<audio`

  `src="https://cdn.freecodecamp.org/curriculum/js-music-player/can't-stay-down.mp3"`

  `loop`

  `controls`

  `muted`

`></audio>`

## Soporte para múltiples formatos de audio

En cuanto a los tipos de archivos de audio, hay diferencias en qué navegadores soportan qué tipo. Para acomodar esto, puedes usar elementos source dentro del elemento audio, y el navegador seleccionará la primera fuente que comprenda. Aquí tienes un ejemplo de uso de múltiples elementos source para un elemento audio:

`<audio controls>`

  `<source src="audio.ogg" type="audio/ogg" />`

  `<source src="audio.wav" type="audio/wav" />`

  `<source src="audio.mp3" type="audio/mpeg" />`

`</audio>`

El navegador empezará primero con el tipo ogg, y si no puede reproducir el audio, pasará al siguiente tipo en la lista.

## Uso del elemento video

Todos los atributos que hemos aprendido hasta ahora también son compatibles con el elemento video. Aquí tienes un ejemplo de cómo usar un elemento video con los atributos loop, controls y muted.

Agrega el atributo autoplay a la etiqueta de apertura video para que el video se reproduzca automáticamente. Para interactuar con el ejemplo, necesitarás habilitar el editor interactivo.

**Nota:** El atributo width se está usando aquí para hacer que el video sea más pequeño y se ajuste mejor en la ventana de vista previa. Aprenderás más sobre el atributo width en lecciones futuras.

`<video`

  `src="https://archive.org/download/BigBuckBunny_124/Content/big_buck_bunny_720p_surround.mp4"`

  `loop`

  `controls`

  `muted`

  `width="400"`

`></video>`

## Mostrar una imagen de vista previa con el atributo poster

Para el atributo src, o atributo fuente, estamos usando un video llamado "Big Buck Bunny" de archive.org. Si quieres mostrar una imagen mientras el video se descarga, puedes usar el atributo poster. Este atributo no está disponible para elementos audio y es exclusivo del elemento video. Aquí tienes un ejemplo de cómo usar el atributo poster con contenido proporcionado por peach.blender.org.

`<video`

  `src="https://archive.org/download/BigBuckBunny_124/Content/big_buck_bunny_720p_surround.mp4"`

  `loop`

  `controls`

  `muted`

  `poster="https://peach.blender.org/wp-content/uploads/title_anouncement.jpg?x11217"`

  `width="400"`

`></video>`

## Soporte para múltiples formatos de video

También puedes usar el elemento source dentro de un elemento video, tal como hiciste con el elemento audio. Esto te permite proporcionar el mismo video en múltiples formatos, y el navegador elegirá el primero que pueda reproducir.

`<video`

  `controls`

  `width="400"`

  `poster="https://peach.blender.org/wp-content/uploads/title_anouncement.jpg?x11217"`

`>`

  `<source`

    `src="https://archive.org/download/BigBuckBunny_124/Content/big_buck_bunny_720p_surround.mp4"`

    `type="video/mp4"`

  ``/>``

  `<source`

    `src="https://archive.org/download/BigBuckBunny_124/Content/big_buck_bunny_720p_surround.webm"`

    `type="video/webm"`

  `/>`

 `Your browser does not support the video tag.`

`</video>`





# ¿Cuáles son formas comunes de optimizar los activos de medios?

Hay tres cosas que considerar al usar medios, como imágenes, en tus páginas web: el tamaño, el formato y la compresión.

Hablemos primero del tamaño de tus imágenes. Cuando construyes un sitio web, a menudo das estilo a las imágenes para que se muestren en un tamaño específico. Por ejemplo, podrías tener una imagen que se muestre con una resolución de 640x480. 640 representa el ancho mientras que 480 representa la altura en píxeles. Al preparar tu imagen, quieres escalarla a un tamaño de 640x480 para que coincida con ese estilo. Si sirves una imagen que es 1920x1080 pero la estás estilizando para que sea mucho más pequeña, estás obligando a tus usuarios a descargar datos innecesarios. Una resolución menor resulta en un tamaño de archivo más pequeño.

Lo siguiente a considerar es el formato de archivo. Dos de los formatos de archivo más comunes son PNG y JPG, pero ya no son los formatos más ideales para servir imágenes. A menos que necesites soporte para navegadores antiguos, deberías considerar usar un formato más optimizado, como WEBP o AVIF.

Finalmente, puedes ejecutar algoritmos de compresión en tus imágenes para reducir el tamaño del archivo. Herramientas como pngcrush funcionan bien para formatos sin pérdida como PNG, que pueden comprimirse sin ninguna pérdida de calidad ya que los datos originales pueden reconstruirse perfectamente. Sin embargo, no todos los formatos son sin pérdida. JPG, por ejemplo, usa compresión con pérdida: cada vez que un JPG se vuelve a guardar o re-comprimir, algunos datos de la imagen se descartan permanentemente, lo que resulta en una calidad degradada. Debes tener todo esto en cuenta al seleccionar y preparar imágenes para tus páginas web.




# ¿Cuáles son los diferentes tipos de licencias de imágenes y cómo funcionan?

Las imágenes se consideran propiedad intelectual. Esto significa que están protegidas por regulaciones de derechos de autor, que la mayoría de las veces pertenecen al creador. Por defecto, las imágenes se publican como todos los derechos reservados. El creador, o a veces el editor, posee todos los derechos de autor de la imagen.

Esto significa que no puedes utilizarlas en tu página web a menos que hagas una de tres cosas: obtener permiso por escrito del titular de los derechos de autor, comprar una licencia del titular de los derechos de autor, o incorporar la imagen de manera que se clasifique como uso legítimo.

Ese tercer punto es un poco complicado. El uso legítimo requiere que tu uso de la imagen sea tanto limitado como transformador. Algunos ejemplos de uso legítimo serían comentar o revisar el arte o crear una parodia de la imagen.

Algunas imágenes pueden estar bajo una licencia permisiva, como una licencia Creative Commons, o la licencia BSD que usa freeCodeCamp. Estas imágenes están disponibles para su uso en tu sitio web, pero deberás leer la licencia para comprender las reglas que debes seguir al usar estas imágenes. Por ejemplo, podrías estar obligado a hacer que tu sitio web sea de código abierto, o no se te permitiría modificar la imagen de ninguna manera.

Finalmente, algunas imágenes pueden estar liberadas al dominio público. Una imagen en el dominio público no tiene derechos de autor y es libre de ser usada sin restricciones. Las imágenes específicamente licenciadas bajo la licencia Creative Commons 0 se consideran de dominio público.

La mayoría de los motores de búsqueda te permitirán filtrar los resultados de imágenes por licencia. También existen sitios como Pixabay y Unsplash, que ofrecen imágenes de libre uso. Siempre ten en cuenta los derechos de autor y la licencia cuando uses una imagen en tu sitio web.






# ¿Qué son los SVG y cuándo deberías usarlos?

Primero, necesitas entender cómo funcionan las imágenes. Los formatos de imagen comunes como PNG y JPG están clasificados como formatos rasterizados. Esto básicamente significa que se basan en píxeles, con los datos rastreando el valor de color en cada píxel.

Una gran desventaja de las imágenes de base rasterizada es que no se amplían bien. Si alguna vez has intentado hacer que un PNG sea más grande, es posible que hayas visto que se pixelaba o desenfocaba.

Un SVG es un tipo diferente de imagen. SVG significa gráfico vectorial escalable. Un gráfico vectorial rastrea datos basados en trazos y ecuaciones para trazar puntos, líneas y curvas. Lo que esto realmente significa es que un gráfico vectorial, como un SVG, se puede escalar a cualquier tamaño sin afectar la calidad.

Los SVG tienen específicamente el beneficio adicional de almacenar datos en XML. Esto significa que puedes usarlos directamente en el código como HTML crudo con el elemento svg. También significa que puedes cambiar el color de la imagen programáticamente.

Para cambiar la carita sonriente a rojo, activa el editor interactivo y cambia fill="yellow" a fill="red".

`<svg width="100" height="100" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">`

  `<circle cx="50" cy="50" r="45" stroke="black" stroke-width="4" fill="yellow" />`

  `<circle cx="35" cy="40" r="5" fill="black" />`

  `<circle cx="65" cy="40" r="5" fill="black" />`

  `<path d="M35 65 Q50 80 65 65" stroke="black" stroke-width="4" fill="transparent" />`

`</svg>`

Aquí están los elementos básicos para el ejemplo:

El elemento svg es el contenedor de todo el dibujo. Establece el espacio donde aparecen todas las formas. Todo lo que quieras dibujar con SVG, como círculos, líneas o caminos, va dentro del elemento svg.
El elemento circle se usa para crear la cara y los ojos. Un círculo grande forma la cara amarilla, y dos círculos más pequeños hacen los ojos.
El elemento path se usa para dibujar la sonrisa. Crea una línea curva para la boca.
Cada elemento SVG tiene atributos que controlan su apariencia y posición dentro del área de dibujo.
Aquí tienes algunos ejemplos más. Para cambiar el color de cualquiera de los ejemplos, actualiza el valor del atributo fill a cualquier color nombrado como red, green, blue, yellow, etc.

`<!-- Star Icon -->`

`<svg width="50" height="50" viewBox="0 0 24 24" fill="gold" xmlns="http://www.w3.org/2000/svg">`

  `<path d="M12 2L14.9 8.6L22 9.3L17 14.1L18.3 21.2L12 17.8L5.7 21.2L7 14.1L2 9.3L9.1 8.6L12 2Z"/>`

`</svg>`

`<!-- Heart Icon -->`

`<svg width="50" height="50" viewBox="0 0 24 24" fill="crimson" xmlns="http://www.w3.org/2000/svg">`

  `<path d="M12 21.35L10.55 20.03C5.4 15.36 2 12.28 2 8.5C2 6 4 4 6.5 4C8 4 9.5 4.8 10.5 6.09C11.5 4.8 13 4 14.5 4C17 4 19 6 19 8.5C19 12.28 15.6 15.36 10.45 20.04L12 21.35Z"/>`

`</svg>`

`<!-- Checkmark Icon -->`

`<svg width="50" height="50" viewBox="0 0 24 24" fill="green" xmlns="http://www.w3.org/2000/svg">`

  `<path d="M20.29 5.71L9 17L3.71 11.71L5.12 10.29L9 14.17L18.88 4.29L20.29 5.71Z"/>`

`</svg>`

¿Entonces cuándo querrías usar un SVG? Un gran caso de uso es para íconos. Si quieres crear viñetas personalizadas o agregar íconos a tus enlaces para representar plataformas de redes sociales, usar SVG es la mejor opción. Una de las bibliotecas de íconos más populares, Font Awesome, usa imágenes SVG para sus íconos. Los SVG también son ideales para logotipos de páginas web porque se escalan perfectamente. Te permiten adaptar tu diseño a cualquier diseño responsivo que necesites. La próxima vez que tengas un SVG localmente, trata de abrirlo con un editor de texto y juega con el código.




# ¿Qué son los Elementos Reemplazados y cuáles son algunos ejemplos?

Un elemento reemplazado es un elemento cuyo contenido está determinado por un recurso externo en lugar de por CSS mismo. CSS, o hojas de estilo en cascada, se usa para agregar estilos a una página web. Ejemplos comunes de elementos reemplazados incluyen los elementos image, iframe y video.

Con los elementos reemplazados, puedes controlar la posición o el diseño de un elemento. Pero tu CSS no puede modificar directamente el contenido de ese elemento. Esto puede explicarse mejor con algunos ejemplos. Considera el elemento image, que incrusta una imagen en tu página web:

`<img src="example-img-url" alt="Descriptive text goes here">`

El elemento en sí es reemplazado por el objeto externo: la imagen. Tu CSS puede controlar aspectos como la posición de la imagen o aplicar un filtro, pero no puedes modificar realmente la imagen. Un ejemplo más completo podría ser el elemento iframe, que incrusta un sitio externo en tu página web.

Aquí tienes un ejemplo de uso del elemento iframe para un video popular de YouTube en el canal de freeCodeCamp. Si quieres ver diferentes videos en la ventana de vista previa, cambia el valor del atributo src por un video de tu elección. Para ver las vistas previas, necesitarás habilitar el editor interactivo.

**NOTA:** No te preocupes por los atributos adicionales mencionados en el ejemplo interactivo como referrerpolicy y allowfullscreen. Aprenderás más sobre cómo trabajar con elementos iframe en un taller futuro.

`<iframe width="400" height="200" src="https://www.youtube.com/embed/u43gJJrVa1I?si=BoDW_puFsy8OEr_Z" title="Professional Cloud Architect Certification Course – Pass the Exam! (YouTube video)" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>`

Otros ejemplos comunes de usar el elemento iframe serían para insertar mapas en la página. Aquí tienes un ejemplo de un mapa insertado.

Activa el editor interactivo y prueba a jugar con el mapa mismo haciendo zoom in/out.

`<iframe`

  `title="Map of the Royal Observatory, Greenwich, London"`

  `width="300"`

  `height="200"`

  `src="https://www.openstreetmap.org/export/embed.html?`

`bbox=-0.004017949104309083%2C51.47612752641776%2C0.00030577182769775396%2C51.478569861898606&amp;layer=mapnik">`

`</iframe>`

El elemento en sí es reemplazado por el objeto externo: el sitio. Su CSS puede cambiar la posición del sitio incrustado, pero no puede modificar el contenido del sitio. Para profundizar un poco más, si el sitio incrustado tiene un elemento h1, su CSS no podría estilizar ese elemento h1. No puede cambiar el tamaño, el color de la fuente, etc.

Hay otros elementos reemplazados, como video y embed. Y algunos elementos se comportan como elementos reemplazados en circunstancias específicas. Aquí hay un ejemplo de un elemento input con el atributo type configurado en image:

`<input type="image" alt="Descriptive text goes here" src="example-img-url">`

Este tipo de input se considera un elemento reemplazado, pero otros tipos de input como text o email no son elementos reemplazados.




# ¿Cómo se incrustan vídeos en su página usando el elemento iframe?

En una lección anterior, se te presentó por primera vez el elemento iframe. En esta lección, aprenderás más sobre cómo trabajar con el elemento iframe. Este elemento representa un marco en línea. Es un elemento en línea que se usa para incrustar otro contenido HTML directamente dentro de la página HTML. Ese contenido HTML podría ser un video, un mapa, otro elemento HTML o incluso otras páginas web.

Aquí tienes un ejemplo de cómo insertar un curso popular de freeCodeCamp desde YouTube. Para ver un video diferente, activa el editor interactivo y cambia el valor de src por un video de tu elección.

`<iframe`

  `width="400"`

  `height="400"`

  `src="https://www.youtube.com/embed/PkZNo7MFNFg?si=-UBVIUNM3csdeiWF"`

  `title="Learn JavaScript - Full Course for Beginners (YouTube video)"`

  `allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"`

  `referrerpolicy="strict-origin-when-cross-origin"`

  `allowfullscreen`

`></iframe>`

El atributo src especifica la URL de la página que desea incrustar. El atributo width especifica el ancho del iframe. El atributo height especifica la altura del iframe. El atributo allowfullscreen permite al usuario mostrar el iframe en modo de pantalla completa. También es una buena práctica especificar un atributo title para el iframe, ya que es importante para la accesibilidad.

El atributo allow, por otro lado, te permite definir qué puede o no puede hacer un iframe. Esto se llama una lista de permisos. En el ejemplo anterior, agregar clipboard-write permite que la página incrustada escriba elementos en tu portapapeles. Los elementos en una lista de permisos pueden separarse por punto y coma o espacios, y ambos pueden usarse juntos.

Tenga en cuenta que el video puede provenir de cualquier lugar. No tiene que provenir de servicios de video como YouTube y Vimeo.

No olvides que también puedes insertar un mapa, otra página web o HTML directo dentro del elemento iframe. Aquí tienes un ejemplo de un mapa insertado.

Intenta interactuar con el mapa haciendo zoom dentro y fuera.

`<h1>A Map from Openstreetmap.org Embedded with the iframe Element</h1>`

`<iframe`

  `width="425"`

  `height="350"`

 `src="https://www.openstreetmap.org/export/embed.html?`

`bbox=3.006134033203125%2C6.150112578753815%2C3.6357879638671875%2C6.749850810550778&amp;layer=mapnik"`

  `title="Map of Lagos area, Nigeria"`

  `style="border: 1px solid black"`

`>`

`</iframe>`

`<br />`

`<small>`

  `<a href="https://www.openstreetmap.org/#map=11/6.4501/3.3210">`

    `View Larger Map`

  `</a>`

`</small>`

Si quieres incrustar HTML directo dentro del elemento iframe, tienes que usar el atributo srcdoc en lugar de src.





# Conceptos Básicos de HTML

**Rol de HTML:** HTML representa el contenido y la estructura de la página web.
**Elementos HTML:** Los elementos son los bloques de construcción de un documento HTML. Representan títulos, párrafos, enlaces, imágenes y más. La mayoría de los elementos HTML consisten en una etiqueta de apertura (<elementName>) y una etiqueta de cierre (</elementName>).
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

**Elementos img:** El elemento img se utiliza para agregar imágenes a la página web. El atributo src se utiliza para especificar la ubicación de esa imagen. Para los elementos de imagen, es una buena práctica incluir otro atributo llamado el atributo alt. Aquí hay un ejemplo de un elemento img con los atributos src y alt:

`<img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/lasagna.jpg" alt="A slice of lasagna on a plate.">`

**Elemento body:** Este elemento se utiliza para representar el contenido del documento HTML.

`<body>`

  `<h1>CatPhotoApp</h1>`

  `<p>This is a paragraph element.</p>`

`</body>

`
**Elementos section:** Este elemento se utiliza para dividir el contenido en secciones más pequeñas.

`<section>`

  `<h2>About Me</h2>`

 ` <p>Hi, I am Jane Doe and I am a web developer.</p>`

`</section>`

**Elementos div:** Este elemento es un elemento HTML genérico que no tiene significado semántico. Se utiliza como un contenedor genérico para contener otros elementos HTML.

`<div>`

  `<h1>I am a heading</h1>`

  `<p>I am a paragraph</p>`

`</div>`

**Elementos de Anclaje (a):** Estos elementos se utilizan para aplicar enlaces a una página web. El atributo href se utiliza para especificar a dónde debe ir el enlace cuando el usuario hace clic en él.

`<a href="https://cdn.freecodecamp.org/curriculum/cat-photo-app/running-cats.jpg">cute cats</a>`

**Elementos de Lista Desordenada (ul) y Ordenada (ol):** Para crear una lista con viñetas de elementos, debe usar el elemento ul con uno o más elementos li anidados en su interior como este:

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

 ` <strong>Important:</strong> Before proceeding, make sure to wear your safety goggles.`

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

   ` No Copyright - <a href="https://www.freecodecamp.org">freeCodeCamp.org</a>`

  `</p>`

`</footer>`

**Elemento button:** Este elemento se usa para crear un botón clicable.

`<button>Click me</button>`

## Identificadores y Agrupación

**IDs:** Identificadores únicos de elementos para elementos HTML. Los nombres de id deben usarse solo una vez por documento HTML.

`<h1 id="title">Movie Review Page</h1>`

Los nombres de id no pueden tener espacios. Si tu nombre de id contiene varias palabras, puedes usar guiones o guiones bajos entre las palabras así:

`<div id="red-box"></div>`

**Clases:** Las clases se utilizan para agrupar elementos para estilo y comportamiento.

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

<!DOCTYPE html>

<html lang="en">

  <head>

    <meta charset="utf-8" />

    <title>freeCodeCamp</title>

    <link rel="stylesheet" href="./styles.css" />

  </head>

  <body>

    <!--Headings, paragraphs, images, etc. go inside here-->

  </body>

</html>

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

 ` content="Discover expert tips and techniques for gardening in small spaces, choosing the right plants, and maintaining a thriving garden."`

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

Elementos reemplazados: Un elemento reemplazado es un elemento cuyo contenido está determinado por un recurso externo en lugar de por el propio CSS. Un ejemplo sería un elemento iframe. iframe significa marco en línea. Es un elemento en línea usado para incrustar otro contenido HTML directamente dentro de la página HTML.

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

 ` controls`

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