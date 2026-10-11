Paso anterior: [<<<Importar objetos](aframe-5-entitats-es)

<h1>Links:</h1>

En este paso incorporaremos un link a una escena contenida en otro archivo .html. Encontraréis el código entero en el repositorio: https://github.com/hannibalov/mindar/blob/main/aframe/7_link.html

Para posibilitar la navegación entre escenas, A-Frame proporciona el tag `<a-link>`, que actúa como un portal a través del cual podemos saltar a otro fichero html.

`<a-link href="monkey03.html" title="go to monkey" image="#boxTexture2" peekMode="false" position="-2 2 -3"></a-link>`

Este tag permite definir la url del fichero html de destino, la imagen que queremos usar y su posición, entre otros. Para usar una imagen hay que incorporar a la parte de `<a-assets>` un nuevo tag `<img>`. En este ejemplo usamos la textura [oxid.png](https://github.com/hannibalov/mindar/blob/main/assets/oxid.png) para la caja y la imagen [toMonkey.png](https://github.com/hannibalov/mindar/blob/main/assets/toMonkey.png) para la vista previa del portal.

El código de la escena quedaría así:

```html
   <a-scene environment="preset: yavapai">
      <a-assets>
        <img id="boxTexture" src="oxid.png">
        <img id="boxTexture2" src="toMonkey.png">
      </a-assets>    
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture"
             animation__scale="property: scale; dir: alternate; dur: 1000; loop: true; to: 2.2 2.2 2.2"
             animation__mouseenter="property: rotation; startEvents: mouseenter; dur: 300; to: 360 45 45">
      </a-box>
      <a-link href="monkey03.html" title="go to monkey" image="#boxTexture2" peekMode="false" position="-2 2 -3"></a-link>    
      <a-camera>
        <a-cursor color="#66ffff"></a-cursor>
      </a-camera>
    </a-scene>
```

**Siguiente paso:** [Uso de iframe>>>](aframe-7-iframe-es)