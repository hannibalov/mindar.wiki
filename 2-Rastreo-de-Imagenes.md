# 2. Rastreo de Imágenes (Image Tracking)

El rastreo de imágenes nos permite hacer que un objeto 3D aparezca exactamente sobre una imagen del mundo real cuando la apuntamos con nuestra cámara (por ejemplo, el diseño de una tarjeta de visita, la portada de un libro o un póster).

## 2.1 Compilar la Imagen Objetivo

MindAR necesita procesar tu imagen de antemano para saber cómo reconocerla rápidamente. Para ello:

1. **Elige tu imagen**: Debe ser de buena calidad, tener alto contraste y detalles asimétricos (las imágenes lisas o con patrones muy repetitivos no funcionan bien).
2. Abre la herramienta oficial: [MindAR Target Compiler](https://hiukim.github.io/mind-ar-js-doc/tools/compile)
3. Arrastra tu imagen al recuadro para que la procese.
4. Una vez procesada (te mostrará el porcentaje de reconocimiento), haz clic en **Download**. Se descargará un archivo con extensión `.mind` (por ejemplo, `targets.mind`).

Crea una carpeta llamada `assets` dentro de tu proyecto y guarda este archivo allí.

## 2.2 Creando el archivo HTML básico

Crea un archivo llamado `index.html` en la raíz de tu proyecto e incluye el siguiente código:

```html
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <script src="https://aframe.io/releases/1.5.0/aframe.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/mind-ar@1.2.5/dist/mindar-image-aframe.prod.js"></script>
  </head>
  <body>
    <!-- Aquí configuramos la escena de A-Frame y le indicamos dónde está el archivo .mind -->
    <a-scene mindar-image="imageTargetSrc: ./assets/targets.mind;" color-space="sRGB" renderer="colorManagement: true, physicallyCorrectLights" vr-mode-ui="enabled: false" device-orientation-permission-ui="enabled: false">
      
      <a-camera position="0 0 0" look-controls="enabled: false"></a-camera>
      
      <!-- Esto define el objeto que aparecerá en la imagen -->
      <a-entity mindar-image-target="targetIndex: 0">
        <!-- Por ahora, un simple plano azul semitransparente -->
        <a-plane color="blue" opacity="0.5" position="0 0 0" height="0.5" width="1" rotation="0 0 0"></a-plane>
      </a-entity>
    </a-scene>
  </body>
</html>
```

Abre este archivo haciendo clic derecho y seleccionando **Open with Live Server**. Si usas tu cámara web y apuntas al póster o imagen que usaste, deberías ver un rectángulo azul encima de ella.

## 2.3 Añadiendo Modelos 3D

Para cargar un modelo 3D (formato `.gltf` o `.glb`) en lugar de un rectángulo plano, modificamos la escena para importar el modelo usando `<a-assets>` y mostrarlo con `<a-gltf-model>`.

*(Asegúrate de conseguir un modelo gratuito desde plataformas como Sketchfab, descárgalo en formato `.glb`, llámalo `modelo.glb` y ponlo en tu carpeta `assets/`)*

```html
    <a-scene mindar-image="imageTargetSrc: ./assets/targets.mind;">
      <!-- Cargamos los recursos en memoria -->
      <a-assets>
        <a-asset-item id="miModelo" src="./assets/modelo.glb"></a-asset-item>
      </a-assets>

      <a-camera position="0 0 0" look-controls="enabled: false"></a-camera>
      
      <!-- Asignamos el recurso cargado al marcador -->
      <a-entity mindar-image-target="targetIndex: 0">
        <a-gltf-model rotation="0 0 0" position="0 0 0" scale="0.1 0.1 0.1" src="#miModelo"></a-gltf-model>
      </a-entity>
    </a-scene>
```

Podrás usar los atributos `position="X Y Z"`, `scale="X Y Z"` (tamaño) y `rotation="X Y Z"` para ajustar la posición y el ángulo correctos de tu modelo.

---

➡️ **[Siguiente: 3. Rastreo Facial](3-Rastreo-Facial)**
⬅️ **[Anterior: 1. Preparación del Entorno](1-Preparacion-del-Entorno)**
