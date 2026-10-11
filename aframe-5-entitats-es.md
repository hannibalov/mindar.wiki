Paso anterior: [<<<Interaccionar con objetos](aframe-4-interaccio-es)

<h1>Importar objectos:</h1>

En este paso incorporaremos una geometría desde un archivo externo. Encontraréis el código entero en el repositorio: https://github.com/hannibalov/mindar/blob/main/aframe/monkey03.html

Seguramente desearemos incorporar a la escena objetos más complejos que los que permiten las primitivas, posiblemente que hemos modelado o que proceden de algún repositorio.

Podemos modelar con cualquier programa de 3D siempre y cuando exportamos en un formato compatible con A-Frame. En este ejemplo hemos usado una geometría generada con el programa Blender. En el repositorio encontraréis el archivo en formato de edición .blend ([monkey03.blend](https://github.com/hannibalov/mindar/blob/main/assets/monkey03.blend)), pero también la versión exportada a formato .obj ([monkey03.obj](https://github.com/hannibalov/mindar/blob/main/assets/monkey03.obj)) y el archivo adjunto de datos con extensión .mtl ([monkey03.mtl](https://github.com/hannibalov/mindar/blob/main/assets/monkey03.mtl)), que son los dos archivos que usará A-Frame, además del archivo de imagen para las texturas ([granit.jpg](https://github.com/hannibalov/mindar/blob/main/assets/granit.jpg)).

El archivo .obj contiene la descripción de la geometría, mientras que el archivo .mtl contiene una definición de los materiales, incluida la referencia al archivo de imagen para las texturas que hemos usado, en nuestro caso un jpg.

El código del archivo .mtl tiene este aspecto:

```
# Blender MTL File: 'monkey03.blend'
# Material Count: 1

newmtl Material.001
Ns 96.078431
Ka 1.000000 1.000000 1.000000
Kd 0.640000 0.640000 0.640000
Ks 0.000000 0.000000 0.000000
Ke 0.000000 0.000000 0.000000
Ni 1.000000
d 1.000000
illum 1
map_Kd granit.jpg
```

Empezamos añadiendo dentro de la parte de assets dos nuevos recursos, cada uno dentro de un tag `<a-asset-item>`. Uno para la geometría (obj) y el otro para el material (mtl):

```html
        <a-asset-item id="objecte" src="monkey03.obj"></a-asset-item>
        <a-asset-item id="objecte-mtl" src="monkey03.mtl"></a-asset-item>
```

Después, en la raíz de la escena incorporamos un tag `<a-entity>` que incluye las llamadas a los assets y una animación (nos ayudará a ver mejor la geometría y la textura):

```html
      <a-entity obj-model="obj: #objecte; mtl: #objecte-mtl"
	  	material="color: red; opacity: 1.0"
	  	position="-3 2 -5"
	  	rotation="0 0 0"
        animation="property: rotation; dir: alternate; dur: 5000; loop: true; to: 360 360 360">
      </a-entity>
```

El código de la escena quedaría así:

```html
   <a-scene environment="preset: forest">
      <a-assets>
        <img id="boxTexture" src="oxid.png">
        <a-asset-item id="objecte" src="monkey03.obj"></a-asset-item>
        <a-asset-item id="objecte-mtl" src="monkey03.mtl"></a-asset-item>
      </a-assets>     
      <a-box position="3 3 -10" rotation="0 45 45" scale="2 2 2" src="#boxTexture"
             animation__scale="property: scale; dir: alternate; dur: 1000; loop: true; to: 2.2 2.2 2.2"
             animation__mouseenter="property: rotation; startEvents: mouseenter; dur: 300; to: 360 45 45">
      </a-box>
      <a-entity obj-model="obj: #objecte; mtl: #objecte-mtl"
	  	material="color: red; opacity: 1.0"
	  	position="-3 2 -5"
	  	rotation="0 0 0"
        animation="property: rotation; dir: alternate; dur: 5000; loop: true; to: 360 360 360">
      </a-entity>
      <a-text value="Welcome!" color="#ff0000" position="-0.9 0.2 -3" scale="1.5 1.5 1.5"></a-text>      
      <a-camera>
        <a-cursor color="#66ffff"></a-cursor>
      </a-camera>
    </a-scene>
```

**Próximo paso:**
[Links>>>](aframe-6-link-es)