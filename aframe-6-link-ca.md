Pas anterior: [<<<Importar objectes](aframe-5-entitats-ca)

<h1>Links:</h1>

En aquest pas incorporarem un link a una escena continguda en un altre arxiu .html. Trobareu el codi sencer al repositori: https://github.com/hannibalov/mindar/blob/main/aframe/7_link.html

Per possibilitar la navegació entre escenes, A-Frame proporciona el tag `<a-link>`, que actua com una mena de portal a través del qual podem saltar a un altre fitxer html. 

`<a-link href="monkey03.html" title="go to monkey" image="#boxTexture2" peekMode="false" position="-2 2 -3"></a-link>`

Aquest tag permet definir la url del fitxer html de destí, la imatge que volem usar i la seva posició, entre d'altres. Per usar una imatge cal incorporar a la part d' `<a-assets>` un nou tag `<img>`. En aquest exemple fem servir la textura [oxid.png](https://github.com/hannibalov/mindar/blob/main/assets/oxid.png) per a la caixa i la imatge [toMonkey.png](https://github.com/hannibalov/mindar/blob/main/assets/toMonkey.png) per a la vista prèvia del portal.

El codi de l'escena quedaria així:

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

**Següent pas:** [Ús d'iframe>>>](aframe-7-iframe-ca)

<hr>