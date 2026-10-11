# 2. Rastreo Facial (Face Tracking)

El Face Tracking detecta nuestro rostro a través de la cámara frontal y nos permite añadir accesorios, máscaras, o efectos visuales fijados a distintas partes de nuestra cara de forma muy similar a los filtros de Instagram o Snapchat.

## 3.1 Plantilla básica de rastreo facial

A diferencia del rastreo de imágenes, el rastreo facial utiliza un script de MindAR ligeramente diferente en la cabecera. Crea un nuevo archivo HTML, por ejemplo `face.html`, con este código:

```html
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <script src="https://aframe.io/releases/1.5.0/aframe.min.js"></script>
    <!-- Ojo: aquí cargamos mindar-face-aframe -->
    <script src="https://cdn.jsdelivr.net/npm/mind-ar@1.2.5/dist/mindar-face-aframe.prod.js"></script>
  </head>
  <body>
    <!-- La propiedad mindar-face inicializa el seguimiento facial -->
    <a-scene mindar-face embedded color-space="sRGB" renderer="colorManagement: true, physicallyCorrectLights" vr-mode-ui="enabled: false" device-orientation-permission-ui="enabled: false">
      <a-camera active="false" position="0 0 0"></a-camera>

      <!-- Este anclaje rastrea el entrecejo (anchorIndex: 168) -->
      <a-entity mindar-face-target="anchorIndex: 168">
	      <a-sphere color="red" radius="0.1"></a-sphere>
      </a-entity>
    </a-scene>
  </body>
</html>
```

Si pruebas este código, verás una pequeña esfera roja ubicada exactamente entre tus ojos (que corresponde al ancla número 168). A medida que muevas tu cabeza, la esfera roja te seguirá.

## 3.2 El Sistema de Anclajes (Anchors)

MindAR detecta automáticamente 468 puntos clave en un rostro humano mediante *MediaPipe*. Para colocar elementos virtuales en zonas concretas, debes indicar el punto exacto usando el atributo `anchorIndex`.

Aquí tienes algunos de los puntos más utilizados:
- **168:** Entrecejo (ideal para gafas).
- **10:** Parte superior de la cabeza (ideal para sombreros o cuernos).
- **1** o **14:** Punta de la nariz.
- **152:** Base de la barbilla.

Solo necesitas cambiar el `anchorIndex` de tu `a-entity` y el objeto interno seguirá la parte que hayas seleccionado.

## 3.3 Colocando Accesorios 3D

Al igual que en las imágenes, podemos importar un modelo `.glb` (por ejemplo, unas gafas 3D descargadas) e insertarlo en el anclaje correspondiente:

```html
<a-assets>
  <a-asset-item id="gafas" src="./assets/gafas.glb"></a-asset-item>
</a-assets>

<a-entity mindar-face-target="anchorIndex: 168">
  <a-gltf-model src="#gafas" rotation="0 0 0" position="0 -0.2 0" scale="0.05 0.05 0.05"></a-gltf-model>
</a-entity>
```

> **💡 Consejo Importante:** Es totalmente normal que el modelo 3D no encaje a la perfección a la primera. Es posible que te queden las gafas flotando o muy arriba. Deberás ir cambiando los valores numéricos de `scale` para ajustar el tamaño y modificar la Y en `position` para subir o bajar las gafas, hasta que encuentres el ajuste ideal.

---

➡️ **[Siguiente: 3. Interactividad y Animación](3-Interactividad-y-Animacion-es)**
⬅️ **[Anterior: 1. Rastreo de Imágenes](1-Rastreo-de-Imagenes-es)**
