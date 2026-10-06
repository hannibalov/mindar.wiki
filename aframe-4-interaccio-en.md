Paso anterior: [<<<Animar objectes](aframe-3-animacio#es)

<h1>Interactuar con objetos:</h1>

En este paso interactuaremos con el cubo creado en pasos previos. Encontraréis el código entero en el repositorio: https://gitlab.com/webxr/tutorial_a-frame_basic/blob/master/5_cursor.html

La interacción que practicaremos se basa en situar un puntero ante el punto de vista de forma que cuando exploremos la escena lo iremos superponiendo a los diferentes objetos. Si lo paramos sobre un objeto provocamos un evento de tipo mouseEnter de forma que si programamos el objeto para escucharlo podremos poner en marcha una acción, por ejemplo una animación.

Empezamos añadiendo a la escena un tag `<a-camera>` dentro del cual haremos visible un puntero con el tag `<a-cursor>`. Tal y como se ve en el ejemplo, definimos con codificación hexadecimal el color del puntero para que contraste con los colores del entorno y se vea bien.

```html
      <a-camera>
        <a-cursor color="#66ffff"></a-cursor>
      </a-camera>
```

A continuación, añadimos a nuestro cubo (recordad que ya tiene una animación de cambio de escala que se va repitiendo) una nueva animación con la propiedad `begin="mouseenter"` de forma que se ponga en marcha cuando detecte nuestro cursor. Esta animación actúa sobre la propiedad rotation y hace girar el cubo:

```html
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture">
        <a-animation attribute="scale" direction="alternate" dur="1000" repeat="indefinite" to="2.2 2.2 2.2"></a-animation>
        <a-animation attribute="rotation" begin="mouseenter" dur="300" to="360 45 45"></a-animation>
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
        <a-animation attribute="rotation" begin="mouseenter" dur="300" to="360 45 45"></a-animation>
      </a-box>
      <a-text value="Welcome!" color="#ff0000" position="-0.9 0.2 -3" scale="1.5 1.5 1.5"></a-text>    
      <a-camera>
        <a-cursor color="#66ffff"></a-cursor>
      </a-camera>
    </a-scene>
```

**Próximo paso:** [Importar objetos>>>](aframe-5-entitats#es)