**[<<<Retorno al índice](https://gitlab.com/webXR/Tutorial_A-Frame_basic/wikis/home#es)**

<h1>Escena:</h1>

En este primer paso nos limitaremos a crear una escena, dotarla de un entorno predefinido y añadirle un texto. Encontraréis el código entero en el repositorio: https://gitlab.com/webxr/tutorial_a-frame_basic/blob/master/1_environment.html

Partimos de una estructura típica de documento HTML dividida en HEAD y BODY que podemos editar con cualquier editor de texto plano y que guardaremos como un documento nuevo con extensión .html:

```html
  <HTML>
    <HEAD></HEAD>
    <BODY></BODY>
  </HTML>
```

En la parte del HEAD debemos incluir una llamada a la librería A-FRAME:

```html
   <HEAD>
     <script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
   </HEAD>
```

Y, para disponer de un en torno 3D de forma inmediata y poder poner a prueba la visualización, también podemos añadir a la parte del HEAD una línea que cargue la librería de entornos predefinidos:

```html
   <HEAD>
     <script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
     <script src="https://unpkg.com/aframe-environment-component@1.5.0/dist/aframe-environment-component.min.js">  </script>
   </HEAD>
```

En la parte del BODY podemos añadir una escena así:

```html
   <BODY>
      <a-scene environment="preset: arches"></a-scene>
   </BODY>
```

Donde `environment="preset: arches"` incorpora a la escena un entorno predefinido llamado `arches`. Podemos probar con otros entornos: default, contact, egypt, checkerboard, forest, goaland, yavapai, goldmine, threetowers, poison, arches, tron, japan, dream, volcano, starry y osiris. Para saber más sobre 'environment' consultar: https://github.com/feiss/aframe-environment-component#parameters

Finalmente, para incorporar un elemento básico en la escena, como por ejemplo un texto con la expresión 'Welcome!', podemos añadir dentro del tag `<a-scene>` una línea más con el tag `<a-text>`como se ve aquí:

```html
   <BODY>
      <a-scene environment="preset: arches">
        <a-text value="Welcome!" color="#ff0000" position="-0.9 0.2 -3" scale="1.5 1.5 1.5"></a-text>
      </a-scene>
   </BODY>
```

Donde `value` permite incorporar el texto que deseamos y donde se puede ver como usamos los parámetros de color (definiendo el color rojo en codificación hexadecimal), la posición y la escala. Cambiando los valores de los parámetros podremos aprender como afectan a la visualización.


**Modos de visualización: desktop, móvil e inspector:**

Para comprobar el resultado solo hay que guardar el documento y cargarlo en el navegador web.
Cuando visualizamos A-Frame aparece el icono de unas gafas en la parte inferior derecha. Si estamos trabajando en un ordenador, este icono nos proporciona visión a pantalla completa, de la que podemos salir pulsando la tecla `ESC`. Si estamos trabajando con un dispositivo móvil, este icono proporciona el modo de pantalla partida para visión estereoscòpica destinada a un HMD.
Los navegadores como Firefox o Chrome también proporcionan un modo Inspector similar al que permite examinar el código de las páginas HTML, destinado a examinar las escenas 3D. Se activa pulsando las teclas `Ctrl Alt i`


**Próximo paso:**
[Recursos>>>](aframe-2-assets-en)