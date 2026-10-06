# 2. Image Tracking and Target Selection

Since you already know A-Frame, the web code part for image tracking will be very easy for you. However, the **biggest challenge** in any Image Tracking project is not the code, but **choosing the right image** (the *Target*).

If the physical image is not good, the 3D model will jitter, disappear quickly, or won't even show up.

## 2.1 What makes a good image for AR?

MindAR, like other computer vision engines, does not "see" the image like humans do. Instead, it converts it to grayscale and extracts **Feature Points**. A feature point is typically a sharp change in contrast, such as a corner or a sharp edge.

Based on the official MindAR guide, here are the 4 golden rules:

### 1. High number of corners and sharp edges
The algorithm looks for "corners" (pixels that have sharp intensity changes in multiple directions). 
* ❌ **Bad:** Perfect circles, simple straight lines, or minimalist logos.
* ✅ **Good:** Detailed images, cityscapes, lots of text, or complex illustrations.

### 2. Avoid gradients and solid colors
Since MindAR discards color and looks for contrast, smooth gradients or large single-color backgrounds are considered "empty" areas by the algorithm.
* ❌ **Bad:** A giant blue sky or a smooth gradient from red to yellow.
* ✅ **Good:** Images with rough textures, chaotic patterns, or high contrast in black and white.

### 3. Avoid repetitive patterns
If your image has a repeating pattern (like a chessboard or a brick wall), the algorithm will extract many feature points, **but it will get confused**. Having many identical points, it won't know exactly which part of the image the camera is pointing at.
* ❌ **Bad:** Chessboards, polka dots, uniform building facades.
* ✅ **Good:** Asymmetrical and unique images in each of their quadrants.

### 4. Even distribution
Your feature points must be spread throughout the image. If you have a white canvas with a highly detailed logo only in the bottom left corner, tracking will easily be lost if the camera doesn't focus exactly on that corner.

---

## 2.2 Compiling the Image (Target Compiler)

Once your image is chosen:
1. Go to the official tool: [MindAR Target Compiler](https://hiukim.github.io/mind-ar-js-doc/tools/compile)
2. Upload your image. The tool will process it and **show you the feature points it has detected** over your image. *This is the ultimate test! Visually check if there are enough points and if they are well distributed.*
3. Download the generated file (`.mind`).

Save this file in your `assets/` folder (for example, `assets/targets.mind`).

---

## 2.3 Condensed A-Frame Code

Since you already know A-Frame, integrating MindAR only requires loading its scripts and using the `mindar-image` component in `<a-scene>`. Here is the essential structure:

```html
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/mind-ar@1.2.5/dist/mindar-image-aframe.prod.js"></script>
  </head>
  <body>
    <!-- 1. Initialize MindAR pointing to our compiled file -->
    <a-scene mindar-image="imageTargetSrc: ./assets/targets.mind;" color-space="sRGB" renderer="colorManagement: true, physicallyCorrectLights" vr-mode-ui="enabled: false" device-orientation-permission-ui="enabled: false">
      
      <a-camera position="0 0 0" look-controls="enabled: false"></a-camera>
      
      <!-- 2. Assign the content to the image index (0 is the first image) -->
      <a-entity mindar-image-target="targetIndex: 0">
        <!-- 3. Place your A-Frame 3D content here -->
        <a-box color="red" position="0 0 0" scale="0.5 0.5 0.5"></a-box>
      </a-entity>
      
    </a-scene>
  </body>
</html>
```

Open this file with your local server, point the camera at your physical image, and the red cube should appear stably anchored to it!

---

➡️ **[Next: 3. Face Tracking](3-Rastreo-Facial-en)**
⬅️ **[Previous: 1. Environment Setup](1-Preparacion-del-Entorno-en)**
