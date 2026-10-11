# 4. Interactivity and Animation

Having a static 3D model on screen is fine, but adding animations and making them respond when we touch them turns the experience into something much more complete.

## 4.1 Playing 3D Model animations

Many downloadable `.gltf` or `.glb` models come with built-in animations (for example, a walking animal, a bird flapping its wings, a spinning motor). In A-Frame, to play these animations, we need to import an additional script that handles the timeline.

Add this script to your `<head>`, right below the A-Frame and MindAR ones:
```html
<script src="https://cdn.jsdelivr.net/gh/donmccurdy/aframe-extras@v7.0.0/dist/aframe-extras.min.js"></script>
```

Then, in the place of your 3D model, add the `animation-mixer` attribute:

```html
<a-gltf-model src="#bird" animation-mixer></a-gltf-model>
```
With that simple step, if your model includes animations in its file, they will start looping automatically as soon as the object appears in the scene.

## 4.2 Adding Interactivity (Clicking on models)

For the user to be able to click with the mouse (or touch the screen with their finger on mobile) on the virtual 3D object, we need to include an element called "raycaster". It basically simulates an invisible ray shooting out from the camera to where we touch to detect which objects it hits.

**Step 1:** Configure your camera to detect screen touches by updating the `<a-camera>` line:
```html
<a-camera position="0 0 0" look-controls="enabled: false" cursor="fuse: false; rayOrigin: mouse;" raycaster="far: 10000; objects: .interactive"></a-camera>
```

**Step 2:** Give the class you specified (`interactive`) to the 3D models you want to be clickable:
```html
<a-gltf-model src="#myModel" class="interactive" position="0 0 0"></a-gltf-model>
```

**Step 3:** Create a small JavaScript snippet and place it right before closing the `</body>` tag of your file, to capture the click event:

```html
<script>
  document.addEventListener("DOMContentLoaded", function() {
    // We look for our model that has the class
    const myModel = document.querySelector('.interactive');
    
    // We tell it what to do when it hears a click
    myModel.addEventListener('click', function() {
      // In this case, it will open a web page.
      window.open('https://www.google.com', '_blank');
    });
  });
</script>
```

Now your 3D model will act as a virtual button! You can use the same logic with JavaScript to do whatever you want: open your personal portfolio, redirect to a purchase page, show text on the screen, play an audio file, or change the model's color.

---

🌐 **[Publishing: Publishing the Project (A-Frame Tutorial)](aframe-8-publicacio-en)**
⬅️ **[Previous: 3. Face Tracking](3-Rastreo-Facial-en)**
🏠 **[Back to Home](Home-en)**
