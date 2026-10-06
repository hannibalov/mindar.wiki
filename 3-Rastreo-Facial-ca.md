# 3. Rastreig Facial (Face Tracking)

El Face Tracking detecta el nostre rostre a través de la càmera frontal i ens permet afegir accessoris, màscares o efectes visuals fixats a diferents parts de la nostra cara de forma molt similar als filtres d'Instagram o Snapchat.

## 3.1 Plantilla bàsica de rastreig facial

A diferència del rastreig d'imatges, el rastreig facial utilitza un script de MindAR lleugerament diferent a la capçalera. Crea un nou arxiu HTML, per exemple `face.html`, amb aquest codi:

```html
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
    <!-- Atenció: aquí carreguem mindar-face-aframe -->
    <script src="https://cdn.jsdelivr.net/npm/mind-ar@1.2.5/dist/mindar-face-aframe.prod.js"></script>
  </head>
  <body>
    <!-- La propietat mindar-face inicialitza el seguiment facial -->
    <a-scene mindar-face embedded color-space="sRGB" renderer="colorManagement: true, physicallyCorrectLights" vr-mode-ui="enabled: false" device-orientation-permission-ui="enabled: false">
      <a-camera active="false" position="0 0 0"></a-camera>

      <!-- Aquest ancoratge rastreja l'entrecella (anchorIndex: 168) -->
      <a-entity mindar-face-target="anchorIndex: 168">
	      <a-sphere color="red" radius="0.1"></a-sphere>
      </a-entity>
    </a-scene>
  </body>
</html>
```

Si proves aquest codi, veuràs una petita esfera vermella ubicada exactament entre els teus ulls (que correspon a l'àncora número 168). A mesura que moguis el teu cap, l'esfera vermella et seguirà.

## 3.2 El Sistema d'Ancoratges (Anchors)

MindAR detecta automàticament 468 punts clau en un rostre humà mitjançant *MediaPipe*. Per col·locar elements virtuals en zones concretes, has d'indicar el punt exacte usant l'atribut `anchorIndex`.

Aquí tens alguns dels punts més utilitzats:
- **168:** Entrecella (ideal per a ulleres).
- **10:** Part superior del cap (ideal per a barrets o banyes).
- **1** o **14:** Punta del nas.
- **152:** Base de la barbeta.

Només necessites canviar l'`anchorIndex` de la teva `a-entity` i l'objecte intern seguirà la part que hagis seleccionat.

## 3.3 Col·locant Accessoris 3D

Igual que a les imatges, podem importar un model `.glb` (per exemple, unes ulleres 3D descarregades) i inserir-lo en l'ancoratge corresponent:

```html
<a-assets>
  <a-asset-item id="ulleres" src="./assets/gafas.glb"></a-asset-item>
</a-assets>

<a-entity mindar-face-target="anchorIndex: 168">
  <a-gltf-model src="#ulleres" rotation="0 0 0" position="0 -0.2 0" scale="0.05 0.05 0.05"></a-gltf-model>
</a-entity>
```

> **💡 Consell Important:** És totalment normal que el model 3D no encaixi a la perfecció a la primera. És possible que et quedin les ulleres flotant o molt amunt. Hauràs d'anar canviant els valors numèrics de `scale` per ajustar la mida i modificar la Y a `position` per pujar o baixar les ulleres, fins que trobis l'ajust ideal.

---

➡️ **[Següent: 4. Interactivitat i Animació](4-Interactividad-y-Animacion-ca)**
⬅️ **[Anterior: 2. Rastreig d'Imatges](2-Rastreo-de-Imagenes-ca)**
