# 3. Face Tracking

Face Tracking detects our face using the front camera and allows us to add accessories, masks, or visual effects attached to different parts of our face, very similar to Instagram or Snapchat filters.

## 3.1 Basic Face Tracking Template

Unlike image tracking, face tracking uses a slightly different MindAR script in the header. Create a new HTML file, for example `face.html`, with this code:

```html
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
    <!-- Note: here we load mindar-face-aframe -->
    <script src="https://cdn.jsdelivr.net/npm/mind-ar@1.2.5/dist/mindar-face-aframe.prod.js"></script>
  </head>
  <body>
    <!-- The mindar-face property initializes face tracking -->
    <a-scene mindar-face embedded color-space="sRGB" renderer="colorManagement: true, physicallyCorrectLights" vr-mode-ui="enabled: false" device-orientation-permission-ui="enabled: false">
      <a-camera active="false" position="0 0 0"></a-camera>

      <!-- This anchor tracks the area between the eyebrows (anchorIndex: 168) -->
      <a-entity mindar-face-target="anchorIndex: 168">
	      <a-sphere color="red" radius="0.1"></a-sphere>
      </a-entity>
    </a-scene>
  </body>
</html>
```

If you test this code, you will see a small red sphere located exactly between your eyes (which corresponds to anchor number 168). As you move your head, the red sphere will follow you.

## 3.2 The Anchor System

MindAR automatically detects 468 key points on a human face using *MediaPipe*. To place virtual elements in specific areas, you must indicate the exact point using the `anchorIndex` attribute.

Here are some of the most commonly used points:
- **168:** Between the eyebrows (ideal for glasses).
- **10:** Top of the head (ideal for hats or horns).
- **1** or **14:** Tip of the nose.
- **152:** Base of the chin.

You just need to change the `anchorIndex` of your `a-entity`, and the internal object will follow the part you selected.

## 3.3 Placing 3D Accessories

Just like with images, we can import a `.glb` model (for example, downloaded 3D glasses) and insert it into the corresponding anchor:

```html
<a-assets>
  <a-asset-item id="glasses" src="./assets/gafas.glb"></a-asset-item>
</a-assets>

<a-entity mindar-face-target="anchorIndex: 168">
  <a-gltf-model src="#glasses" rotation="0 0 0" position="0 -0.2 0" scale="0.05 0.05 0.05"></a-gltf-model>
</a-entity>
```

> **💡 Important Tip:** It is completely normal for the 3D model not to fit perfectly on the first try. You might find the glasses floating or sitting too high. You will need to tweak the numeric values of `scale` to adjust the size and modify the Y coordinate in `position` to move the glasses up or down until you find the perfect fit.

---

➡️ **[Next: 4. Interactivity and Animation](4-Interactividad-y-Animacion-en)**
⬅️ **[Previous: 2. Image Tracking](2-Rastreo-de-Imagenes-en)**
