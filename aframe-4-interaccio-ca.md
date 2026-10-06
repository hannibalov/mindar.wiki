Pas anterior: [<<<Animar objectes](aframe-3-animacio)

<h1>Interactuar amb objectes:</h1>

En aquest pas interactuarem el cub creat en passos previs. Trobareu el codi sencer al repositori: https://gitlab.com/webXR/Tutorial_A-Frame_basic/blob/master/5_cursor.html

La interacció que practicarem es basa en situar un punter davant del punt de vista de manera que quan explorem l'escena l'anem superposant als diferents objectes. Si l'aturem sobre un objecte provoquem un esdeveniment de tipus mouseEnter de manera que si programem l' objecte per escoltar-lo podrem engegar una acció, per exemple una animació.  

Comencem afegint a l'escena un tag `<a-camera>` dins del qual fem visible un punter amb el tag `<a-cursor>`. Com es veu a l'exemple concretem amb codificació hexadecimal el color del punter perquè contrasti amb els colors de l'entorn i es vegi bé. 

```html
      <a-camera>
        <a-cursor color="#66ffff"></a-cursor>
      </a-camera>
```

A continuació, afegim al nostre cub (que recordem que ja té una animació de canvi d'escala que es va repetint) una nova animació amb la propietat `begin="mouseenter"` de manera que engegui quan detecti el nostre cursor. Aquesta animació actua sobre la propietat rotation i fa giravoltar el cub:

```html
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture">
        <a-animation attribute="scale" direction="alternate" dur="1000" repeat="indefinite" to="2.2 2.2 2.2"></a-animation>
        <a-animation attribute="rotation" begin="mouseenter" dur="300" to="360 45 45"></a-animation>
      </a-box>
```
El codi sencer de l'escena quedaria així:

```html
    <a-scene environment="preset: yavapai">
      <a-assets>
        <img id="boxTexture" src="oxid.png">
      </a-assets>     
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture">
        <a-animation attribute="scale" direction="alternate" dur="1000" repeat="indefinite" to="2.2 2.2 2.2"></a-animation>
        <a-animation attribute="rotation" begin="mouseenter" dur="300" to="360 45 45"></a-animation>
      </a-box>
      <a-text value="Welcome!" color="#ff0000" position="-0.9 0.2 -3" scale="1.5 1.5 1.5"></a-text>    
      <a-camera>
        <a-cursor color="#66ffff"></a-cursor>
      </a-camera>
    </a-scene>
```

**Proper pas:** [Importar objectes>>>](aframe-5-entitats)

<hr>