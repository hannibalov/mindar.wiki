Pas anterior: [<<<Escena](aframe-1-escena-ca)

<h1>Incorporar recursos (assets):</h1>

En aquest segon pas crearem un recurs de textura i una forma primitiva on aplicar-lo. Trobareu el codi sencer al repositori: https://github.com/hannibalov/mindar/blob/main/aframe/3_assets.html
En aquest repositori també hi trobareu l'arxiu d'imatge d'exemple usat ([oxid.png](https://github.com/hannibalov/mindar/blob/main/assets/oxid.png)), tot i que podeu fer servir qualsevol imatge del vostre ordinador col·locant-la al vostre projecte o a la carpeta `assets/`.

Per incorporar nous recursos a l'escena, per exemple imatges per texturar objectes, usem el tag `<a-assets>` dins del tal tag `<a-scene>` de la forma següent:

```html
    <a-scene>
      <a-assets>
        <img id="boxTexture" src="oxid.png">
      </a-assets>     
    </a-scene>
```

En aquest cas el tag `<a-assets>` inclou un recurs d'imatge. Hem usat el tag `<img>` amb la propietat `id` (per proporcionar-li un nom que després podrem usar per cridar-lo, tal i com faríem amb un estil CSS, per exemple) i la propietat `src` on referenciem la url de l'arxiu d'imatge que volem usar.

A continuació podem afegir a l'escena un objecte, per exemple una primitiva en forma de cub, i cridar el recurs d'imatge des de l'objecte amb la propietat `src`. Noteu que, igual que en el cas de l'objecte de text que hem usat al pas 1, també podem usar propietats com posició, rotació o escala:

```html   
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture"></a-box>
```

El codi de l'escena quedaria així (en aquest exemple l'entorn 'arches' del pas 1 ha estat actualitzat a 'yapavai', un desert):

```html
    <a-scene environment="preset: yavapai">
      <a-assets>
        <img id="boxTexture" src="oxid.png">
      </a-assets>     
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture"></a-box>
      <a-text value="Welcome!" color="#ff0000" position="-0.9 0.2 -3" scale="1.5 1.5 1.5"></a-text>
    </a-scene>
```

**Proper pas:** [Animar objectes>>>](aframe-3-animacio-ca)

<hr>