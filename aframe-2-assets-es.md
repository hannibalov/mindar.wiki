Paso anterior: [<<<Escena](aframe-1-escena-es)

<h1>Incorporar recursos (assets):</h1>

En este segundo paso crearemos un recurso de textura y una forma primitiva donde aplicarlo. Encontraréis el código entero en el repositorio: https://github.com/hannibalov/mindar/blob/main/aframe/3_assets.html
En dicho repositorio también encontraréis el archivo de imagen de ejemplo usado ([oxid.png](https://github.com/hannibalov/mindar/blob/main/assets/oxid.png)), aunque podéis usar cualquier imagen de vuestro ordenador colocándola en vuestro proyecto o en la carpeta `assets/`.

Para incorporar nuevos recursos a la escena, por ejemplo imágenes para texturar objetos, usamos el tag `<a-assets>` dentro del tal tag `<a-scene>` de la forma siguiente:

```html
    <a-scene>
      <a-assets>
        <img id="boxTexture" src="oxid.png">
      </a-assets>     
    </a-scene>
```

En este caso el tag `<a-assets>` incluye un recurso de imagen. Hemos usado el tag `<img>` con la propiedad `id` (para proporcionarle un nombre que después podremos usar para llamarlo, tal y cómo haríamos con un estilo CSS, por ejemplo) y la propiedad `src` donde referenciamos la url del archivo de imagen que queremos usar.

A continuación podemos añadir a la escena un objeto, por ejemplo una primitiva en forma de cubo, y llamar el recurso de imagen desde el objeto con la propiedad `src`. Igual que en el caso del objeto de texto que hemos usado al paso 1, también podemos usar propiedades como posición, rotación o escala:

```html
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture"></a-box>
```

El código de la escena quedaría así (en este ejemplo el entorno 'arches' del paso 1 ha sido actualizado a 'yapavai', un desierto):

```html
    <a-scene environment="preset: yavapai">
      <a-assets>
        <img id="boxTexture" src="oxid.png">
      </a-assets>     
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture"></a-box>
      <a-text value="Welcome!" color="#ff0000" position="-0.9 0.2 -3" scale="1.5 1.5 1.5"></a-text>
    </a-scene>
```


**Próximo paso:** [Animar objectos>>>](aframe-3-animacio-es)