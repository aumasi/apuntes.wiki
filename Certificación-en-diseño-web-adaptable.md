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
Lo que distingue una etiqueta de apertura de una de cierre es la barra diagonal _(/) _colocada inmediatamente después del corchete angular izquierdo en una etiqueta de cierre. Algunos elementos HTML no tienen etiqueta de cierre. Estos se conocen como elementos vacíos.

## Elementos vacíos

Aquí hay un ejemplo de un elemento de imagen que es un elemento vacío:

`<img>`

Observa que este elemento de imagen no tiene etiqueta de cierre y no tiene contenido. Los elementos vacíos no pueden tener contenido y solo tienen una etiqueta de inicio.

A veces verás elementos void que usan un _/_ antes del_ >_ así:

`<img />`
Aunque muchos formateadores de código como Prettier eligen incluir el _/_ en elementos void, la especificación de HTML indica que la presencia del_ / _"no marca la etiqueta de inicio como autocerrada sino que es innecesaria y no tiene ningún efecto".

En el desarrollo real, verás ambas formas, por lo que es importante estar familiarizado con las dos.

## Atributos de HTML
Si quieres mostrar una imagen, necesitarás incluir un par de atributos dentro de tu elemento de imagen. Un atributo es un valor especial que se usa para ajustar el comportamiento de un elemento HTML.

Aquí tienes un ejemplo de un elemento de imagen con un atributo src. Actualiza el valor del atributo _src_ a _"https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg"_ y verás que la imagen cambia a dos gatos durmiendo pacíficamente.

`<img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/running-cats.jpg" />`

El atributo src se utiliza para especificar la ubicación de esa imagen. Para los elementos de imagen, es una buena práctica incluir otro atributo llamado el atributo alt. El atributo alt se utiliza para proporcionar un texto descriptivo breve para las imágenes.

Aquí tienes un ejemplo de un elemento de imagen con los atributos _src_ y_ alt._ Intenta romper la imagen actualizando el valor de src a "https://.freecodecamp.org/curriculum/cat-photo-app/cats.jpg". Verás que la imagen desaparece y solo se muestra el texto de alt.

`<img src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg" alt="Two tabby kittens sleeping together on a couch." />`
## El rol de HTML junto con CSS y JavaScript

Entonces, te podrías preguntar si HTML por sí solo es suficiente para construir un sitio web. Bueno, la respuesta es: depende. Si estás construyendo un pequeño proyecto de práctica que solo muestra texto e imágenes, HTML por sí solo podría ser suficiente. Sin embargo, si estás creando un sitio web profesional moderno, necesitarás tener HTML, CSS y JavaScript.

HTML es para el contenido y la estructura. CSS es para el estilo. JavaScript es para agregar interactividad a tus páginas web. Una buena analogía para esto es comparar HTML, CSS y JavaScript con un edificio completo.

HTML representa los bloques, el concreto y el hierro que forman las paredes. Es la base que hace que el edificio sea fuerte. CSS representa el diseño interior y exterior que hace que el edificio se vea hermoso. JavaScript representa el sistema eléctrico y de agua que asegura el acceso ininterrumpido a agua y electricidad.