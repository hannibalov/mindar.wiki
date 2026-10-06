Pas anterior: [<<<Incorporar recursos](aframe-2-assets)

<h1>Animar objectes:</h1>

En aquest pas animarem el cub creat abans. Trobareu el codi sencer al repositori: https://gitlab.com/webXR/Tutorial_A-Frame_basic/blob/master/4_animation.html

Incorporem dins del tag `<a-box>`, que ja hem usat al pas anterior, un nou tag anomenat `<a-animation>` on podem concretar quin tipus transformació volem efectuar (en aquest cas modificar l'escala) i definir altres paràmetres. En aquest cas estem definint una animació que fa créixer l'objecte des de l'escala inicial (podem veure al tag `<a-box>` que és 2 en cada eix) fins al valor 2.2 (`to="2.2 2.2 2.2"`), que un cop arriba al seu màxim es va alternant amb una animació de retorn al valor inicial (`direction="alternate"`), amb una durada de 1000 milisegons (`dur="1000"`) i que es repeteix infinitament (`repeat="infinite"`):

```html
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture">
        <a-animation attribute="scale" direction="alternate" dur="1000" repeat="indefinite" to="2.2 2.2 2.2"></a-animation>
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
      </a-box>
      <a-text value="Welcome!" color="#ff0000" position="-0.9 0.2 -3" scale="1.5 1.5 1.5"></a-text>
    </a-scene>
```


**Proper pas:** [Interaccionar amb objectes>>>](aframe-4-interaccio)

<hr>