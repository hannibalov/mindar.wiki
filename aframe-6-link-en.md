Paso anterior: [<<<Importar objetos](aframe-5-entitats#es)

<h1>Links:</h1>

En este paso incorporaremos un link a una escena contenida en otro archivo .html. Encontraréis el código entero en el repositorio: https://gitlab.com/webxr/tutorial_a-frame_basic/blob/master/7_link.html

Para posibilitar la navegación entre escenas, A-Frame proporciona el tag `<a-link>`, que actúa como un portal a través del cual podemos saltar a otro fichero html.

``

Este tag permite definir la url del fichero html de destino, la imagen que queremos usar y su posición, entre otros. Para usar una imagen hay que incorporar a la parte de `<a-assets>` un nuevo tag `<img>`.

El código de la escena quedaría así:

```html
   <a-scene environment="preset: yavapai">
      <a-assets>
        <img id="boxTexture" src="oxid.png">
        <img id="boxTexture2" src="toMonkey.png">
      </a-assets>    
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture">
        <a-animation attribute="scale" direction="alternate" dur="1000" repeat="indefinite" to="2.2 2.2 2.2"></a-animation>
        <a-animation attribute="rotation" begin="mouseenter" dur="300" to="360 45 45"></a-animation>
      </a-box>
      <a-link href="monkey03.html" title="go to monkey" image="#boxTexture2" peekMode="false" position="-2 2 -3"></a-link>    
      <a-camera>
        <a-cursor color="#66ffff"></a-cursor>
      </a-camera>
    </a-scene>
```

**Siguiente paso:** [Uso de iframe>>>](aframe-7-iframe#es)