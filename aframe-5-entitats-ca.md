Pas anterior: [<<<Interaccionar amb objectes](aframe-4-interaccio-ca)

<h1>Importar objectes:</h1>

En aquest pas incorporarem una geometria des d'un arxiu extern. Trobareu el codi sencer al repositori: https://github.com/hannibalov/mindar/blob/main/aframe/monkey03.html

Segurament voldrem incorporar a l'escena objectes més complexos que els que permeten les primitives, possiblement modelats per nosaltres mateixos o reaprofitats d'algun repositori. 

Podem modelar amb qualsevol programa de 3D sempre i quan exportem en un format compatible amb A-Frame. En aquest exemple hem usat una geometria generada amb el programa Blender. Al repositori trobareu l'arxiu en format d'edició .blend ([monkey03.blend](https://github.com/hannibalov/mindar/blob/main/assets/monkey03.blend)), però també la versió exportada a format .obj ([monkey03.obj](https://github.com/hannibalov/mindar/blob/main/assets/monkey03.obj)) i l'arxiu adjunt de dades amb extensió .mtl ([monkey03.mtl](https://github.com/hannibalov/mindar/blob/main/assets/monkey03.mtl)), que són els dos arxius que usarà A-Frame, a més de l'arxiu d'imatge per a les textures ([granit.jpg](https://github.com/hannibalov/mindar/blob/main/assets/granit.jpg)).

L'arxiu .obj conté la descripció de la geometria, mentre que l'arxiu .mtl conté una definició dels materials, inclosa la referència a l'arxiu d'imatge per a les textures que hem usat, en el nostre cas un jpg.

El codi de l'arxiu .mtl té aquest aspecte:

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

Comencem afegint dins de la part d'assets dos nous recursos, cadascun dins d'un tag `<a-asset-item>`. Un per la geometria (obj) i l'altre pel material (mtl):

```html
        <a-asset-item id="objecte" src="monkey03.obj"></a-asset-item>
        <a-asset-item id="objecte-mtl" src="monkey03.mtl"></a-asset-item>
```

Després, a l'arrel de l'escena incorporem un tag `<a-entity>` que inclou les crides als assets i una animació (ens ajudarà a veure millor la geometria i la textura):

```html
      <a-entity obj-model="obj: #objecte; mtl: #objecte-mtl"
	  	material="color: red; opacity: 1.0"
	  	position="-3 2 -5"
	  	rotation="0 0 0"
        animation="property: rotation; dir: alternate; dur: 5000; loop: true; to: 360 360 360">
      </a-entity>
```
El codi de l'escena quedaria així:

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

**Proper pas:**
 [Links>>>](aframe-6-link-ca)

<hr>