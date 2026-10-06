# 2. Rastreo de Imágenes y Selección del Target

Dado que ya conoces A-Frame, la parte del código web para el rastreo de imágenes te resultará muy sencilla. Sin embargo, el **mayor desafío** en cualquier proyecto de Image Tracking no es el código, sino **elegir la imagen correcta** (el *Target*).

Si la imagen física no es buena, el modelo 3D temblará, desaparecerá rápidamente o ni siquiera llegará a mostrarse.

## 2.1 ¿Qué hace que una imagen sea buena para AR?

MindAR, al igual que otros motores de visión por computador, no "ve" la imagen como los humanos. En su lugar, la pasa a escala de grises y extrae **Puntos de Característica (Feature Points)**. Un punto de característica es típicamente un cambio brusco de contraste, como una esquina o un borde afilado.

Basándonos en la guía oficial de MindAR, aquí tienes las 4 reglas de oro:

### 1. Alto número de esquinas y bordes definidos
El algoritmo busca "esquinas" (píxeles que tienen cambios bruscos de intensidad en múltiples direcciones). 
* ❌ **Mal:** Círculos perfectos, líneas rectas simples o logotipos minimalistas.
* ✅ **Bien:** Imágenes detalladas, paisajes urbanos, mucho texto o ilustraciones complejas.

### 2. Evitar degradados y colores sólidos
Como MindAR descarta el color y busca contraste, los degradados suaves o los grandes fondos de un solo color se consideran áreas "vacías" para el algoritmo.
* ❌ **Mal:** Un cielo azul gigante o un degradado suave de rojo a amarillo.
* ✅ **Bien:** Imágenes con texturas rugosas, patrones caóticos o alto contraste en blanco y negro.

### 3. Evitar patrones repetitivos
Si tu imagen tiene un patrón que se repite (como un tablero de ajedrez o una pared de ladrillos), el algoritmo extraerá muchos puntos de característica, **pero se confundirá**. Al haber muchos puntos idénticos, no sabrá exactamente a qué parte de la imagen está apuntando la cámara.
* ❌ **Mal:** Tableros de ajedrez, lunares, fachadas de edificios uniformes.
* ✅ **Bien:** Imágenes asimétricas y únicas en cada uno de sus cuadrantes.

### 4. Distribución uniforme
Tus puntos de característica deben estar repartidos por toda la imagen. Si tienes un lienzo blanco con un logotipo muy detallado solo en la esquina inferior izquierda, el rastreo se perderá fácilmente si la cámara no enfoca exactamente esa esquina.

---

## 2.2 Compilar la Imagen (Target Compiler)

Una vez elegida tu imagen:
1. Ve a la herramienta oficial: [MindAR Target Compiler](https://hiukim.github.io/mind-ar-js-doc/tools/compile)
2. Sube tu imagen. La herramienta la procesará y **te mostrará los puntos de característica que ha detectado** sobre tu imagen. *¡Esta es la prueba de fuego! Revisa visualmente si hay suficientes puntos y si están bien distribuidos.*
3. Descarga el archivo generado (`.mind`).

Guarda este archivo en tu carpeta `assets/` (por ejemplo, `assets/targets.mind`).

---

## 2.3 Código A-Frame condensado

Como ya conoces A-Frame, integrar MindAR solo requiere cargar sus scripts y usar el componente `mindar-image` en `<a-scene>`. Aquí tienes la estructura esencial:

```html
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <script src="https://aframe.io/releases/1.5.0/aframe.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/mind-ar@1.2.5/dist/mindar-image-aframe.prod.js"></script>
  </head>
  <body>
    <!-- 1. Inicializar MindAR apuntando a nuestro archivo compilado -->
    <a-scene mindar-image="imageTargetSrc: ./assets/targets.mind;" color-space="sRGB" renderer="colorManagement: true, physicallyCorrectLights" vr-mode-ui="enabled: false" device-orientation-permission-ui="enabled: false">
      
      <a-camera position="0 0 0" look-controls="enabled: false"></a-camera>
      
      <!-- 2. Asignar el contenido al índice de la imagen (0 es la primera imagen) -->
      <a-entity mindar-image-target="targetIndex: 0">
        <!-- 3. Coloca aquí tu contenido 3D de A-Frame -->
        <a-box color="red" position="0 0 0" scale="0.5 0.5 0.5"></a-box>
      </a-entity>
      
    </a-scene>
  </body>
</html>
```

Abre este archivo con tu servidor local, apunta la cámara a tu imagen física, ¡y el cubo rojo debería aparecer anclado a ella de forma estable!

---

➡️ **[Siguiente: 3. Rastreo Facial](3-Rastreo-Facial)**
⬅️ **[Anterior: 1. Preparación del Entorno](1-Preparacion-del-Entorno)**
