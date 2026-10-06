Paso anterior: [<<<Incorporar recursos](aframe-2-assets#es)

<h1>Animar objetos:</h1>

En este paso animaremos el cubo creado antes. Encontraréis el código entero en el repositorio: https://gitlab.com/webxr/tutorial_a-frame_basic/blob/master/4_animation.html

Incorporamos dentro del tag `<a-box>`, que ya hemos usado al paso anterior, un nuevo tag denominado `<a-animation>` donde podemos concretar qué tipo transformación queremos efectuar (en este caso modificar la escala) y definir otros parámetros. En este caso estamos definiendo una animación que hace crecer el objeto desde la escala inicial (podemos ver en el tag `<a-box>` que es 2 en cada eje) hasta el valor 2.2 (`to="2.2 2.2 2.2"`), que una vez llega a su máximo se alterna con una animación de regreso al valor inicial (`direction="alternate"`), con una duración de 1000 milisegundos (`dur="1000"`) y que se repite infinitamente (`repeat="infinite"`):

```html
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture">
        <a-animation attribute="scale" direction="alternate" dur="1000" repeat="indefinite" to="2.2 2.2 2.2"></a-animation>
      </a-box>
```

El código entero de la escena quedaría así:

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


**Próximo paso:** [Interaccionar con objetos>>>](aframe-4-interaccio#es)